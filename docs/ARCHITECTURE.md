# Architektura usług

**Polski** · [English](ARCHITECTURE.en.md)

Ten dokument opisuje, co działa na Raspberry Pi i jak usługi są ze sobą połączone. Pokazuje też, gdzie są dane i co się dzieje przy starcie systemu oraz przy awariach. Role Ansible, które to budują, opisuje [README](../README.md).

## 1. Przegląd

```mermaid
flowchart LR
    subgraph LAN["Sieć domowa (lan_subnet)"]
        PC["Stacja robocza<br/>(Ansible, klient SMB)"]
    end
    subgraph TS["Tailscale (opcjonalnie)"]
        Remote["Urządzenie zdalne"]
    end

    subgraph Pi["Raspberry Pi 4 (Raspberry Pi OS trixie, arm64)"]
        UFW{{"ufw<br/>domyślnie deny"}}
        SSHD["sshd<br/>tylko klucze"]
        F2B["fail2ban"]
        SMBD["smbd<br/>SMB3, szyfrowanie"]

        subgraph Docker["Docker Engine (dane na SSD)"]
            NGINX["hello-web (nginx)<br/>127.0.0.1:8080"]
            GRAF["Grafana<br/>127.0.0.1:3000"]
            PROM["Prometheus<br/>127.0.0.1:9090"]
            NODE["node-exporter<br/>wewnętrzny :9100"]
        end

        RESTIC["timery restic<br/>(opcjonalnie)"]
    end

    subgraph SSD["SSD na USB, LUKS2"]
        NAS["/srv/nas"]
        DOCK["/srv/docker"]
    end

    Backup[("Cel kopii<br/>SFTP / REST / S3")]

    PC -- "22/tcp" --> UFW
    PC -- "445/tcp" --> UFW
    Remote -- "22/tcp przez tailscale0" --> UFW
    UFW --> SSHD
    UFW --> SMBD
    F2B -. "blokady" .-> UFW
    SMBD --> NAS
    Docker --> DOCK
    GRAF --> PROM --> NODE
    RESTIC -- "odczyt" --> NAS
    RESTIC -- "zaszyfrowane snapshoty" --> Backup
```

Z zewnątrz Pi dostępne są tylko dwie usługi: SSH i Samba. Interfejsy WWW (Grafana, Prometheus, nginx) nasłuchują na `127.0.0.1`, a dostęp do nich daje tunel SSH:

```
ssh -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 pi@<adres-pi>
```

## 2. Dostęp sieciowy

| Usługa | Nasłuchuje na | Dostępna z | Zabezpieczenia |
|--------|---------------|------------|----------------|
| SSH | `0.0.0.0:22` | podsieć LAN; Tailscale (`tailscale0`) | ufw; tylko klucze; `PermitRootLogin no`; `AllowUsers pi`; fail2ban (5 nieudanych prób w 10 min → blokada na 1 h) |
| Samba | `0.0.0.0:445` | podsieć LAN | ufw; minimum SMB3; `smb encrypt = desired`; osobny `nasuser` z powłoką `nologin`; NetBIOS wyłączony, `nmbd` zatrzymany |
| Grafana | `127.0.0.1:3000` | tylko Pi (tunel SSH) | hasło administratora z Ansible Vault, synchronizowane przy każdym uruchomieniu |
| Prometheus | `127.0.0.1:9090` | tylko Pi (tunel SSH) | niewystawiony |
| hello-web (nginx) | `127.0.0.1:8080` | tylko Pi (tunel SSH) | obraz przypięty przez digest; `cap_drop: ALL`; system plików tylko do odczytu |
| node-exporter | sieć Dockera, `:9100` | tylko kontener Prometheusa | niepublikowany; partycja rozruchowa przykryta pustym `tmpfs` |

Polityka zapory: ruch przychodzący blokowany, wychodzący dozwolony. Interfejs Tailscale ma otwarty tylko port `22/tcp`. Wcześniej otwarty był cały interfejs; rola usuwa tę regułę, jeśli ją znajdzie.

## 3. Układ dysków

```
microSD (mmcblk0)                          SSD na USB (/dev/sda, GPT)
├─ /boot/firmware   FAT                    ├─ sda1  100 GB  LUKS2 ─ nas_crypt    ─ ext4 → /srv/nas
└─ /                ext4                   ├─ sda2  150 GB  LUKS2 ─ docker_crypt ─ ext4 → /srv/docker
   ├─ /etc/cryptsetup-keys.d/*.key (0400)  └─ wolne miejsce (nieprzydzielone)
   └─ /root/luks-headers/*.img   (0600)
```

| Ścieżka | Zawartość | Właściciel / uprawnienia |
|---------|-----------|--------------------------|
| `/srv/nas` | udział Samby `NAS` | `root:nas`, `2770` (setgid: nowe pliki dostają grupę `nas`) |
| `/srv/docker/data` | `data-root` Dockera (obrazy, kontenery, wolumeny) | `0710`, tak jak ustawia Docker |
| `/srv/docker/apps/hello` | statyczna strona nginx | `0755` |
| `/srv/docker/apps/monitoring` | projekt Compose, dane Prometheusa i Grafany, `.env` z hasłem Grafany (`0600`) | |

Na karcie SD jest tylko system operacyjny i pliki kluczy LUKS. Wszystkie dane użytkowników i stan kontenerów są na SSD, więc karta nie jest obciążana ciągłymi zapisami.

### Szyfrowanie

- **Format:** LUKS2 z `xchacha12,aes-adiantum-plain64`, klucz 256 bitów, sektory 4096 bajtów. Pi 4 nie ma instrukcji AES. W pomiarze Adiantum osiągnął 245/259 MiB/s (szyfrowanie/deszyfrowanie), a AES-XTS 77/84 MiB/s.
- **Slot 0:** losowy, 64-bajtowy plik klucza na karcie SD (`/etc/cryptsetup-keys.d/<nazwa>.key`, `0400`), do odblokowania bez udziału człowieka.
- **Slot 1:** hasło awaryjne przechowywane w Ansible Vault i w menedżerze haseł.
- **Kopie nagłówków** są na Pi w `/root/luks-headers/` i są pobierane na stację z Ansible. Potem trzeba je przenieść poza tę stację.

**Model zagrożeń:** szyfrowanie chroni dane, gdy ktoś zabierze albo wyrzuci **sam SSD**. Nie chroni przed kimś, kto zabierze także kartę SD albo ma już roota na działającym systemie. Szczegóły, alternatywa (Clevis + Tang) i pełne procedury odzyskiwania są w [LUKS.md](LUKS.md).

## 4. Kolejność startu i zależności

Po zaniku zasilania Pi ma wrócić do pracy samo, bez konsoli i bez pytania o hasło.

```mermaid
flowchart TD
    A["systemd-cryptsetup-generator<br/>czyta /etc/crypttab"] --> B["systemd-cryptsetup@nas_crypt<br/>systemd-cryptsetup@docker_crypt<br/>(plik klucza, headless, limit 30 s)"]
    B --> C["/dev/mapper/*_crypt"]
    C --> D["srv-nas.mount<br/>srv-docker.mount<br/>(nofail)"]
    D -- "RequiresMountsFor=/srv/nas" --> E["smbd.service"]
    D -- "RequiresMountsFor=/srv/docker" --> F["docker.service"]
    F --> G["kontenery<br/>restart: unless-stopped"]
```

| Mechanizm | Gdzie | Po co |
|-----------|-------|-------|
| `headless=true` | `/etc/crypttab` | System nigdy nie czeka na hasło na konsoli, której nikt nie obserwuje. |
| `nofail`, `x-systemd.device-timeout=30s` | `crypttab`, `fstab` | Brak SSD albo jego zablokowanie nie przełącza systemu w tryb awaryjny. SSH nadal startuje. |
| drop-iny `RequiresMountsFor=` | `smbd.service.d/`, `docker.service.d/` | Bez SSD Samba i Docker w ogóle nie startują, zamiast zapisywać dane do pustych katalogów na karcie SD. |

Pomiary na urządzeniu: `nas_crypt` odblokowuje się w 6,1 s, a `docker_crypt` w 3,6 s. Po zaniku zasilania ext4 odtwarza dziennik, a partycje są zamontowane 12–15 s po starcie. Docker czeka potem około 35 s na `network-online.target`.

## 5. Kontenery

| Kontener | Obraz | Zarządzany przez | Zabezpieczenia |
|----------|-------|------------------|----------------|
| `hello-web` | `nginx@sha256:…` (digest) | `community.docker.docker_container` | `cap_drop: ALL` i 4 przywrócone uprawnienia, `read_only`, `tmpfs` dla `/run`, `/tmp` i cache |
| `prometheus` | `prom/prometheus:v3.17.0` | Docker Compose | użytkownik nie-root z obrazu, port tylko na localhost |
| `grafana` | `grafana/grafana:13.4.0` | Docker Compose | użytkownik nie-root z obrazu, port tylko na localhost, gotowe źródło danych i dashboard |
| `node-exporter` | `quay.io/prometheus/node-exporter:v1.13.1` | Docker Compose | system plików hosta tylko do odczytu; `/host/boot/firmware` ukryty |

Wszystkie kontenery używają sterownika logów `local` z limitem 3 plików po 10 MB. Limit jest ustawiony globalnie w `daemon.json` i powtórzony w Compose. Plik `daemon.json` jest sprawdzany przez `dockerd --validate` przed zapisem.

**Przepływ monitoringu:** node-exporter odczytuje metryki hosta z `/host`. Prometheus pobiera je co 15 s przez sieć Compose. Grafana czyta dane z Prometheusa przez gotowe źródło danych. Dashboard „Raspberry Pi — Server Monitoring” pokazuje:
- użycie CPU, także na rdzeń, i jego częstotliwość;
- temperaturę;
- RAM i swap;
- ruch sieciowy;
- zajętość `/srv/nas` i `/srv/docker`.

## 6. Sekrety

```mermaid
flowchart LR
    V["group_vars/raspberry/vault.yml<br/>(Ansible Vault, poza gitem)"] --> A["ansible-playbook<br/>--ask-vault-pass"]
    A -- "hasło become" --> S["sudo na Pi"]
    A -- "stdin, no_log" --> SMB["smbpasswd (nasuser)"]
    A -- ".env 0600" --> G["administrator Grafany"]
    A -- "luks_device, no_log" --> L["slot awaryjny LUKS"]
    A -- "/etc/restic/password 0600" --> R["restic"]
```

- Vault nigdy nie trafia do repozytorium, nawet zaszyfrowany. Każdy, kto ma jego kopię, mógłby łamać hasło offline, a vault zawiera hasło awaryjne LUKS.
- Sekrety trafiają na Pi przez stdin albo zmienne środowiskowe, nigdy jako argumenty polecenia, które inni użytkownicy widzą w `ps`. Zadania, które ich używają, mają `no_log: true`.
- Każde hasło jest **sprawdzane przed zmianą**:
  - hasło sudo jest weryfikowane z `/etc/shadow`, zanim zostanie usunięte sudo bez hasła;
  - hasło Samby jest sprawdzane przez `smbclient`;
  - hasło Grafany jest sprawdzane przez jej API.

  Złe hasło w vaulcie zatrzymuje więc playbook, zamiast odciąć administratorowi dostęp.

## 7. Aktualizacje

- **System operacyjny:** `unattended-upgrades` aktualizuje pakiety Debiana, Raspberry Pi Foundation i Docker CE, a w razie potrzeby restartuje system o 4:00. Dzięki automatycznemu odblokowaniu LUKS taki restart jest bezpieczny.
- **Kontenery:** obrazy są przypięte (nginx przez digest, pozostałe przez tag) i aktualizuje się je przez zmianę wersji w repozytorium. Obrazy nie aktualizują się automatycznie.

## 8. Kopia zapasowa (opcjonalna)

Rola `backup` jest wyłączona, dopóki nie zostanie ustawione `backup_restic_repository`.

| Jednostka | Harmonogram | Działanie |
|-----------|-------------|-----------|
| `restic-backup.timer` | codziennie 01:30 (± 10 min, `Persistent=true`) | `restic backup /srv/nas --one-file-system`, potem `forget --prune` z zachowaniem 7 dziennych, 4 tygodniowych i 6 miesięcznych snapshotów |
| `restic-check.timer` | niedziela 02:30 | `restic check --read-data-subset=5%` |

Usługa kopii ma `RequiresMountsFor=/srv/nas`, więc nigdy nie zrobi kopii pustego punktu montowania. restic szyfruje snapshoty na Pi, więc miejsce docelowe nie musi być zaufane.

## 9. Scenariusze awarii

| Zdarzenie | Skutek | Odzyskanie |
|-----------|--------|------------|
| Zanik zasilania | system sam startuje, odblokowuje dyski, montuje je i uruchamia usługi (przetestowane) | niepotrzebne |
| SSD odłączony albo uszkodzony | system startuje, SSH działa; `/srv/*` niezamontowane; Samba i Docker zatrzymane | podłączyć albo wymienić SSD; odtworzyć dane z restic |
| Brak albo uszkodzenie pliku klucza | jak wyżej, bez pytania o hasło (przetestowane) | przywrócić plik klucza albo dodać nowy hasłem awaryjnym ([LUKS.md](LUKS.md) §10.1) |
| Awaria karty SD | Pi nie startuje; SSD zostaje zaszyfrowany i nienaruszony | nowa karta SD, uruchomienie playbooka, odblokowanie hasłem awaryjnym |
| Uszkodzony nagłówek LUKS | partycji nie da się otworzyć | `cryptsetup luksHeaderRestore` z kopii nagłówka ([LUKS.md](LUKS.md) §10.3) |
| Złe hasło w vaulcie | playbook zatrzymuje się na sprawdzeniu; nic nie jest zmieniane | poprawić vault |
