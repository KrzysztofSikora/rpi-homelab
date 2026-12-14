# Szyfrowanie SSD (LUKS2) z automatycznym odblokowaniem

**Polski** · [English](LUKS.en.md)

**Data:** 2026-12-14
**Kod:** `roles/storage/tasks/luks.yml`, `roles/storage/defaults/main.yml`, `group_vars/raspberry/vars.yml`
**Stan:** wdrożone na `rpi4-1` 2026-12-14 (szyfr Adiantum). Dane sprzed migracji świadomie porzucono, więc pominięto kopiowanie z punktu 7. Wyniki testów są w punkcie 11.

> Każdy krok oznaczony **⛔ STOP** zmienia lub niszczy dane na dysku. Wykonujesz go sam, po sprawdzeniu poprzednich kroków. Ansible nigdy nie sformatuje partycji, na której jest system plików.

---

## 1. Założenia

- Po zaniku zasilania Pi uruchamia się sam i bez wpisywania hasła odblokowuje obie partycje SSD: `/dev/sda1` (NAS, `/srv/nas`) i `/dev/sda2` (Docker, `/srv/docker`).
- Docker, Samba i kopia zapasowa nie startują, dopóki odpowiednia partycja nie jest odblokowana i zamontowana.
- Gdy SSD nie da się odblokować, system i tak się uruchamia, a SSH działa. Usługi zależne od SSD po prostu nie startują.
- Istnieje hasło awaryjne i kopia nagłówków, które pozwalają odzyskać dane po utracie karty SD.

## 2. Architektura

```
karta microSD (system, niezaszyfrowana)
 └─ /etc/cryptsetup-keys.d/nas.key, docker.key   (64 losowe bajty, root, 0400)
 └─ /etc/crypttab ──► systemd-cryptsetup@nas_crypt.service ──► /dev/mapper/nas_crypt
                     systemd-cryptsetup@docker_crypt.service ─► /dev/mapper/docker_crypt
 └─ /etc/fstab ─────► srv-nas.mount (/srv/nas), srv-docker.mount (/srv/docker)
                        ▲                           ▲
 smbd.service ──────────┘ RequiresMountsFor         │
 restic-backup.service ─┘ RequiresMountsFor         │
 docker.service ────────────────────────────────────┘ RequiresMountsFor
```

Karta SD jest niezaszyfrowana, a partycje SSD nie są systemem głównym. Odblokowanie robi więc systemd po zamontowaniu karty, z plików klucza w `/etc`. Nie trzeba zmieniać initramfs ani `cmdline.txt`.

### Klucze (sloty LUKS)

| Slot | Klucz | Gdzie jest | Do czego |
|------|-------|------------|----------|
| 0 | plik klucza, 64 losowe bajty | karta SD, `/etc/cryptsetup-keys.d/<nazwa>.key` | automatyczne odblokowanie przy starcie |
| 1 | hasło awaryjne | vault (`vault_luks_recovery_passphrase`) i menedżer haseł poza repozytorium | odzyskiwanie, nowy plik klucza po utracie karty SD |

Każda partycja ma osobny plik klucza. Hasło awaryjne jest wspólne.

### `/etc/crypttab`

```
nas_crypt    UUID=<uuid LUKS sda1> /etc/cryptsetup-keys.d/nas.key    luks,discard,headless=true,nofail,x-systemd.device-timeout=30s
docker_crypt UUID=<uuid LUKS sda2> /etc/cryptsetup-keys.d/docker.key luks,discard,headless=true,nofail,x-systemd.device-timeout=30s
```

| Opcja | Znaczenie |
|-------|-----------|
| `UUID=` | identyfikator nagłówka LUKS. Działa, nawet gdy dysk dostanie inną nazwę niż `sda` |
| `headless=true` | systemd nigdy nie pyta o hasło. Bez tego, przy złym pliku klucza, start czekałby na hasło, którego nikt nie wpisze |
| `nofail` | błąd odblokowania nie zatrzymuje startu systemu |
| `x-systemd.device-timeout=30s` | jeśli SSD nie ma, system czeka na niego 30 s zamiast domyślnych 90 s |
| `discard` | przekazuje TRIM do SSD (wydajność i żywotność; zob. ograniczenia) |

### `/etc/fstab`

```
/dev/mapper/nas_crypt    /srv/nas    ext4 defaults,nofail,x-systemd.device-timeout=30s 0 0
/dev/mapper/docker_crypt /srv/docker ext4 defaults,nofail,x-systemd.device-timeout=30s 0 0
```

Zadanie `ansible.posix.mount` zastępuje dotychczasowe wpisy `UUID=… /srv/nas`, bo rozpoznaje wpis po ścieżce montowania.

### Zależności systemd

1. `docker.service` ma `RequiresMountsFor=/srv/docker`, `smbd.service` i `restic-backup.service` mają `RequiresMountsFor=/srv/nas`. Te drop-iny już istnieją.
2. `srv-nas.mount` zależy od `dev-mapper-nas_crypt.device`. Tę zależność dodaje `systemd-fstab-generator`.
3. `dev-mapper-nas_crypt.device` wymaga `systemd-cryptsetup@nas_crypt.service`. Tę zależność dodaje `systemd-cryptsetup-generator` na podstawie crypttab.

Jeśli odblokowanie się nie uda, montowanie nie nastąpi, a Docker i Samba nie wystartują. Nie zapiszą też niczego do pustego katalogu na karcie SD. `docker.socket` nie obejdzie tej blokady, bo uruchamia ten sam `docker.service`.

## 3. Ochrona przed formatowaniem (Ansible)

Kod tworzy kontener LUKS tylko wtedy, gdy spełnione są **jednocześnie** cztery warunki:

1. `storage_luks_enabled: true`.
2. `blkid -p` nie znajduje na partycji **żadnej** sygnatury. Partycję z ext4 (albo czymkolwiek innym) rola odrzuca z komunikatem „wykonaj migrację według LUKS.md”, nawet jeśli podasz potwierdzenie.
3. Partycja jest podana jawnie w `storage_luks_format_confirm` z linii poleceń (`-e`). Bez tego pusta partycja również zatrzymuje playbook.
4. Zadania dodające klucze działają tylko na istniejącym kontenerze LUKS albo na partycji potwierdzonej w punkcie 3. Moduł `luks_device` z `state: present` sformatowałby każde urządzenie, które nie jest LUKS, dlatego ten warunek musi być jawny.

Do tego `community.general.filesystem` z `force: false` tworzy ext4 w kontenerze tylko wtedy, gdy kontener nie ma jeszcze systemu plików.

**Idempotentność:**

- pliki klucza są tworzone tylko wtedy, gdy ich nie ma (`creates`);
- klucze są dodawane tylko wtedy, gdy jeszcze nie otwierają kontenera (moduł sprawdza je przez `--test-passphrase`);
- kopia nagłówka jest robiona tylko wtedy, gdy jej nie ma.

Drugie uruchomienie daje `changed=0`.

## 4. Kopie nagłówków

Uszkodzenie nagłówka LUKS (pierwsze 16 MiB partycji) oznacza utratę wszystkich danych, nawet z poprawnym hasłem.

- Rola wykonuje `cryptsetup luksHeaderBackup` do `/root/luks-headers/<nazwa>.img` (`0400`, katalog `0700`). Ta kopia służy do szybkiej naprawy, gdy uszkodzi się sam SSD.
- Rola pobiera kopie na komputer z Ansible do `luks-headers/rpi4-1-<nazwa>.img`. Katalog jest w `.gitignore`.
- **Przenieś je w dwa miejsca poza Pi**, np. na zaszyfrowany pendrive i do menedżera haseł jako załącznik. Nie commituj ich: kopia nagłówka razem z hasłem awaryjnym z vaulta otwiera dane.
- Po każdej zmianie slotów (nowy plik klucza, zmiana hasła, usunięcie slotu) zrób nową kopię. Usuń `/root/luks-headers/*.img` na Pi i lokalne kopie, potem uruchom `--tags storage`. **Stara kopia nagłówka nadal zawiera stare sloty.**

## 5. Ograniczenia bezpieczeństwa: klucz na karcie microSD

Automatyczne odblokowanie oznacza, że klucz musi leżeć na urządzeniu w postaci jawnej. To świadomy kompromis.

**Przed czym chroni:**

| Sytuacja | Chroni? |
|----------|---------|
| Ktoś zabiera **sam SSD** albo go kopiuje | ✅ tak |
| SSD trafia na serwis (RMA), do sprzedaży albo do utylizacji | ✅ tak |
| Ktoś zabiera **całe Pi razem z kartą SD** | ❌ nie: plik klucza jest na karcie, odblokowanie zajmuje minutę |
| Ktoś kopiuje kartę SD i osobno ma dostęp do SSD | ❌ nie |
| Atak zdalny na działający system (np. przejęty kontener, SSH) | ❌ nie: partycje są otwarte, a root odczyta plik klucza |
| Ransomware na komputerze z zamontowanym udziałem | ❌ nie: przed tym chroni kopia zapasowa (restic) |

**Inne ograniczenia:**

- **Kopie i obrazy karty SD zawierają pliki klucza.** Traktuj je jak hasło.
- **Usunięcie lub zmiana pliku klucza nie gwarantuje, że zniknie z karty SD.** Mechanizm rozkładania zapisów (wear leveling) w karcie zostawia stare bloki. Jeśli karta wpadnie w cudze ręce, jedyną pewną reakcją jest nowy klucz główny: `cryptsetup reencrypt` (zob. punkt 10.4). Samo usunięcie slotu nie wystarczy.
- **Dane sprzed migracji mogą pozostać fizycznie na SSD**, w blokach zapasowych albo nieobjętych TRIM. `blkdiscard` w procedurze migracji to ogranicza, ale nie daje gwarancji. Pełną pewność daje tylko secure erase całego dysku albo jego zniszczenie.
- **Hasło awaryjne jest w vaulcie w repozytorium.** Kto ma repozytorium i hasło do vaulta, ma też hasło awaryjne. Hasło do vaulta musi być mocne i nie może leżeć w repozytorium.
- **`discard` ujawnia, które bloki są zajęte.** Napastnik z samym SSD widzi, ile danych jest na partycji, ale nie widzi ich treści. Przyjęty kompromis dla żywotności SSD.
- **LUKS nie chroni integralności danych.** Napastnik z dostępem do zapisu na SSD może je uszkodzić, ale nie odczytać ani nie podmienić w kontrolowany sposób.

**Silniejsza alternatywa, gdyby była potrzebna:** Clevis + Tang (Network-Bound Disk Encryption). Pi odblokowuje dysk tylko wtedy, gdy w sieci domowej działa serwer Tang, np. na innym komputerze. Skradzione Pi poza domem się nie odblokuje. Pi 4 nie ma modułu TPM, więc to jedyna sensowna opcja automatycznego odblokowania bez klucza na karcie. Można ją dodać później jako dodatkowy slot, bez ponownego formatowania.

## 6. Wydajność na Pi 4

Procesor Pi 4 (BCM2711) **nie ma sprzętowego AES**, więc AES-XTS może ograniczać przepustowość SSD i Samby. Przed formatowaniem porównaj wydajność szyfrów:

```
sudo cryptsetup benchmark -c aes-xts-plain64 -s 512
sudo cryptsetup benchmark -c xchacha12,aes-adiantum-plain64 -s 256
```

Jeśli Adiantum jest wyraźnie szybszy (na Pi 4 zwykle jest), ustaw w `group_vars/raspberry/vars.yml` przed formatowaniem:

```yaml
storage_luks_cipher: xchacha12,aes-adiantum-plain64
storage_luks_key_size: 256
```

Szyfru nie da się zmienić później bez `cryptsetup reencrypt`.

## 7. Migracja istniejących partycji

Obecne `sda1` i `sda2` zawierają niezaszyfrowane ext4 z danymi. Plan wykorzystuje wolne miejsce na SSD: partycje zajmują 0–250 GB dysku o pojemności około 500 GB. Dane są najpierw kopiowane na tymczasową partycję, a oryginały kasowane dopiero po sprawdzeniu kopii.

### Etap 0: przygotowanie (bez zmian na dysku)

1. Dodaj do vaulta (`ansible-vault edit group_vars/raspberry/vault.yml`):
   ```yaml
   vault_luks_recovery_passphrase: "<np. wynik: openssl rand -base64 32>"
   ```
   Zapisz to samo hasło w menedżerze haseł, poza repozytorium.
2. Sprawdź, że kopia zapasowa działa (rola `backup`, zob. `README.md`). Uruchom ją ręcznie i odtwórz jeden plik testowo:
   ```
   sudo systemctl start restic-backup.service
   sudo sh -c 'set -a; . /etc/restic/restic.env; restic snapshots'
   ```
3. Sprawdź rozmiary danych i wolne miejsce:
   ```
   df -h /srv/nas /srv/docker
   sudo du -sh /srv/docker/apps
   sudo parted -s /dev/sda unit GB print free
   ```
   Wolne miejsce po 250 GB musi pomieścić dane z `/srv/nas` i `/srv/docker/apps`.
4. Porównaj szyfry (punkt 6) i ustaw `storage_luks_cipher`.

### Etap 1: ⛔ STOP — tymczasowa partycja (zmiana tablicy partycji, bez utraty danych)

```
sudo parted -s /dev/sda mkpart migracja ext4 250GB 100%
sudo mkfs.ext4 -L migracja /dev/sda3
sudo mkdir -p /mnt/migracja && sudo mount /dev/sda3 /mnt/migracja
```

Sprawdź przed wykonaniem, że `/dev/sda3` jeszcze nie istnieje (`lsblk /dev/sda`).

### Etap 2: kopia danych (przestój usług)

```
sudo systemctl stop restic-backup.timer smbd docker.socket docker
sudo rsync -aHAX --numeric-ids --info=progress2 /srv/nas/ /mnt/migracja/nas/
sudo rsync -aHAX --numeric-ids --info=progress2 /srv/docker/apps/ /mnt/migracja/docker-apps/
```

`/srv/docker/data` (obrazy i warstwy Dockera) nie jest kopiowany, bo Docker pobierze obrazy ponownie. Dane Grafany i Prometheusa są w `/srv/docker/apps`.

**Weryfikacja kopii.** Oba polecenia nie mogą nic wypisać:

```
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /srv/nas/ /mnt/migracja/nas/
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /srv/docker/apps/ /mnt/migracja/docker-apps/
```

### Etap 3: ⛔ STOP — DESTRUKCYJNY: skasowanie sda1 i sda2

Wykonaj dopiero po pozytywnej weryfikacji z etapu 2 i potwierdzeniu, że kopia restic istnieje.

```
sudo umount /srv/nas /srv/docker
sudo wipefs -a /dev/sda1 /dev/sda2
sudo blkdiscard -f /dev/sda1 && sudo blkdiscard -f /dev/sda2
```

Jeśli `blkdiscard` zgłosi, że operacja nie jest obsługiwana (częste przy mostkach USB), nadpisz partycje zerami. Trwa to kilka minut na każde 100 GB:

```
sudo dd if=/dev/zero of=/dev/sda1 bs=4M status=progress oflag=direct
sudo dd if=/dev/zero of=/dev/sda2 bs=4M status=progress oflag=direct
```

Polecenie `dd` kończy się komunikatem „No space left on device”. To normalne.

### Etap 4: ⛔ STOP — szyfrowanie przez Ansible

W `group_vars/raspberry/vars.yml` ustaw `storage_luks_enabled: true`, a następnie:

```
ansible-playbook -i inventory/hosts.ini playbook.yml --ask-vault-pass --tags storage \
  -e '{"storage_luks_format_confirm": ["/dev/sda1", "/dev/sda2"]}'
```

Rola:

1. tworzy pliki klucza;
2. formatuje **tylko** puste, potwierdzone partycje jako LUKS2;
3. dodaje hasło awaryjne;
4. zapisuje crypttab;
5. odblokowuje partycje przez systemd;
6. tworzy ext4;
7. montuje partycje;
8. robi kopie nagłówków i pobiera je na komputer.

`storage_luks_format_confirm` podawaj tylko w tym jednym poleceniu. Nigdy nie wpisuj go do plików.

### Etap 5: przywrócenie danych

```
sudo rsync -aHAX --numeric-ids --info=progress2 /mnt/migracja/nas/ /srv/nas/
sudo mkdir -p /srv/docker/apps
sudo rsync -aHAX --numeric-ids --info=progress2 /mnt/migracja/docker-apps/ /srv/docker/apps/
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /mnt/migracja/nas/ /srv/nas/
sudo rsync -aHAXn --checksum --numeric-ids --itemize-changes /mnt/migracja/docker-apps/ /srv/docker/apps/
```

Ostatnie dwa polecenia nie mogą nic wypisać.

### Etap 6: uruchomienie usług

```
ansible-playbook -i inventory/hosts.ini playbook.yml --ask-vault-pass
```

Playbook odtworzy `/srv/docker/data`, pobierze obrazy, uruchomi kontenery, Sambę i timery kopii. Sprawdź udział NAS z komputera, Grafanę (przez tunel SSH) i `docker ps`.

### Etap 7: testy restartu

Wykonaj testy z punktu 8, co najmniej T1–T4.

### Etap 8: ⛔ STOP — DESTRUKCYJNY: usunięcie partycji tymczasowej

Partycja tymczasowa zawiera **niezaszyfrowaną** kopię danych. Usuń ją dopiero po udanych testach:

```
sudo umount /mnt/migracja
sudo wipefs -a /dev/sda3
sudo blkdiscard -f /dev/sda3        # albo dd jak w etapie 3
sudo parted -s /dev/sda rm 3
```

### Etap 9: commit

Zacommituj `storage_luks_enabled: true` w `group_vars/raspberry/vars.yml`. Przenieś kopie nagłówków z `luks-headers/` w bezpieczne miejsca (punkt 4).

## 8. Procedura testowania

| Test | Jak | Oczekiwany wynik |
|------|-----|------------------|
| **T1** zwykły restart | `sudo reboot` | po ok. 1–2 min wszystko działa (polecenia niżej) |
| **T2** zanik zasilania | wyjmij zasilacz przy pracującym Pi, włóż po 10 s | jak T1. W `sudo dmesg \| grep -i ext4` może się pojawić odtworzenie dziennika (`recovery complete`); to normalne |
| **T3** brak SSD | wyłącz Pi, odłącz SSD, włącz | system startuje, SSH działa po ok. 1–2 min. `systemctl status docker smbd` pokazuje `dependency failed`. Na karcie SD nie ma nowego `/srv/docker/data` |
| **T4** brak pliku klucza | `sudo mv /etc/cryptsetup-keys.d/nas.key /root/nas.key.bak && sudo reboot` | system startuje, `/srv/nas` nie jest zamontowany, `smbd` nie działa, Docker działa. Następnie ręczne odblokowanie (punkt 10.1) i przywrócenie pliku (`mv` z powrotem) |
| **T5** kopia nagłówka | `sudo cryptsetup open --test-passphrase --header /root/luks-headers/nas.img /dev/sda1` (podaj hasło awaryjne) | brak błędu. Test niczego nie zmienia, a potwierdza, że kopia nagłówka i hasło otwierają dysk |
| **T6** hasło awaryjne | `sudo cryptsetup open --test-passphrase /dev/sda1` | brak błędu |
| **T7** kopia zapasowa | odtwórz plik: `restic restore latest --target /tmp/test --include /srv/nas/<plik>` | plik zgodny z oryginałem |

**Sprawdzenie po T1, T2 i T4:**

```
systemctl status 'systemd-cryptsetup@*' --no-pager
findmnt /srv/nas /srv/docker
systemctl is-active docker smbd restic-backup.timer
docker ps
journalctl -b -u 'systemd-cryptsetup@*' --no-pager
```

Ostatnie polecenie pokazuje między innymi czas odblokowania. Przy kluczu w pliku to zwykle 1–3 s, bo wyprowadzanie klucza argon2id trwa.

## 9. Co zostało przetestowane

Test w kontrolowanym środowisku: kontener Debian trixie, dwa pliki obrazów jako dyski (loop devices), atrapa `systemctl`. Nie był to test na Raspberry Pi.

| Test | Wynik |
|------|-------|
| Partycja z ext4 i danymi, potwierdzenie formatowania podane | ✅ playbook zatrzymany, dane nienaruszone |
| Pusta partycja bez potwierdzenia | ✅ playbook zatrzymany, nic nie sformatowano |
| Puste partycje z potwierdzeniem | ✅ LUKS2 (`aes-xts-plain64`, sektor 4096), 2 sloty, crypttab, fstab, montowanie, kopie nagłówków |
| Drugie uruchomienie | ✅ `changed=0` |
| Usunięty plik klucza (utrata karty SD) | ✅ nowy plik dodany hasłem awaryjnym, dane nienaruszone |
| Plik klucza i hasło awaryjne otwierają kontener | ✅ |

**Nie przetestowano:**

- prawdziwego startu systemu z systemd: generatorów crypttab i fstab, `headless=true`, zależności `RequiresMountsFor`;
- wydajności na Pi;
- `blkdiscard` przez mostek USB użytego SSD.

Te rzeczy sprawdza procedura z punktu 8.

## 10. Odzyskiwanie

### 10.1 Plik klucza nie działa, ale karta SD jest sprawna

```
sudo systemctl stop smbd
sudo cryptsetup open /dev/disk/by-uuid/<uuid LUKS> nas_crypt     # podaj hasło awaryjne
sudo systemctl start srv-nas.mount smbd
```

Potem uruchom `ansible-playbook … --tags storage`. Jeśli plik klucza jest uszkodzony, usuń go przed uruchomieniem. Rola utworzy nowy i doda go hasłem awaryjnym.

### 10.2 Awaria karty SD (nowa karta, ten sam SSD)

1. Zainstaluj Raspberry Pi OS na nowej karcie (użytkownik `pi`, ten sam klucz SSH).
2. Uruchom cały playbook, z `storage_luks_enabled: true` i **bez** `storage_luks_format_confirm`. Rola wygeneruje nowe pliki klucza i doda je do LUKS hasłem awaryjnym.
3. Usuń sloty starych plików klucza:
   ```
   sudo cryptsetup luksDump /dev/sda1                                    # lista slotów
   sudo cryptsetup open --test-passphrase -v --key-file /etc/cryptsetup-keys.d/nas.key /dev/sda1   # "Key slot N unlocked"
   sudo cryptsetup open --test-passphrase -v /dev/sda1                   # slot hasła awaryjnego
   ```
   ⛔ STOP: `sudo cryptsetup luksKillSlot /dev/sda1 <slot starego pliku>`. Usuń wyłącznie slot, który nie jest ani nowym plikiem klucza, ani hasłem awaryjnym. Powtórz dla `/dev/sda2`.
4. Zrób nowe kopie nagłówków (punkt 4) i usuń stare.

### 10.3 Uszkodzony nagłówek LUKS na SSD

`cryptsetup luksDump /dev/sda1` zgłasza błąd, a kopia nagłówka działa (test T5).

⛔ STOP, operacja nadpisuje nagłówek: `sudo cryptsetup luksHeaderRestore /dev/sda1 --header-backup-file /root/luks-headers/nas.img`. Jeśli karta SD też nie działa, użyj kopii spoza Pi.

### 10.4 Karta SD skradziona lub skopiowana przez kogoś obcego

Usunięcie slotu nie wystarczy, bo stary plik klucza razem ze starą kopią nagłówka nadal otwiera dane. Trzeba wygenerować nowy klucz główny:

⛔ STOP: `sudo cryptsetup reencrypt /dev/sda1` (LUKS2 obsługuje ponowne szyfrowanie bez odmontowywania; trwa długo). Powtórz dla `sda2`. Potem wykonaj kroki 2–4 z punktu 10.2 i zmień hasło awaryjne.

### 10.5 Awaria SSD

Nowy dysk: zaktualizuj `storage_disk_model_pattern` i zakres rozmiaru w `group_vars` (rola sprawdza model i rozmiar przed partycjonowaniem). Najpierw partycje (rola storage), potem etap 4 z potwierdzeniem nowych, pustych partycji. Następnie odtworzenie danych NAS z restic:

```
restic restore latest --target / --include /srv/nas
```

Na koniec uruchom cały playbook.

## 11. Wdrożenie na rpi4-1 (2026-12-14)

**Przebieg:** dane na SSD nie były potrzebne, więc zamiast pełnej migracji z punktu 7 wykonano tylko:

1. zatrzymanie usług, `umount` i `wipefs -a` na `sda1` i `sda2`;
2. etap 4 (Ansible z `storage_luks_format_confirm`);
3. dwa uruchomienia całego playbooka; drugie dało `changed=0`.

**Ustalenia:**

- **Szyfr:** `xchacha12,aes-adiantum-plain64`, klucz 256 bitów. Wynik `cryptsetup benchmark` na Pi: Adiantum 245/259 MiB/s (szyfrowanie/deszyfrowanie), AES-XTS 77/84 MiB/s.
- **TRIM:** `blkdiscard` zwrócił `Operation not supported`. Mostek USB tego SSD nie obsługuje TRIM, więc opcja `discard` w crypttab nic nie robi, a stare dane z ext4 pozostały fizycznie na dysku. Nie były potrzebne ani poufne.
- **Kopie nagłówków:** są w `/root/luks-headers/` na Pi i w `luks-headers/` na komputerze z Ansible (`0600`). Trzeba je jeszcze przenieść w bezpieczne miejsca (punkt 4).

**Wyniki testów:**

| Test | Wynik |
|------|-------|
| T6 hasło awaryjne | ✅ |
| T5 kopia nagłówka i hasło awaryjne | ✅ |
| T1 zwykły restart | ✅ odblokowanie `nas_crypt` 6,1 s, `docker_crypt` 3,6 s; obie partycje zamontowane; Docker, Samba i 4 kontenery działają |
| T2 zanik zasilania | ✅ ext4 `recovery complete` na obu partycjach, montowanie 12–15 s po starcie, usługi działają |
| T4 brak pliku klucza | ✅ system startuje; `nas_crypt` kończy się błędem bez pytania o hasło (`headless`); `/srv/nas` niezamontowany; `smbd` nieaktywny; Docker działa. Po przywróceniu klucza wszystko wraca |
| T3 start bez SSD | nie wykonano (ten sam mechanizm `RequiresMountsFor` potwierdził T4) |

**Uwaga:** Docker po każdym starcie przez około 35 s ma stan `activating`, bo czeka na `network-online.target`. To normalne i nie jest związane z LUKS.

