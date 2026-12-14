# SSD encryption (LUKS2) with unattended unlock

[Polski](LUKS.md) · **English**

**Date:** 2026-12-14
**Code:** `roles/storage/tasks/luks.yml`, `roles/storage/defaults/main.yml`, `group_vars/raspberry/vars.yml`
**Status:** deployed on `rpi4-1` on 2026-12-14 (Adiantum cipher). The data from before the migration was deliberately discarded, so the copy steps from section 7 were skipped. Test results are in section 11.

> Every step marked **⛔ STOP** changes or destroys data on the disk. You run it yourself, after checking the previous steps. Ansible never formats a partition that contains a file system.

---

## 1. Requirements

- After a power cut the Pi boots on its own and unlocks both SSD partitions without a passphrase: `/dev/sda1` (NAS, `/srv/nas`) and `/dev/sda2` (Docker, `/srv/docker`).
- Docker, Samba and the backup do not start until their partition is unlocked and mounted.
- If the SSD cannot be unlocked, the system still boots and SSH works. Services that depend on the SSD simply do not start.
- A recovery passphrase and header backups make it possible to recover the data after losing the SD card.

## 2. Architecture

```
microSD card (system, not encrypted)
 └─ /etc/cryptsetup-keys.d/nas.key, docker.key   (64 random bytes, root, 0400)
 └─ /etc/crypttab ──► systemd-cryptsetup@nas_crypt.service ──► /dev/mapper/nas_crypt
                     systemd-cryptsetup@docker_crypt.service ─► /dev/mapper/docker_crypt
 └─ /etc/fstab ─────► srv-nas.mount (/srv/nas), srv-docker.mount (/srv/docker)
                        ▲                           ▲
 smbd.service ──────────┘ RequiresMountsFor         │
 restic-backup.service ─┘ RequiresMountsFor         │
 docker.service ────────────────────────────────────┘ RequiresMountsFor
```

The SD card is not encrypted and the SSD partitions are not the root file system. So systemd unlocks them after the card is mounted, using key files in `/etc`. No changes to the initramfs or `cmdline.txt` are needed.

### Keys (LUKS slots)

| Slot | Key | Location | Purpose |
|------|-----|----------|---------|
| 0 | key file, 64 random bytes | SD card, `/etc/cryptsetup-keys.d/<name>.key` | automatic unlock at boot |
| 1 | recovery passphrase | vault (`vault_luks_recovery_passphrase`) and a password manager outside the repository | recovery; adding a new key file after losing the SD card |

Each partition has its own key file. The recovery passphrase is shared.

### `/etc/crypttab`

```
nas_crypt    UUID=<LUKS uuid of sda1> /etc/cryptsetup-keys.d/nas.key    luks,discard,headless=true,nofail,x-systemd.device-timeout=30s
docker_crypt UUID=<LUKS uuid of sda2> /etc/cryptsetup-keys.d/docker.key luks,discard,headless=true,nofail,x-systemd.device-timeout=30s
```

| Option | Meaning |
|--------|---------|
| `UUID=` | identifies the LUKS header. Works even if the disk gets a name other than `sda` |
| `headless=true` | systemd never asks for a passphrase. Without it, a bad key file would make boot wait for a passphrase that nobody types |
| `nofail` | a failed unlock does not stop the boot |
| `x-systemd.device-timeout=30s` | if the SSD is missing, the system waits 30 s for it instead of the default 90 s |
| `discard` | passes TRIM to the SSD (performance and lifetime; see limitations) |

### `/etc/fstab`

```
/dev/mapper/nas_crypt    /srv/nas    ext4 defaults,nofail,x-systemd.device-timeout=30s 0 0
/dev/mapper/docker_crypt /srv/docker ext4 defaults,nofail,x-systemd.device-timeout=30s 0 0
```

The `ansible.posix.mount` task replaces the previous `UUID=… /srv/nas` entries, because it identifies an entry by its mount path.

### systemd dependencies

1. `docker.service` has `RequiresMountsFor=/srv/docker`; `smbd.service` and `restic-backup.service` have `RequiresMountsFor=/srv/nas`. These drop-ins already exist.
2. `srv-nas.mount` depends on `dev-mapper-nas_crypt.device`. `systemd-fstab-generator` adds this dependency.
3. `dev-mapper-nas_crypt.device` requires `systemd-cryptsetup@nas_crypt.service`. `systemd-cryptsetup-generator` adds this dependency based on crypttab.

If unlocking fails, nothing is mounted and Docker and Samba do not start. They also cannot write anything to an empty directory on the SD card. `docker.socket` cannot bypass this, because it starts the same `docker.service`.

## 3. Protection against formatting (Ansible)

The code creates a LUKS container only when **all four** conditions hold:

1. `storage_luks_enabled: true`.
2. `blkid -p` finds **no** signature on the partition. The role rejects a partition with ext4 (or anything else) with the message "migrate according to LUKS.md", even if confirmation is given.
3. The partition is listed explicitly in `storage_luks_format_confirm` on the command line (`-e`). Without it, a blank partition also stops the playbook.
4. The tasks that add keys run only on an existing LUKS container or on a partition confirmed in point 3. The `luks_device` module with `state: present` would format any device that is not LUKS, so this condition has to be explicit.

In addition, `community.general.filesystem` with `force: false` creates ext4 inside the container only if the container has no file system yet.

**Idempotence:**

- key files are created only when they do not exist (`creates`);
- keys are added only when they do not yet open the container (the module checks them with `--test-passphrase`);
- the header backup is made only when it does not exist.

A second run reports `changed=0`.

## 4. Header backups

Damage to the LUKS header (the first 16 MiB of the partition) means losing all data, even with the correct passphrase.

- The role runs `cryptsetup luksHeaderBackup` to `/root/luks-headers/<name>.img` (`0400`, directory `0700`). This copy is for quick repair when only the SSD is damaged.
- The role fetches the backups to the Ansible workstation, to `luks-headers/rpi4-1-<name>.img`. The directory is in `.gitignore`.
- **Move them to two places off the Pi**, for example an encrypted USB stick and a password manager attachment. Do not commit them: a header backup together with the recovery passphrase from the vault opens the data.
- After every slot change (new key file, passphrase change, slot removal), make a new backup. Delete `/root/luks-headers/*.img` on the Pi and the local copies, then run `--tags storage`. **An old header backup still contains the old slots.**

## 5. Security limitations: the key on the microSD card

Unattended unlock means the key has to be stored on the device in plain form. This is a deliberate trade-off.

**What it protects against:**

| Situation | Protected? |
|-----------|-----------|
| Someone takes **only the SSD** or copies it | ✅ yes |
| The SSD goes to repair (RMA), is sold or disposed of | ✅ yes |
| Someone takes **the whole Pi with its SD card** | ❌ no: the key file is on the card; unlocking takes a minute |
| Someone copies the SD card and separately gets access to the SSD | ❌ no |
| Remote attack on the running system (e.g. a compromised container, SSH) | ❌ no: the partitions are open and root can read the key file |
| Ransomware on a computer with the share mounted | ❌ no: the backup (restic) protects against this |

**Other limitations:**

- **SD card backups and images contain the key files.** Treat them like a password.
- **Deleting or changing a key file does not guarantee it is gone from the SD card.** The card's wear levelling keeps old blocks. If the card falls into someone else's hands, the only reliable response is a new master key with `cryptsetup reencrypt` (see 10.4). Removing the slot is not enough.
- **Data from before the migration may physically remain on the SSD**, in spare blocks or blocks not covered by TRIM. `blkdiscard` in the migration procedure reduces this but gives no guarantee. Only a secure erase of the whole disk or destroying it gives certainty.
- **The recovery passphrase is in the vault in the repository.** Whoever has the repository and the vault password also has the recovery passphrase. The vault password must be strong and must not be stored in the repository.
- **`discard` reveals which blocks are in use.** An attacker with only the SSD can see how much data is on the partition, but not its contents. This is an accepted trade-off for SSD lifetime.
- **LUKS does not protect data integrity.** An attacker with write access to the SSD can corrupt the data, but cannot read it or change it in a controlled way.

**A stronger alternative, if needed:** Clevis + Tang (Network-Bound Disk Encryption). The Pi unlocks the disk only when a Tang server is running on the home network, for example on another computer. A Pi stolen from the house will not unlock. The Pi 4 has no TPM, so this is the only reasonable option for unattended unlock without a key on the card. It can be added later as an extra slot, without reformatting.

## 6. Performance on the Pi 4

The Pi 4 processor (BCM2711) **has no hardware AES**, so AES-XTS can limit SSD and Samba throughput. Compare the ciphers before formatting:

```
sudo cryptsetup benchmark -c aes-xts-plain64 -s 512
sudo cryptsetup benchmark -c xchacha12,aes-adiantum-plain64 -s 256
```

If Adiantum is clearly faster (on a Pi 4 it usually is), set this in `group_vars/raspberry/vars.yml` before formatting:

```yaml
storage_luks_cipher: xchacha12,aes-adiantum-plain64
storage_luks_key_size: 256
```

The cipher cannot be changed later without `cryptsetup reencrypt`.

## 7. Migrating existing partitions

The current `sda1` and `sda2` contain unencrypted ext4 with data. The plan uses the free space on the SSD: the partitions take up 0–250 GB of a disk of about 500 GB. The data is first copied to a temporary partition, and the originals are erased only after the copy has been checked.

### Stage 0: preparation (no changes on the disk)

1. Add to the vault (`ansible-vault edit group_vars/raspberry/vault.yml`):
   ```yaml
   vault_luks_recovery_passphrase: "<e.g. the output of: openssl rand -base64 32>"
   ```
   Store the same passphrase in a password manager, outside the repository.
2. Check that the backup works (the `backup` role, see `README.en.md`). Run it manually and restore one file as a test:
   ```
   sudo systemctl start restic-backup.service
   sudo sh -c 'set -a; . /etc/restic/restic.env; restic snapshots'
   ```
3. Check the data sizes and the free space:
   ```
   df -h /srv/nas /srv/docker
   sudo du -sh /srv/docker/apps
   sudo parted -s /dev/sda unit GB print free
   ```
   The free space after 250 GB must hold the data from `/srv/nas` and `/srv/docker/apps`.
4. Compare the ciphers (section 6) and set `storage_luks_cipher`.

### Stage 1: ⛔ STOP — temporary partition (partition table change, no data loss)

```
sudo parted -s /dev/sda mkpart migration ext4 250GB 100%
sudo mkfs.ext4 -L migration /dev/sda3
sudo mkdir -p /mnt/migration && sudo mount /dev/sda3 /mnt/migration
```

Before running this, check that `/dev/sda3` does not exist yet (`lsblk /dev/sda`).

### Stage 2: copying the data (service downtime)

```
sudo systemctl stop restic-backup.timer smbd docker.socket docker
sudo rsync -aHAX --numeric-ids --info=progress2 /srv/nas/ /mnt/migration/nas/
sudo rsync -aHAX --numeric-ids --info=progress2 /srv/docker/apps/ /mnt/migration/docker-apps/
```

`/srv/docker/data` (Docker images and layers) is not copied, because Docker will pull the images again. The Grafana and Prometheus data is in `/srv/docker/apps`.

**Verifying the copy.** Neither command may print anything:

```
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /srv/nas/ /mnt/migration/nas/
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /srv/docker/apps/ /mnt/migration/docker-apps/
```

### Stage 3: ⛔ STOP — DESTRUCTIVE: erasing sda1 and sda2

Run this only after the verification in stage 2 has passed and you have confirmed that a restic backup exists.

```
sudo umount /srv/nas /srv/docker
sudo wipefs -a /dev/sda1 /dev/sda2
sudo blkdiscard -f /dev/sda1 && sudo blkdiscard -f /dev/sda2
```

If `blkdiscard` reports that the operation is not supported (common with USB bridges), overwrite the partitions with zeros. This takes a few minutes per 100 GB:

```
sudo dd if=/dev/zero of=/dev/sda1 bs=4M status=progress oflag=direct
sudo dd if=/dev/zero of=/dev/sda2 bs=4M status=progress oflag=direct
```

`dd` ends with "No space left on device". This is expected.

### Stage 4: ⛔ STOP — encryption with Ansible

Set `storage_luks_enabled: true` in `group_vars/raspberry/vars.yml`, then run:

```
ansible-playbook -i inventory/hosts.ini playbook.yml --ask-vault-pass --tags storage \
  -e '{"storage_luks_format_confirm": ["/dev/sda1", "/dev/sda2"]}'
```

The role:

1. creates the key files;
2. formats **only** blank, confirmed partitions as LUKS2;
3. adds the recovery passphrase;
4. writes crypttab;
5. unlocks the partitions through systemd;
6. creates ext4;
7. mounts the partitions;
8. backs up the headers and fetches them to the workstation.

Pass `storage_luks_format_confirm` only in this one command. Never put it in a file.

### Stage 5: restoring the data

```
sudo rsync -aHAX --numeric-ids --info=progress2 /mnt/migration/nas/ /srv/nas/
sudo mkdir -p /srv/docker/apps
sudo rsync -aHAX --numeric-ids --info=progress2 /mnt/migration/docker-apps/ /srv/docker/apps/
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /mnt/migration/nas/ /srv/nas/
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /mnt/migration/docker-apps/ /srv/docker/apps/
```

The last two commands must not print anything.

### Stage 6: starting the services

```
ansible-playbook -i inventory/hosts.ini playbook.yml --ask-vault-pass
```

The playbook recreates `/srv/docker/data`, pulls the images and starts the containers, Samba and the backup timers. Check the NAS share from a computer, Grafana (through an SSH tunnel) and `docker ps`.

### Stage 7: reboot tests

Run the tests from section 8, at least T1–T4.

### Stage 8: ⛔ STOP — DESTRUCTIVE: removing the temporary partition

The temporary partition contains an **unencrypted** copy of the data. Remove it only after the tests have passed:

```
sudo umount /mnt/migration
sudo wipefs -a /dev/sda3
sudo blkdiscard -f /dev/sda3        # or dd as in stage 3
sudo parted -s /dev/sda rm 3
```

### Stage 9: commit

Commit `storage_luks_enabled: true` in `group_vars/raspberry/vars.yml`. Move the header backups from `luks-headers/` to safe places (section 4).

## 8. Test procedure

| Test | How | Expected result |
|------|-----|-----------------|
| **T1** normal reboot | `sudo reboot` | after about 1–2 min everything works (commands below) |
| **T2** power cut | unplug the power supply while the Pi is running, plug it back after 10 s | as T1. `sudo dmesg \| grep -i ext4` may show journal recovery (`recovery complete`); this is expected |
| **T3** no SSD | power off the Pi, disconnect the SSD, power on | the system boots and SSH works after about 1–2 min. `systemctl status docker smbd` shows `dependency failed`. No new `/srv/docker/data` appears on the SD card |
| **T4** missing key file | `sudo mv /etc/cryptsetup-keys.d/nas.key /root/nas.key.bak && sudo reboot` | the system boots, `/srv/nas` is not mounted, `smbd` is not running, Docker runs. Then unlock manually (section 10.1) and restore the file (`mv` it back) |
| **T5** header backup | `sudo cryptsetup open --test-passphrase --header /root/luks-headers/nas.img /dev/sda1` (enter the recovery passphrase) | no error. The test changes nothing and confirms that the header backup and the passphrase open the disk |
| **T6** recovery passphrase | `sudo cryptsetup open --test-passphrase /dev/sda1` | no error |
| **T7** backup | restore a file: `restic restore latest --target /tmp/test --include /srv/nas/<file>` | the file matches the original |

**Checks after T1, T2 and T4:**

```
systemctl status 'systemd-cryptsetup@*' --no-pager
findmnt /srv/nas /srv/docker
systemctl is-active docker smbd restic-backup.timer
docker ps
journalctl -b -u 'systemd-cryptsetup@*' --no-pager
```

The last command also shows the unlock time. With a key file it is usually 1–3 s, because the argon2id key derivation takes time.

## 9. What was tested

Test in a controlled environment: a Debian trixie container, two image files as disks (loop devices), a stub `systemctl`. This was not a test on a Raspberry Pi.

| Test | Result |
|------|--------|
| Partition with ext4 and data, format confirmation given | ✅ playbook stopped, data intact |
| Blank partition without confirmation | ✅ playbook stopped, nothing formatted |
| Blank partitions with confirmation | ✅ LUKS2 (`aes-xts-plain64`, 4096-byte sectors), 2 slots, crypttab, fstab, mounts, header backups |
| Second run | ✅ `changed=0` |
| Key file deleted (SD card loss) | ✅ new key file added with the recovery passphrase, data intact |
| Key file and recovery passphrase open the container | ✅ |

**Not tested:**

- a real system boot with systemd: the crypttab and fstab generators, `headless=true`, the `RequiresMountsFor` dependencies;
- performance on the Pi;
- `blkdiscard` through the USB bridge of the SSD used.

The procedure in section 8 checks these.

## 10. Recovery

### 10.1 The key file does not work, but the SD card is fine

```
sudo systemctl stop smbd
sudo cryptsetup open /dev/disk/by-uuid/<LUKS uuid> nas_crypt     # enter the recovery passphrase
sudo systemctl start srv-nas.mount smbd
```

Then run `ansible-playbook … --tags storage`. If the key file is damaged, delete it before the run. The role creates a new one and adds it using the recovery passphrase.

### 10.2 SD card failure (new card, same SSD)

1. Install Raspberry Pi OS on a new card (user `pi`, the same SSH key).
2. Run the whole playbook with `storage_luks_enabled: true` and **without** `storage_luks_format_confirm`. The role generates new key files and adds them to LUKS using the recovery passphrase.
3. Remove the slots of the old key files:
   ```
   sudo cryptsetup luksDump /dev/sda1                                    # list of slots
   sudo cryptsetup open --test-passphrase -v --key-file /etc/cryptsetup-keys.d/nas.key /dev/sda1   # "Key slot N unlocked"
   sudo cryptsetup open --test-passphrase -v /dev/sda1                   # recovery passphrase slot
   ```
   ⛔ STOP: `sudo cryptsetup luksKillSlot /dev/sda1 <old key file slot>`. Remove only the slot that is neither the new key file nor the recovery passphrase. Repeat for `/dev/sda2`.
4. Make new header backups (section 4) and delete the old ones.

### 10.3 Damaged LUKS header on the SSD

`cryptsetup luksDump /dev/sda1` reports an error, while the header backup works (test T5).

⛔ STOP, this overwrites the header: `sudo cryptsetup luksHeaderRestore /dev/sda1 --header-backup-file /root/luks-headers/nas.img`. If the SD card does not work either, use a backup stored off the Pi.

### 10.4 SD card stolen or copied by someone else

Removing the slot is not enough, because the old key file together with an old header backup still opens the data. A new master key is needed:

⛔ STOP: `sudo cryptsetup reencrypt /dev/sda1` (LUKS2 supports online re-encryption; it takes a long time). Repeat for `sda2`. Then follow steps 2–4 of section 10.2 and change the recovery passphrase.

### 10.5 SSD failure

New disk: update `storage_disk_model_pattern` and the size range in `group_vars` (the role checks the model and size before partitioning). First the partitions (storage role), then stage 4 with confirmation of the new, blank partitions. Then restore the NAS data from restic:

```
restic restore latest --target / --include /srv/nas
```

Finally, run the whole playbook.

## 11. Deployment on rpi4-1 (2026-12-14)

**Procedure:** the data on the SSD was not needed, so instead of the full migration from section 7 only these steps were run:

1. stopping the services, `umount` and `wipefs -a` on `sda1` and `sda2`;
2. stage 4 (Ansible with `storage_luks_format_confirm`);
3. two runs of the whole playbook; the second reported `changed=0`.

**Findings:**

- **Cipher:** `xchacha12,aes-adiantum-plain64`, 256-bit key. `cryptsetup benchmark` on the Pi: Adiantum 245/259 MiB/s (encrypt/decrypt), AES-XTS 77/84 MiB/s.
- **TRIM:** `blkdiscard` returned `Operation not supported`. The USB bridge of this SSD does not support TRIM, so the `discard` option in crypttab has no effect, and the old ext4 data physically remained on the disk. It was neither needed nor confidential.
- **Header backups:** stored in `/root/luks-headers/` on the Pi and in `luks-headers/` on the Ansible workstation (`0600`). They still have to be moved to safe places (section 4).

**Test results:**

| Test | Result |
|------|--------|
| T6 recovery passphrase | ✅ |
| T5 header backup and recovery passphrase | ✅ |
| T1 normal reboot | ✅ `nas_crypt` unlocked in 6.1 s, `docker_crypt` in 3.6 s; both partitions mounted; Docker, Samba and 4 containers running |
| T2 power cut | ✅ ext4 `recovery complete` on both partitions, mounted 12–15 s after boot, services running |
| T4 missing key file | ✅ the system boots; `nas_crypt` fails without a passphrase prompt (`headless`); `/srv/nas` not mounted; `smbd` inactive; Docker running. After the key was restored, everything came back |
| T3 boot without SSD | not run (T4 confirmed the same `RequiresMountsFor` mechanism) |

**Note:** after every boot Docker stays in the `activating` state for about 35 s, because it waits for `network-online.target`. This is normal and not related to LUKS.
