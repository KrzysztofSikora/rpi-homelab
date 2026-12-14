# Audyt bezpieczeństwa — rpi-homelab

**Polski** · [English](SECURITY_REPORT.en.md)

**Data:** 2026-12-14 (wersja 5)
**Zakres:** playbook, inventory, wszystkie role, `group_vars`, pliki Grafany i Prometheusa, wyniki wdrożenia i testów LUKS na `rpi4-1`. Vault (sekrety) nie jest częścią tego repozytorium.
**Ograniczenie:** stan urządzenia oceniono na podstawie kodu i wyników poleceń z wdrożenia. Rzeczy do potwierdzenia są w sekcji „Do sprawdzenia na Pi”.

## Podsumowanie

Pi jest teraz dobrze zabezpieczone jak na serwer domowy:

- SSH przyjmuje tylko klucze;
- sudo wymaga hasła;
- zapora wpuszcza tylko to, co potrzebne;
- kontenery są dostępne tylko lokalnie;
- dane na SSD są zaszyfrowane (LUKS2) i odblokowują się same po restarcie, co zostało przetestowane;
- aktualizacje instalują się automatycznie.

Nie ma ustaleń o wadze wysokiej. **Najważniejszy brak to kopia zapasowa.** Po zaszyfrowaniu dysku awaria SSD albo uszkodzenie nagłówka LUKS bez kopii oznacza nieodwracalną utratę danych. Pliki cloud-init z sekretami na partycji rozruchowej zostały odcięte od kontenerów, a ryzyko fizyczne zaakceptowano.

| # | Problem | Waga |
|---|---------|------|
| 1 | Brak kopii zapasowej danych NAS | Średnia |
| 2 | cloud-init: sekrety na partycji rozruchowej | Niska (ograniczone, ryzyko zaakceptowane) |
| 3 | Kopie nagłówków LUKS przechowywane na stacji z Ansible | Niska |
| 4 | Kontenery monitoringu bez ograniczeń uprawnień | Niska |
| 5 | Przypięte obrazy bez procesu aktualizacji | Niska |
| 6 | Sprawdzenie klucza GPG przepuszcza plik z dodatkowymi kluczami | Niska |
| 7 | `smb.conf` edytowany przez `ini_file` bez walidacji | Niska |
| 8 | `nmbd` wyłączony, ale niezamaskowany | Niska |
| 9 | `parted` z `label: gpt` może nadpisać tablicę partycji | Niska |
| 10 | Niezgodne wersje Ansible i `community.docker` | Niska (częściowo rozwiązane) |
| 11 | Mostek USB SSD nie obsługuje TRIM | Informacyjnie |
| 12 | fail2ban w praktyce chroni niewiele | Informacyjnie |

## Naprawione

| Problem | Rozwiązanie | Potwierdzone na Pi |
|---------|-------------|--------------------|
| Logowanie hasłem przez SSH | `01-hardening.conf`: tylko klucze, bez roota, `AllowUsers pi` | — |
| Tailscale otwierał wszystkie porty | tylko `22/tcp`, stara reguła usunięta | — |
| Sudo bez hasła | `010_pi-nopasswd` usunięty po sprawdzeniu hasła z vaulta | ✅ `sudo` pyta o hasło |
| Brak szyfrowania SSD | LUKS2 (Adiantum), plik klucza na SD, hasło awaryjne w drugim slocie, kopie nagłówków | ✅ testy T1, T2, T4, T5, T6 |
| Usługi pisały na kartę SD bez SSD | `RequiresMountsFor` dla Dockera i Samby | ✅ T4: `smbd` nie startuje bez `/srv/nas` |
| Logi Dockera bez limitu | sterownik `local`, 10 MB × 3 | — |
| Aktualizacje tylko z Debiana | dodatkowo źródła Raspberry Pi i Dockera, restart o 4:00 | — |
| Obrazy `:latest` | przypięte wersje (nginx przez digest) | — |
| Nginx z pełnymi uprawnieniami | `cap_drop: ALL`, `read_only`, `tmpfs` | — |
| Grafana `admin/admin` | hasło z vaulta, synchronizowane przy każdym uruchomieniu | — |
| Samba na koncie `pi` | `nasuser` z `nologin`, SMB3, szyfrowanie, bez NetBIOS | — |
| Hasła Samby i Grafany nie trafiały na Pi | sprawdzanie i ustawianie przy niezgodności | — |
| Klucz GPG Dockera bez weryfikacji | `assert` na odcisk | — |
| Playbook nie był idempotentny | drugie uruchomienie daje `changed=0` | ✅ |
| `--check` nie działał | `check_mode: false` przy zadaniach tylko do odczytu | — |

## Otwarte ustalenia

### 1. Brak kopii zapasowej danych NAS — średnia

**Gdzie:** `group_vars/raspberry/vars.yml` (`backup_restic_repository: ""`)

Rola `backup` jest gotowa, ale wyłączona. Po wdrożeniu LUKS brak kopii waży więcej niż wcześniej: uszkodzone pierwsze 16 MiB partycji (nagłówek LUKS) albo awaria SSD oznaczają utratę wszystkiego. Kopia nagłówka pozwala naprawić tylko sam nagłówek. Szyfrowanie nie chroni też przed usunięciem plików ani przed ransomware na komputerze z zamontowanym udziałem.

**Zalecenie:** wybrać cel kopii, najlepiej inny komputer albo chmurę, a nie dysk podłączony do Pi, i ustawić `backup_restic_repository`. Instrukcja jest w `README.md`.

### 2. cloud-init: sekrety na partycji rozruchowej — niska (ograniczone, ryzyko zaakceptowane)

**Gdzie:** `/boot/firmware/user-data` i `/boot/firmware/network-config`. Raspberry Pi Imager zapisuje tam konfigurację pierwszego uruchomienia (hash hasła użytkownika, hasło Wi-Fi). Partycja FAT nie ma uprawnień, więc pliki są czytelne dla wszystkich, a cloud-init jest nadal aktywny.

Urządzenie łączy się wyłącznie przez Wi-Fi, a utrata sieci po restarcie jest nieakceptowalna (brak dostępu konsolowego). Dlatego **nie** wyłączono cloud-init ani nie przeniesiono plików, mimo że konfiguracja Wi-Fi jest zapisana również w `/etc/netplan/90-NM-*.yaml` (`0600`).

**Zastosowane ograniczenie:** jedynym procesem poza administratorem, który mógł czytać te pliki, był kontener `node-exporter` (montuje cały system plików hosta). W `compose.yml` jego `/host/boot/firmware` przykrywa pusty `tmpfs`. Przetestowano: bez `tmpfs` kontener widzi pliki partycji rozruchowej, z `tmpfs` katalog jest pusty, reszta systemu pozostaje widoczna.

**Zaakceptowane ryzyko:**

- Osoba z fizycznym dostępem do karty SD odczyta hasło Wi-Fi. Taka osoba i tak ma plik klucza do SSD (zob. `LUKS.md`, punkt 5).
- Ponowne zamontowanie `/boot/firmware` w trakcie działania przykryje `tmpfs` w kontenerze (`rslave`) aż do jego restartu.

**Pełna poprawka:** przy dostępie fizycznym lub kablowym włączyć `security_disable_cloud_init: true`. Zadanie sprawdza, że `wlan0` jest w netplanie poza plikami cloud-init, wyłącza cloud-init i przenosi pliki do `/root/cloud-init-backup` (`0600`). Warto rozważyć zmianę hasła Wi-Fi.

### 3. Kopie nagłówków LUKS przechowywane na stacji z Ansible — niska

**Gdzie:** `luks-headers/` w katalogu projektu (`0600`, w `.gitignore`).

Kopia nagłówka razem z hasłem awaryjnym otwiera SSD. Hasło jest w vaulcie, którego hasło nie jest zapisane na dysku, więc samo przejęcie stacji nie wystarczy. Jednak stacja, repozytorium i kopie nagłówków w jednym miejscu to niepotrzebne skupienie ryzyka.

**Zalecenie:** przenieść `luks-headers/*.img` w dwa miejsca poza stację (zaszyfrowany nośnik, menedżer haseł) i usunąć je z katalogu projektu. Nie tworzyć pliku `.vault_pass`.

### 4. Kontenery monitoringu bez ograniczeń uprawnień — niska

**Gdzie:** `roles/monitoring/files/compose.yml`

Nginx jest ograniczony, a Prometheus, Grafana i node-exporter nie. Działają jako użytkownicy nie-root, a porty są tylko na `127.0.0.1`.

**Zalecenie:** dla każdej usługi `security_opt: ["no-new-privileges:true"]` i `cap_drop: [ALL]`, a dla node-exportera i Prometheusa także `read_only: true`. Każdą zmianę przetestuj osobno.

### 5. Przypięte obrazy bez procesu aktualizacji — niska

Obrazy kontenerów nie aktualizują się automatycznie. Prometheus, Grafana i node-exporter są przypięte tylko tagiem.

**Zalecenie:** Renovate albo stały termin przeglądu, np. raz w miesiącu.

### 6. Sprawdzenie klucza GPG przepuszcza plik z dodatkowymi kluczami — niska

**Gdzie:** `roles/docker/tasks/main.yml`

`assert` sprawdza tylko, czy odcisk Dockera występuje w pliku. Plik z dodatkowym kluczem przejdzie test, a `signed_by` zaufa obu kluczom.

**Zalecenie:** dodać warunek `docker_gpg_key.stdout_lines | select('match', '^pub:') | list | length == 1`.

### 7. `smb.conf` edytowany przez `ini_file` bez walidacji — niska

**Gdzie:** `roles/samba/tasks/main.yml`

Cztery zadania `ini_file` zmieniają `smb.conf` bez `testparm`. Samba słucha na wszystkich interfejsach, a port 445 jest dostępny tylko z LAN, bo tak ustawia ufw.

**Zalecenie:** jeden szablon `smb.conf.j2` z `validate: testparm -s %s`, `interfaces = lo eth0` i `bind interfaces only = yes`.

### 8. `nmbd` wyłączony, ale niezamaskowany — niska

Automatyczna aktualizacja Samby może go ponownie włączyć. Wystarczy dodać `masked: true`.

### 9. `parted` z `label: gpt` może nadpisać tablicę partycji — niska

**Gdzie:** `roles/storage/tasks/main.yml`

Dotyczy tylko nowego dysku z tablicą partycji inną niż GPT. Obecny dysk ma GPT.

**Zalecenie:** przed partycjonowaniem sprawdzić `parted -s /dev/sda print` i przerwać, jeśli tablica istnieje i nie jest GPT.

### 10. Niezgodne wersje Ansible i `community.docker` — niska (częściowo rozwiązane)

Na stacji z `ansible-core` 2.16 używana była kolekcja `community.docker` 5.x, która tej wersji oficjalnie nie wspiera. Wersje kolekcji są teraz opisane w `requirements.yml`, a CI sprawdza projekt na aktualnym `ansible-core`.

**Zalecenie:** na stacji sterującej używać `ansible-core` ≥ 2.17 (np. przez `pipx`) albo instalować kolekcje z `requirements.yml` do katalogu projektu.

### 11. Mostek USB SSD nie obsługuje TRIM — informacyjnie

`blkdiscard` zwrócił `Operation not supported`. Skutki:

- opcja `discard` w crypttab nic nie robi;
- SSD z czasem może zwolnić;
- dane usunięte z zaszyfrowanych partycji zostają fizycznie na dysku, ale w postaci zaszyfrowanej, więc nie ma to wpływu na poufność.

### 12. fail2ban w praktyce chroni niewiele — informacyjnie

Logowanie hasłem jest wyłączone, a `ignoreip` zwalnia cały LAN. fail2ban nie szkodzi, ale nie jest istotną ochroną.

## Do sprawdzenia na Pi

| Co | Polecenie | Oczekiwany wynik |
|----|-----------|------------------|
| SSH bez haseł | `sudo sshd -T \| grep -Ei 'passwordauth\|kbdinteractive\|permitrootlogin'` | wszystkie `no` |
| Zapora | `sudo ufw status numbered` | na `tailscale0` tylko `22/tcp` |
| Źródła aktualizacji | `apt-cache policy \| grep -E 'o=Raspberry Pi Foundation\|o=Docker'` | obie linie są obecne |
| fail2ban | `sudo fail2ban-client status sshd` | jail działa |
| cloud-init | `sudo docker exec node-exporter ls -A /host/boot/firmware` | pusty wynik |

## Ograniczenia szyfrowania (przypomnienie)

Plik klucza jest na karcie SD. Szyfrowanie chroni dane, gdy ktoś zabierze **sam SSD**, ale nie wtedy, gdy zabierze całe Pi z kartą, ani przed atakiem na działający system. Szczegóły i silniejsza alternatywa (Clevis + Tang) są w `LUKS.md`, w punkcie 5.

## Sekrety

- `vault.yml` jest zaszyfrowany (`$ANSIBLE_VAULT;1.1;AES256`) i nie jest publikowany (wzór: `group_vars/raspberry/vault.yml.example`). Zawiera hasło `pi`, hasło awaryjne LUKS i hasła Samby, Grafany i restic. **Hasło do vaulta jest teraz kluczem do całego systemu** i musi być mocne.
- Hasło vaulta nie jest zapisane w pliku.
- `.gitignore` pomija `vault.yml`, `.vault_pass*`, `.env`, `luks-headers/` i `*.decrypted`.
- Kopie nagłówków LUKS są poza repozytorium, ale w katalogu projektu (zob. punkt 3).

## Kolejność dalszych prac

1. Kopia zapasowa (punkt 1).
2. Pełne wyłączenie cloud-init przy fizycznym dostępie do urządzenia (punkt 2).
3. Przeniesienie kopii nagłówków LUKS (punkt 3).
4. Drobne poprawki w kodzie: punkty 6, 8 i 10.
5. Pozostałe według potrzeb.

## Znane ograniczenia projektu

- Użytkownik `pi`, wydanie `trixie` i architektura `arm64` są zakodowane w rolach.
- Brak testów integracyjnych (Molecule); rola LUKS była testowana ręcznie w kontenerze z urządzeniami loop.
