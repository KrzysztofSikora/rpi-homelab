# rpi-homelab

[Polski](README.md) · **English**

An Ansible project that turns a Raspberry Pi 4 with a USB SSD into a hardened home server: an encrypted NAS (Samba), Docker workloads and a monitoring stack (Prometheus + Grafana). It unlocks its encrypted disks and restarts all services on its own after a power cut.

The project runs on a real device. The encryption roll-out, reboot, power-loss and recovery tests are documented with their results.

## Highlights

- **Full-disk encryption with unattended boot:** LUKS2 on both SSD partitions, unlocked from a key file at boot, with a recovery passphrase in a second key slot and header backups. Adiantum was chosen by benchmark: the Pi 4 has no AES instructions, and Adiantum measured 3× the throughput of AES-XTS.
- **Safe against its own mistakes:**
  - the disk is identified by model and size before partitioning;
  - a device is formatted only if it is blank **and** explicitly confirmed;
  - passwords are verified before access rules are tightened, so a wrong value cannot lock the administrator out;
  - configuration is validated before it is written (`sshd -t`, `dockerd --validate`, `testparm`, `apt-config`).
- **Fails closed:** without the SSD, Samba and Docker do not start (`RequiresMountsFor`), so nothing is written to the SD card. The system itself still boots and stays reachable over SSH.
- **Minimal exposure:**
  - only SSH (keys only) and SMB3 are reachable, and only from the LAN or Tailscale;
  - all web UIs listen on `127.0.0.1`;
  - sudo requires a password.
- **Idempotent and check-mode friendly:** a second run reports `changed=0`, and `--check --diff` works end to end.
- **Linted in CI:** `ansible-lint` with the `production` profile, a syntax check and Compose validation.

## Architecture

```
LAN / Tailscale ──► ufw ──► sshd (keys only)
                       └──► smbd (SMB3) ──► /srv/nas ─────┐
                                                          ├─ LUKS2 on USB SSD
Docker ─ nginx, Prometheus, Grafana, node-exporter ─► /srv/docker ┘
  (all bound to 127.0.0.1; access through an SSH tunnel)
```

See **[docs/ARCHITECTURE.en.md](docs/ARCHITECTURE.en.md)** for the full description: network exposure, storage layout, boot dependency chain, secrets flow and failure modes.

## Roles

| Role | Responsibility |
|------|----------------|
| `security` | SSH hardening, ufw, fail2ban, unattended-upgrades (Debian, Raspberry Pi, Docker; reboot at 04:00), password-protected sudo, optional cloud-init shutdown |
| `storage` | Disk identity check, GPT partitions, then either plain ext4 (`plain.yml`) or LUKS2 with key files, crypttab, fstab and header backups (`luks.yml`) |
| `docker` | Docker CE from the official repository (GPG fingerprint verified), `data-root` on the SSD, log rotation, start only with the SSD mounted |
| `web` | Sample nginx container: pinned by digest, all capabilities dropped, read-only root |
| `samba` | NAS share for a dedicated `nologin` user, SMB3 only, encryption, NetBIOS off, LAN-only firewall rule |
| `backup` | restic backups of the NAS with systemd timers, retention and weekly integrity checks (off until a repository is set) |
| `monitoring` | Prometheus, Grafana and node-exporter via Docker Compose, with a provisioned datasource and dashboard |

## Requirements

- Raspberry Pi 4 with Raspberry Pi OS (Debian trixie, arm64), user `pi` with an SSH key
- USB SSD
- On the control machine: `ansible-core` ≥ 2.16 and the collections from `requirements.yml`

## Quick start

```bash
ansible-galaxy collection install -r requirements.yml

# 1. Inventory and network
$EDITOR inventory/hosts.ini                 # Pi address
$EDITOR group_vars/raspberry/vars.yml       # LAN subnet, SSD model/size, LUKS, backup

# 2. Secrets (never committed; vault.yml is in .gitignore)
cp group_vars/raspberry/vault.yml.example group_vars/raspberry/vault.yml
$EDITOR group_vars/raspberry/vault.yml
ansible-vault encrypt group_vars/raspberry/vault.yml

# 3. Dry run, then apply
ansible-playbook playbook.yml --ask-vault-pass --check --diff
ansible-playbook playbook.yml --ask-vault-pass
```

Individual roles can be run with `--tags`, for example `--tags security`.

### Enabling disk encryption

Encryption is **destructive** for existing partitions and is guarded twice:

1. `storage_luks_enabled: true` must be set;
2. each blank partition must be listed on the command line.

```bash
ansible-playbook playbook.yml --ask-vault-pass --tags storage \
  -e '{"storage_luks_format_confirm": ["/dev/sda1", "/dev/sda2"]}'
```

A partition that already contains a file system stops the run. The migration procedure with explicit stop points, the test plan and the recovery scenarios are in [docs/LUKS.en.md](docs/LUKS.en.md).

### Enabling backups

Set `backup_restic_repository` (for example `sftp:backup@192.168.1.10:/srv/restic/rpi4-1`) and `vault_restic_password`, then run with `--tags backup`. The repository is initialised automatically.

## Validation

| Check | Result |
|-------|--------|
| Second playbook run | `changed=0` |
| `--check --diff` | runs without errors |
| `ansible-lint` (production profile) | 0 failures |
| LUKS role on loop devices in a container | refuses to format existing ext4; refuses blank devices without confirmation; re-run gives `changed=0`; lost key file is replaced using the recovery passphrase |
| On the device | normal reboot, power cut, missing key file, recovery passphrase and header backup: all passed |

## Documentation

- [docs/ARCHITECTURE.en.md](docs/ARCHITECTURE.en.md): service architecture
- [docs/LUKS.en.md](docs/LUKS.en.md): encryption design, migration, tests, recovery
- [docs/SECURITY_REPORT.en.md](docs/SECURITY_REPORT.en.md): security audit and open findings

## Known limitations

- The LUKS key file sits on the SD card. Encryption protects a stolen or discarded **SSD**, not a stolen Pi with its SD card. Clevis + Tang is described as the stronger alternative.
- The user `pi`, Debian `trixie` and `arm64` are hard-coded in the roles.
- There are no Molecule tests yet. The storage role was tested manually against loop devices.
- The full list of open findings is in the security report.
