# Security audit — rpi-homelab

[Polski](SECURITY_REPORT.md) · **English**

**Date:** 2026-12-14 (version 5)
**Scope:** the playbook, inventory, all roles, `group_vars`, the Grafana and Prometheus files, and the results of the LUKS deployment and tests on `rpi4-1`. The vault (secrets) is not part of this repository.
**Limitation:** the state of the device was assessed from the code and from command output collected during deployment. Items still to be confirmed are listed under "To check on the Pi".

## Summary

The Pi is well secured for a home server:

- SSH accepts keys only;
- sudo requires a password;
- the firewall lets in only what is needed;
- containers are reachable only locally;
- the data on the SSD is encrypted (LUKS2) and unlocks itself after a reboot, which has been tested;
- updates are installed automatically.

There are no high-severity findings. **The most important gap is the backup.** With the disk encrypted, an SSD failure or a damaged LUKS header without a backup means permanent data loss. Cloud-init files containing secrets on the boot partition have been hidden from containers, and the physical-access risk has been accepted.

| # | Issue | Severity |
|---|-------|----------|
| 1 | No backup of the NAS data | Medium |
| 2 | cloud-init: secrets on the boot partition | Low (mitigated, risk accepted) |
| 3 | LUKS header backups kept on the Ansible workstation | Low |
| 4 | Monitoring containers without privilege restrictions | Low |
| 5 | Pinned images with no update process | Low |
| 6 | The GPG key check accepts a file with additional keys | Low |
| 7 | `smb.conf` edited with `ini_file` without validation | Low |
| 8 | `nmbd` disabled but not masked | Low |
| 9 | `parted` with `label: gpt` can overwrite the partition table | Low |
| 10 | Ansible and `community.docker` version mismatch | Low (partly resolved) |
| 11 | The SSD's USB bridge does not support TRIM | Informational |
| 12 | fail2ban adds little in practice | Informational |

## Fixed

| Issue | Fix | Confirmed on the Pi |
|-------|-----|---------------------|
| Password login over SSH | `01-hardening.conf`: keys only, no root, `AllowUsers pi` | — |
| Tailscale opened all ports | only `22/tcp`; the old rule is removed | — |
| Passwordless sudo | `010_pi-nopasswd` removed after the vault password is verified | ✅ `sudo` asks for a password |
| SSD not encrypted | LUKS2 (Adiantum), key file on the SD card, recovery passphrase in a second slot, header backups | ✅ tests T1, T2, T4, T5, T6 |
| Services wrote to the SD card without the SSD | `RequiresMountsFor` for Docker and Samba | ✅ T4: `smbd` does not start without `/srv/nas` |
| Unlimited Docker logs | `local` driver, 10 MB × 3 | — |
| Updates from Debian only | also Raspberry Pi and Docker sources, reboot at 04:00 | — |
| `:latest` images | pinned versions (nginx by digest) | — |
| nginx with full privileges | `cap_drop: ALL`, `read_only`, `tmpfs` | — |
| Grafana `admin/admin` | password from the vault, re-synchronised on every run | — |
| Samba on the `pi` account | `nasuser` with `nologin`, SMB3, encryption, no NetBIOS | — |
| Samba and Grafana passwords never reached the Pi | checked and set when they differ | — |
| Docker GPG key not verified | `assert` on the fingerprint | — |
| The playbook was not idempotent | a second run reports `changed=0` | ✅ |
| `--check` did not work | `check_mode: false` on read-only tasks | — |

## Open findings

### 1. No backup of the NAS data — medium

**Where:** `group_vars/raspberry/vars.yml` (`backup_restic_repository: ""`)

The `backup` role is ready but disabled. With LUKS in place, the lack of a backup matters more than before: damage to the first 16 MiB of a partition (the LUKS header) or an SSD failure means losing everything. A header backup only repairs the header itself. Encryption also does not protect against deleted files or ransomware on a computer with the share mounted.

**Recommendation:** choose a backup target, preferably another computer or cloud storage rather than a disk attached to the Pi, and set `backup_restic_repository`. Instructions are in `README.en.md`.

### 2. cloud-init: secrets on the boot partition — low (mitigated, risk accepted)

**Where:** `/boot/firmware/user-data` and `/boot/firmware/network-config`. Raspberry Pi Imager stores the first-boot configuration there (the user's password hash, the Wi-Fi password). The FAT partition has no permissions, so the files are readable by everyone, and cloud-init is still active.

The device connects only over Wi-Fi, and losing the network after a reboot is unacceptable (there is no console access). For that reason cloud-init was **not** disabled and the files were not moved, even though the Wi-Fi configuration is also stored in `/etc/netplan/90-NM-*.yaml` (`0600`).

**Mitigation applied:** the only process other than the administrator that could read these files was the `node-exporter` container, which mounts the whole host file system. In `compose.yml` its `/host/boot/firmware` is now covered by an empty `tmpfs`. Tested: without the `tmpfs` the container sees the boot partition files; with it the directory is empty and the rest of the system stays visible.

**Accepted risk:**

- A person with physical access to the SD card can read the Wi-Fi password. Such a person already has the SSD key file (see `LUKS.en.md`, section 5).
- If `/boot/firmware` is remounted while the system runs, the new mount will cover the `tmpfs` in the container (`rslave`) until the container restarts.

**Full fix:** with physical or wired access, set `security_disable_cloud_init: true`. The task checks that `wlan0` is configured in netplan outside the cloud-init files, disables cloud-init and moves the files to `/root/cloud-init-backup` (`0600`). Changing the Wi-Fi password is worth considering.

### 3. LUKS header backups kept on the Ansible workstation — low

**Where:** `luks-headers/` in the project directory (`0600`, in `.gitignore`).

A header backup together with the recovery passphrase opens the SSD. The passphrase is in the vault, and the vault password is not stored on disk, so taking over the workstation alone is not enough. Still, keeping the workstation, the repository and the header backups in one place concentrates risk unnecessarily.

**Recommendation:** move `luks-headers/*.img` to two places off the workstation (an encrypted drive, a password manager) and delete them from the project directory. Do not create a `.vault_pass` file.

### 4. Monitoring containers without privilege restrictions — low

**Where:** `roles/monitoring/files/compose.yml`

nginx is restricted, but Prometheus, Grafana and node-exporter are not. They run as non-root users and their ports are bound only to `127.0.0.1`.

**Recommendation:** add `security_opt: ["no-new-privileges:true"]` and `cap_drop: [ALL]` to every service, and `read_only: true` to node-exporter and Prometheus. Test each change separately.

### 5. Pinned images with no update process — low

Container images are not updated automatically. Prometheus, Grafana and node-exporter are pinned by tag only.

**Recommendation:** Renovate, or a fixed review date, e.g. once a month.

### 6. The GPG key check accepts a file with additional keys — low

**Where:** `roles/docker/tasks/main.yml`

The `assert` only checks that the Docker fingerprint is present in the file. A file with an additional key passes the check, and `signed_by` then trusts both keys.

**Recommendation:** add the condition `docker_gpg_key.stdout_lines | select('match', '^pub:') | list | length == 1`.

### 7. `smb.conf` edited with `ini_file` without validation — low

**Where:** `roles/samba/tasks/main.yml`

Four `ini_file` tasks change `smb.conf` without `testparm`. Samba listens on all interfaces; port 445 is reachable only from the LAN because ufw restricts it.

**Recommendation:** a single `smb.conf.j2` template with `validate: testparm -s %s`, `interfaces = lo eth0` and `bind interfaces only = yes`.

### 8. `nmbd` disabled but not masked — low

An automatic Samba update can enable it again. Adding `masked: true` is enough.

### 9. `parted` with `label: gpt` can overwrite the partition table — low

**Where:** `roles/storage/tasks/main.yml`

This only affects a new disk with a partition table other than GPT. The current disk uses GPT.

**Recommendation:** before partitioning, run `parted -s /dev/sda print` and stop if a partition table exists and is not GPT.

### 10. Ansible and `community.docker` version mismatch — low (partly resolved)

The workstation with `ansible-core` 2.16 used `community.docker` 5.x, which does not officially support that version. Collection versions are now listed in `requirements.yml`, and CI checks the project against the current `ansible-core`.

**Recommendation:** use `ansible-core` ≥ 2.17 on the control machine (e.g. via `pipx`), or install the collections from `requirements.yml` into the project directory.

### 11. The SSD's USB bridge does not support TRIM — informational

`blkdiscard` returned `Operation not supported`. Consequences:

- the `discard` option in crypttab has no effect;
- the SSD may slow down over time;
- data deleted from the encrypted partitions remains physically on the disk, but in encrypted form, so confidentiality is not affected.

### 12. fail2ban adds little in practice — informational

Password login is disabled and `ignoreip` exempts the whole LAN. fail2ban does no harm, but it is not a significant protection.

## To check on the Pi

| What | Command | Expected result |
|------|---------|-----------------|
| SSH without passwords | `sudo sshd -T \| grep -Ei 'passwordauth\|kbdinteractive\|permitrootlogin'` | all `no` |
| Firewall | `sudo ufw status numbered` | only `22/tcp` on `tailscale0` |
| Update sources | `apt-cache policy \| grep -E 'o=Raspberry Pi Foundation\|o=Docker'` | both lines present |
| fail2ban | `sudo fail2ban-client status sshd` | the jail is running |
| cloud-init | `sudo docker exec node-exporter ls -A /host/boot/firmware` | empty output |

## Encryption limitations (reminder)

The key file is on the SD card. Encryption protects the data when someone takes **only the SSD**, but not when they take the whole Pi with its card, and not against an attack on the running system. Details and a stronger alternative (Clevis + Tang) are in `LUKS.en.md`, section 5.

## Secrets

- `vault.yml` is encrypted (`$ANSIBLE_VAULT;1.1;AES256`) and is not published (template: `group_vars/raspberry/vault.yml.example`). It contains the `pi` password, the LUKS recovery passphrase and the Samba, Grafana and restic passwords. **The vault password is now the key to the whole system** and must be strong.
- The vault password is not stored in a file.
- `.gitignore` excludes `vault.yml`, `.vault_pass*`, `.env`, `luks-headers/` and `*.decrypted`.
- The LUKS header backups are outside the repository, but in the project directory (see finding 3).

## Order of further work

1. Backup (finding 1).
2. Fully disable cloud-init when there is physical access to the device (finding 2).
3. Move the LUKS header backups (finding 3).
4. Small code fixes: findings 6, 8 and 10.
5. The rest as needed.

## Known project limitations

- The user `pi`, the `trixie` release and the `arm64` architecture are hard-coded in the roles.
- No integration tests (Molecule); the LUKS role was tested manually in a container with loop devices.
