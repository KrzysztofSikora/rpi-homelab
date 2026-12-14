# rpi-homelab

**Polski** · [English](README.en.md)

Projekt Ansible, który z Raspberry Pi 4 z dyskiem SSD na USB robi zabezpieczony serwer domowy: zaszyfrowany NAS (Samba), kontenery Docker i monitoring (Prometheus i Grafana). Po zaniku zasilania sam odblokowuje zaszyfrowane dyski i uruchamia wszystkie usługi.

Projekt działa na prawdziwym urządzeniu. Wdrożenie szyfrowania oraz testy restartu, zaniku zasilania i odzyskiwania są opisane razem z wynikami.

## Najważniejsze cechy

- **Szyfrowanie dysku z automatycznym startem:**
  - LUKS2 na obu partycjach SSD, odblokowywany przy starcie plikiem klucza;
  - hasło awaryjne w drugim slocie i kopie nagłówków;
  - szyfr Adiantum wybrany na podstawie pomiaru: Pi 4 nie ma instrukcji AES, a Adiantum był 3 razy szybszy od AES-XTS.
- **Ochrona przed własnymi błędami:**
  - przed partycjonowaniem playbook sprawdza model i rozmiar dysku;
  - partycja zostanie sformatowana tylko wtedy, gdy jest pusta **i** wskazana jawnie;
  - hasła są weryfikowane przed zaostrzeniem uprawnień, więc złe hasło w vaulcie nie odetnie dostępu do roota;
  - konfiguracja jest walidowana przed zapisem (`sshd -t`, `dockerd --validate`, `testparm`, `apt-config`).
- **Bezpieczne zachowanie bez dysku:** bez SSD Samba i Docker nie startują (`RequiresMountsFor`), więc nic nie trafia na kartę SD. System nadal się uruchamia i jest dostępny przez SSH.
- **Minimalna ekspozycja:**
  - z zewnątrz dostępne są tylko SSH (wyłącznie klucze) i SMB3, i tylko z LAN lub Tailscale;
  - wszystkie interfejsy WWW nasłuchują na `127.0.0.1`;
  - sudo wymaga hasła.
- **Idempotentność:** drugie uruchomienie daje `changed=0`, a `--check --diff` działa dla całego playbooka.
- **CI:** `ansible-lint` w profilu `production`, sprawdzenie składni i walidacja pliku Compose.

## Architektura

```
LAN / Tailscale ──► ufw ──► sshd (tylko klucze)
                       └──► smbd (SMB3) ──► /srv/nas ─────┐
                                                          ├─ LUKS2 na SSD (USB)
Docker ─ nginx, Prometheus, Grafana, node-exporter ─► /srv/docker ┘
  (wszystko na 127.0.0.1; dostęp przez tunel SSH)
```

Pełny opis jest w **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**: dostęp sieciowy, układ dysków, zależności przy starcie, przepływ sekretów i scenariusze awarii.

## Role

| Rola | Zakres |
|------|--------|
| `security` | utwardzenie SSH, ufw, fail2ban, automatyczne aktualizacje (Debian, Raspberry Pi, Docker; restart o 4:00), sudo z hasłem, opcjonalne wyłączenie cloud-init |
| `storage` | sprawdzenie dysku, partycje GPT, a potem zwykły ext4 (`plain.yml`) albo LUKS2 z plikami kluczy, crypttab, fstab i kopiami nagłówków (`luks.yml`) |
| `docker` | Docker CE z oficjalnego repozytorium (weryfikacja odcisku klucza GPG), dane na SSD, rotacja logów, start tylko z zamontowanym SSD |
| `web` | przykładowy kontener nginx: przypięty przez digest, bez uprawnień jądra, system plików tylko do odczytu |
| `samba` | udział NAS dla osobnego użytkownika bez powłoki, tylko SMB3, szyfrowanie, bez NetBIOS, dostęp tylko z LAN |
| `backup` | kopie zapasowe NAS przez restic z timerami systemd, retencją i cotygodniowym sprawdzaniem (wyłączone, dopóki nie podasz repozytorium) |
| `monitoring` | Prometheus, Grafana i node-exporter w Docker Compose, z gotowym źródłem danych i dashboardem |

## Wymagania

- Raspberry Pi 4 z Raspberry Pi OS (Debian trixie, arm64) i użytkownikiem `pi` z kluczem SSH
- dysk SSD na USB
- na komputerze sterującym: `ansible-core` ≥ 2.16 i kolekcje z `requirements.yml`

## Szybki start

```bash
ansible-galaxy collection install -r requirements.yml

# 1. Inventory i sieć
$EDITOR inventory/hosts.ini                 # adres Pi
$EDITOR group_vars/raspberry/vars.yml       # podsieć LAN, model/rozmiar SSD, LUKS, kopia zapasowa

# 2. Sekrety (nigdy w repozytorium; vault.yml jest w .gitignore)
cp group_vars/raspberry/vault.yml.example group_vars/raspberry/vault.yml
$EDITOR group_vars/raspberry/vault.yml
ansible-vault encrypt group_vars/raspberry/vault.yml

# 3. Podgląd zmian, potem wdrożenie
ansible-playbook playbook.yml --ask-vault-pass --check --diff
ansible-playbook playbook.yml --ask-vault-pass
```

Pojedyncze role uruchomisz przez `--tags`, np. `--tags security`.

### Włączenie szyfrowania

Szyfrowanie **usuwa dane** z istniejących partycji, dlatego jest zabezpieczone dwa razy:

1. trzeba ustawić `storage_luks_enabled: true`;
2. każdą pustą partycję trzeba podać w poleceniu.

```bash
ansible-playbook playbook.yml --ask-vault-pass --tags storage \
  -e '{"storage_luks_format_confirm": ["/dev/sda1", "/dev/sda2"]}'
```

Jeśli na partycji jest system plików, playbook przerywa działanie. Procedura migracji z punktami kontrolnymi, plan testów i scenariusze odzyskiwania są w [docs/LUKS.md](docs/LUKS.md).

### Włączenie kopii zapasowej

Ustaw `backup_restic_repository` (np. `sftp:backup@192.168.1.10:/srv/restic/rpi4-1`) i `vault_restic_password`, a potem uruchom playbook z `--tags backup`. Repozytorium zostanie zainicjowane automatycznie.

## Weryfikacja

| Sprawdzenie | Wynik |
|-------------|-------|
| Drugie uruchomienie playbooka | `changed=0` |
| `--check --diff` | bez błędów |
| `ansible-lint` (profil production) | 0 błędów |
| Rola LUKS na urządzeniach loop w kontenerze | nie formatuje istniejącego ext4; nie formatuje pustej partycji bez potwierdzenia; ponowne uruchomienie daje `changed=0`; utracony plik klucza zostaje zastąpiony nowym przy użyciu hasła awaryjnego |
| Na urządzeniu | zwykły restart, zanik zasilania, brak pliku klucza, hasło awaryjne i kopia nagłówka: wszystkie zaliczone |

## Dokumentacja

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): architektura usług
- [docs/LUKS.md](docs/LUKS.md): projekt szyfrowania, migracja, testy, odzyskiwanie
- [docs/SECURITY_REPORT.md](docs/SECURITY_REPORT.md): audyt bezpieczeństwa i otwarte ustalenia

## Znane ograniczenia

- Plik klucza LUKS jest na karcie SD. Szyfrowanie chroni skradziony lub wyrzucony **SSD**, ale nie skradzione Pi razem z kartą. Silniejsza alternatywa (Clevis + Tang) jest opisana w dokumentacji.
- Użytkownik `pi`, wydanie `trixie` i architektura `arm64` są zakodowane w rolach.
- Brak testów Molecule. Rola `storage` była testowana ręcznie na urządzeniach loop.
- Pełna lista otwartych ustaleń jest w raporcie bezpieczeństwa.
