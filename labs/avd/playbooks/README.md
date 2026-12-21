# Lab operations playbooks (EVE-NG standing lab)

Run these from the Ubuntu automation server, in `labs/avd`, against the six fabric
switches (spine1-2, leaf1-4). host1, host2 and core1 are not in the inventory, so
nothing here touches them.

| Playbook | Changes the switches? | What it does |
|---|---|---|
| `assess-config.yml` | No | Dry-run config replace against the AVD intended configs. Saves each running-config, the exact diff, and a SUMMARY (IN SYNC or DRIFT) |
| `assess-state.yml` | No | Checks the live fabric against the AVD design: cabling by LLDP, every designed BGP neighbor Established, MLAG healthy |
| `snapshot.yml` | No | Saves running-config plus state outputs, so you can go back to them with `replace.yml` |
| `replace.yml` | Yes | Full config replace from a folder of `<host>.cfg` or `<host>.cfg.j2` files (AVD intended by default) |
| `reset.yml` | Yes | Wipes everything except management (hostname, users, Management IP and VRF, default route, eAPI/gNMI/SSH, DNS, NTP), then saves |
| `deploy.yml` / `validate.yml` / `build.yml` | | The existing AVD workflow (unchanged) |

Reports go to `labs/avd/reports/` (git-ignored). Snapshots go to `labs/avd/snapshots/`.

## One-time setup on the Ubuntu server

```bash
source ~/l5dc/bin/activate                 # the venv from the lab guide (Lab D7)
ansible-galaxy collection install arista.eos ansible.netcommon
cd ~/arista-l5-dc-training && git pull
cd labs/avd
```

Before the first run, check that `inventory.yml` holds the management IPs your EVE-NG
switches really use, and that `group_vars/L5DC.yml` has the right user and password.
Then test eAPI to every switch:

```bash
ansible -i inventory.yml L5DC_FABRIC -m arista.eos.eos_command -a "commands='show hostname'"
```

## Sample syntax

Every playbook takes the usual `--limit` (a host, a list, or a group such as
`L5DC_SPINES`, `L5DC_LEAVES`).

### Assess config (read-only)

```bash
ansible-playbook -i inventory.yml playbooks/assess-config.yml
ansible-playbook -i inventory.yml playbooks/assess-config.yml --limit leaf1,leaf2
ansible-playbook -i inventory.yml playbooks/assess-config.yml -e config_dir=../snapshots/d5-done
cat reports/assess-*/SUMMARY.txt          # newest run is last
less reports/assess-<run_id>/leaf1.diff
```

In a `.diff`, `-` lines exist only on the switch and `+` lines exist only in the
intended config. It is EOS's own `show session-config diffs`, so it is exactly what a
replace would change.

### Assess state (read-only)

```bash
ansible-playbook -i inventory.yml playbooks/assess-state.yml
ansible-playbook -i inventory.yml playbooks/assess-state.yml -e checks=cabling      # right after drawing the EVE-NG links
ansible-playbook -i inventory.yml playbooks/assess-state.yml -e checks=bgp,mlag --limit L5DC_LEAVES
ansible-playbook -i inventory.yml playbooks/validate.yml                            # full ANTA suite from AVD
```

### Snapshot (read-only)

```bash
ansible-playbook -i inventory.yml playbooks/snapshot.yml                    # named by timestamp
ansible-playbook -i inventory.yml playbooks/snapshot.yml -e snap_name=d5-done
```

### Config replace

```bash
# dry run first: shows the diff, commits nothing (the confirm is still required)
ansible-playbook -i inventory.yml playbooks/replace.yml --check --diff -e confirm=yes

# replace with the AVD end state (asks you to type yes)
ansible-playbook -i inventory.yml playbooks/replace.yml

# one MLAG pair, no prompt
ansible-playbook -i inventory.yml playbooks/replace.yml -e confirm=yes --limit leaf3,leaf4

# go back to a saved snapshot
ansible-playbook -i inventory.yml playbooks/replace.yml -e config_dir=../snapshots/d5-done -e confirm=yes

# your own stage templates (stages/underlay/leaf1.cfg.j2 and so on)
ansible-playbook -i inventory.yml playbooks/replace.yml -e config_dir=../stages/underlay -e confirm=yes

# replace but do not write memory
ansible-playbook -i inventory.yml playbooks/replace.yml -e confirm=yes -e save=false
```

A `.cfg.j2` file is a Jinja2 template, so it can use inventory and group_vars
values (`{{ inventory_hostname }}`, `{{ ansible_host }}`, `{{ mgmt_gateway }}`). A
plain `.cfg` is pushed as is. The playbook refuses a file that has no Management
interface with an IP, or no `management api http-commands`, because pushing it would
cut Ansible off. Add `-e force=true` only if you mean it. The running-config is saved
to `reports/backup-<run_id>/` before every replace.

### Reset (wipe all but management)

```bash
# preview: renders reports/reset-<run_id>/<host>.cfg and shows what would be removed
ansible-playbook -i inventory.yml playbooks/reset.yml --check --diff -e confirm=RESET

# reset all six (asks you to type RESET)
ansible-playbook -i inventory.yml playbooks/reset.yml

# one pair, no prompt
ansible-playbook -i inventory.yml playbooks/reset.yml -e confirm=RESET --limit leaf1,leaf2

# keep extra blocks too (regex on top-level config lines)
ansible-playbook -i inventory.yml playbooks/reset.yml -e confirm=RESET -e '{"reset_keep_extra": ["^logging ", "^event-handler "]}'

# reset running-config only; a reload brings the old startup-config back
ansible-playbook -i inventory.yml playbooks/reset.yml -e confirm=RESET -e save=false
```

How it keeps management: it reads the live running-config as JSON over eAPI, so it
keeps the switch's real Management IP, VRF and default route even if they differ from
`inventory.yml`. It does not use `write erase`, which would delete the management IP at
the next reload. The kept list is `reset_keep_patterns` in the playbook.

## Typical loops

Start a lab from a clean fabric:

```bash
ansible-playbook -i inventory.yml playbooks/snapshot.yml -e snap_name=before-reset
ansible-playbook -i inventory.yml playbooks/reset.yml -e confirm=RESET
ansible-playbook -i inventory.yml playbooks/assess-state.yml -e checks=cabling
```

Grade yourself after building a lab by hand:

```bash
ansible-playbook -i inventory.yml playbooks/assess-config.yml     # how far from the AVD design?
ansible-playbook -i inventory.yml playbooks/assess-state.yml      # does it work?
ansible-playbook -i inventory.yml playbooks/snapshot.yml -e snap_name=my-evpn-build
```

Skip ahead to the finished fabric, or recover from a capstone fault:

```bash
ansible-playbook -i inventory.yml playbooks/replace.yml -e confirm=yes
ansible-playbook -i inventory.yml playbooks/validate.yml
```

## Good to know

- `replace.yml -e config_dir=../../topology/startup` also returns the switches to day 0,
  but with the management IPs written in those repo files. Use `reset.yml` when the live
  IPs may differ.
- A reset drops `ip routing`. The management default route still works for the switch's
  own traffic, which is all Ansible needs.
- Plain-text `admin/admin` lives in `group_vars/L5DC.yml`. For anything beyond the lab,
  move it into `ansible-vault` and run with `--ask-vault-pass`.
