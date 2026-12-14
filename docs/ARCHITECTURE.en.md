# Service architecture

[Polski](ARCHITECTURE.md) · **English**

This document describes what runs on the Raspberry Pi, how the services are connected, where the data lives and what happens at boot and when something fails. The Ansible roles that build this are described in the [README](../README.en.md).

## 1. Overview

```mermaid
flowchart LR
    subgraph LAN["Home LAN (lan_subnet)"]
        PC["Workstation<br/>(Ansible, SMB client)"]
    end
    subgraph TS["Tailscale (optional)"]
        Remote["Remote device"]
    end

    subgraph Pi["Raspberry Pi 4 (Raspberry Pi OS trixie, arm64)"]
        UFW{{"ufw<br/>default deny"}}
        SSHD["sshd<br/>keys only"]
        F2B["fail2ban"]
        SMBD["smbd<br/>SMB3, encryption"]

        subgraph Docker["Docker Engine (data-root on SSD)"]
            NGINX["hello-web (nginx)<br/>127.0.0.1:8080"]
            GRAF["Grafana<br/>127.0.0.1:3000"]
            PROM["Prometheus<br/>127.0.0.1:9090"]
            NODE["node-exporter<br/>internal :9100"]
        end

        RESTIC["restic timers<br/>(optional)"]
    end

    subgraph SSD["USB SSD, LUKS2"]
        NAS["/srv/nas"]
        DOCK["/srv/docker"]
    end

    Backup[("Backup target<br/>SFTP / REST / S3")]

    PC -- "22/tcp" --> UFW
    PC -- "445/tcp" --> UFW
    Remote -- "22/tcp via tailscale0" --> UFW
    UFW --> SSHD
    UFW --> SMBD
    F2B -. "bans" .-> UFW
    SMBD --> NAS
    Docker --> DOCK
    GRAF --> PROM --> NODE
    RESTIC -- "reads" --> NAS
    RESTIC -- "encrypted snapshots" --> Backup
```

Only two services accept connections from outside the Pi: SSH and Samba. Every web interface (Grafana, Prometheus, nginx) is bound to `127.0.0.1` and is reached through an SSH tunnel:

```
ssh -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 pi@<pi-address>
```

## 2. Network exposure

| Service | Listens on | Reachable from | Protection |
|---------|-----------|----------------|------------|
| SSH | `0.0.0.0:22` | LAN subnet; Tailscale (`tailscale0`) | ufw; keys only; `PermitRootLogin no`; `AllowUsers pi`; fail2ban (5 failures in 10 min → 1 h ban) |
| Samba | `0.0.0.0:445` | LAN subnet | ufw; SMB3 minimum; `smb encrypt = desired`; dedicated `nasuser` with `nologin` shell; NetBIOS disabled, `nmbd` stopped |
| Grafana | `127.0.0.1:3000` | Pi only (SSH tunnel) | admin password from Ansible Vault, re-synchronised on every run |
| Prometheus | `127.0.0.1:9090` | Pi only (SSH tunnel) | not exposed |
| hello-web (nginx) | `127.0.0.1:8080` | Pi only (SSH tunnel) | image pinned by digest; `cap_drop: ALL`; read-only root FS |
| node-exporter | Docker network, `:9100` | Prometheus container only | not published; boot partition hidden behind an empty `tmpfs` |

The firewall policy is: incoming deny, outgoing allow. The Tailscale interface gets only `22/tcp`. Earlier the whole interface was opened; the role removes that rule if it finds it.

## 3. Storage layout

```
microSD (mmcblk0)                          USB SSD (/dev/sda, GPT)
├─ /boot/firmware   FAT                    ├─ sda1  100 GB  LUKS2 ─ nas_crypt    ─ ext4 → /srv/nas
└─ /                ext4                   ├─ sda2  150 GB  LUKS2 ─ docker_crypt ─ ext4 → /srv/docker
   ├─ /etc/cryptsetup-keys.d/*.key (0400)  └─ free space (not allocated)
   └─ /root/luks-headers/*.img   (0600)
```

| Path | Contents | Owner / mode |
|------|----------|--------------|
| `/srv/nas` | Samba share `NAS` | `root:nas`, `2770` (setgid, new files get the `nas` group) |
| `/srv/docker/data` | Docker `data-root` (images, containers, volumes) | `0710`, as Docker sets it |
| `/srv/docker/apps/hello` | nginx static page | `0755` |
| `/srv/docker/apps/monitoring` | Compose project, Prometheus and Grafana data, `.env` with the Grafana password (`0600`) | |

The SD card holds only the operating system and the LUKS key files. All user data and all container state live on the SSD, so no long-running writes go to the SD card.

### Encryption

- **Format:** LUKS2 with `xchacha12,aes-adiantum-plain64`, 256-bit key, 4096-byte sectors. The Pi 4 has no AES instructions: Adiantum measured 245/259 MiB/s (encrypt/decrypt) against 77/84 MiB/s for AES-XTS.
- **Key slot 0:** a random 64-byte key file on the SD card (`/etc/cryptsetup-keys.d/<name>.key`, `0400`) for unattended unlock.
- **Key slot 1:** a recovery passphrase kept in Ansible Vault and a password manager.
- **Header backups** are stored on the Pi in `/root/luks-headers/` and fetched to the Ansible workstation. They must be moved off the workstation afterwards.

**Threat model:** encryption protects the data when the **SSD alone** is taken or disposed of. It does not protect against someone who takes the SD card as well, or who already has root on the running system. Details, alternatives (Clevis + Tang) and the full recovery procedures are in [LUKS.en.md](LUKS.en.md).

## 4. Boot sequence and dependencies

The Pi must come back on its own after a power cut, with no console and no passphrase prompt.

```mermaid
flowchart TD
    A["systemd-cryptsetup-generator<br/>reads /etc/crypttab"] --> B["systemd-cryptsetup@nas_crypt<br/>systemd-cryptsetup@docker_crypt<br/>(key file, headless, 30 s timeout)"]
    B --> C["/dev/mapper/*_crypt"]
    C --> D["srv-nas.mount<br/>srv-docker.mount<br/>(nofail)"]
    D -- "RequiresMountsFor=/srv/nas" --> E["smbd.service"]
    D -- "RequiresMountsFor=/srv/docker" --> F["docker.service"]
    F --> G["containers<br/>restart: unless-stopped"]
```

| Mechanism | Where | Why |
|-----------|-------|-----|
| `headless=true` | `/etc/crypttab` | Never wait for a passphrase on a console that nobody watches. |
| `nofail`, `x-systemd.device-timeout=30s` | `crypttab`, `fstab` | A missing or locked SSD must not drop the system into emergency mode. SSH still comes up. |
| `RequiresMountsFor=` drop-ins | `smbd.service.d/`, `docker.service.d/` | Without the SSD, Samba and Docker do not start at all, instead of writing to empty directories on the SD card. |

Measured on the device: `nas_crypt` unlocks in 6.1 s and `docker_crypt` in 3.6 s. After a power cut, ext4 journal recovery completes and the mounts are up 12–15 s after boot. Docker then waits about 35 s for `network-online.target`.

## 5. Containers

| Container | Image | Managed by | Hardening |
|-----------|-------|-----------|-----------|
| `hello-web` | `nginx@sha256:…` (digest) | `community.docker.docker_container` | `cap_drop: ALL` with 4 capabilities added back, `read_only`, `tmpfs` for `/run`, `/tmp` and the cache |
| `prometheus` | `prom/prometheus:v3.17.0` | Docker Compose | non-root image user, localhost-only port |
| `grafana` | `grafana/grafana:13.4.0` | Docker Compose | non-root image user, localhost-only port, provisioned datasource and dashboard |
| `node-exporter` | `quay.io/prometheus/node-exporter:v1.13.1` | Docker Compose | host root mounted read-only; `/host/boot/firmware` hidden |

All containers use the `local` log driver with 3 files of 10 MB each, set globally in `daemon.json` and repeated in Compose. Docker's `daemon.json` is checked with `dockerd --validate` before it is written.

**Monitoring flow:** node-exporter reads host metrics from `/host`. Prometheus scrapes it every 15 s over the Compose network. Grafana reads Prometheus through a provisioned datasource and shows a provisioned "Raspberry Pi — Server Monitoring" dashboard: CPU usage, per-core usage and frequency, temperature, RAM, swap, network traffic and SSD usage of `/srv/nas` and `/srv/docker`.

## 6. Secrets

```mermaid
flowchart LR
    V["group_vars/raspberry/vault.yml<br/>(Ansible Vault, not in git)"] --> A["ansible-playbook<br/>--ask-vault-pass"]
    A -- "become password" --> S["sudo on the Pi"]
    A -- "stdin, no_log" --> SMB["smbpasswd (nasuser)"]
    A -- ".env 0600" --> G["Grafana admin"]
    A -- "luks_device, no_log" --> L["LUKS recovery slot"]
    A -- "/etc/restic/password 0600" --> R["restic"]
```

- The vault is never committed, even encrypted. Anyone with a copy could brute-force the vault password offline, and the vault holds the LUKS recovery passphrase.
- Secrets reach the Pi through stdin or environment variables, never as command-line arguments, which other users could see in `ps`. Tasks that touch them use `no_log: true`.
- Each password is **checked before it is changed**: the sudo password is verified against `/etc/shadow` before passwordless sudo is removed, the Samba password with `smbclient`, the Grafana password with its API. A wrong value in the vault therefore stops the run instead of locking the administrator out.

## 7. Updates

- **Operating system:** `unattended-upgrades` covers Debian, Raspberry Pi Foundation and Docker CE packages, and reboots at 04:00 if needed. The LUKS setup makes that reboot safe.
- **Containers:** images are pinned (nginx by digest, the rest by tag) and are updated by changing the version in the repository. There is no automatic image update.

## 8. Backup (optional)

The `backup` role is disabled until `backup_restic_repository` is set.

| Unit | Schedule | Action |
|------|----------|--------|
| `restic-backup.timer` | daily 01:30 (± 10 min, `Persistent=true`) | `restic backup /srv/nas --one-file-system`, then `forget --prune` keeping 7 daily, 4 weekly and 6 monthly snapshots |
| `restic-check.timer` | Sunday 02:30 | `restic check --read-data-subset=5%` |

The backup service has `RequiresMountsFor=/srv/nas`, so it never backs up an empty mount point. Snapshots are encrypted by restic on the Pi, so the backup target does not need to be trusted with plaintext.

## 9. Failure modes

| Event | Result | Recovery |
|-------|--------|----------|
| Power cut | Boots, unlocks, mounts, starts services by itself (tested) | none needed |
| SSD unplugged or dead | System boots, SSH works; `/srv/*` not mounted; Samba and Docker stay stopped | reconnect or replace the SSD; restore from restic |
| Key file missing or corrupt | Same as above, without a passphrase prompt (tested) | restore the key file, or add a new one with the recovery passphrase ([LUKS.en.md](LUKS.en.md) §10.1) |
| SD card failure | Pi does not boot; the SSD stays encrypted and intact | new SD card, run the playbook, unlock with the recovery passphrase |
| LUKS header damaged | Partition cannot be opened | `cryptsetup luksHeaderRestore` from the header backup ([LUKS.en.md](LUKS.en.md) §10.3) |
| Wrong secret in the vault | Playbook stops at the check; nothing is changed | fix the vault |
