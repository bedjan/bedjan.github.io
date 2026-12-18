# Optimalizace Raspberry Pi 2 (Raspberry Pi OS Lite + 8GB SD karta)

Tento návod obsahuje jednořádkové příkazy, které se vyplatí spustit hned po prvním přihlášení přes SSH (`ssh r0@raspberrypi.local`). Cílem je **šetřit 8GB SD kartu**, **uvolnit maximum z 1 GB RAM** a připravit systém pro spolehlivý nepřetržitý provoz.

---

## 1. Aktualizace systému (základ)
První krok po připojení k domácímu routeru – stáhne bezpečnostní záplaty a aktuální balíčky.

```bash
sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y
```

---

## 2. Ochrana SD karty: `tmpfs` (dočasné soubory v RAM) a `noatime`
Přesměruje dočasné složky `/tmp` a `/var/tmp` do operační paměti a vypne zapisování času posledního čtení souborů na SD kartu.

```bash
sudo bash -c 'sed -i "s/defaults/defaults,noatime/" /etc/fstab && echo -e "tmpfs /tmp tmpfs defaults,noatime,nosuid,size=100M 0 0\ntmpfs /var/tmp tmpfs defaults,noatime,nosuid,size=50M 0 0" >> /etc/fstab'
```

---

## 3. Ochrana SD karty: `log2ram` (systémové logy v RAM)
Přesune složku `/var/log` do paměti RAM (40 MB). Na SD kartu se logy zapíšou jen jednou denně a při řádném vypnutí.

```bash
sudo bash -c 'apt-get install -y wget gnupg && VERSION=\$(. /etc/os-release && echo "\(VERSION_CODENAME") && echo "deb [signed-by=/usr/share/keyrings/azlux-archive-keyring.gpg] http://azlux.fr \)VERSION main" > /etc/apt/sources.list.d/azlux.list && wget -qO /usr/share/keyrings/azlux-archive-keyring.gpg https://azlux.fr && apt-get update && apt-get install -y log2ram'
```

---

## 4. Zrychlení 1 GB RAM: `zram` místo pomalého swapu na SD kartě
Vypne klasický odkládací soubor (swap) na SD kartě a zapne komprimovanou paměť v RAM (získáte efektivně cca 1,5 GB RAM bez opotřebení karty).

```bash
sudo bash -c 'dphys-swapfile swapoff && dphys-swapfile uninstall && systemctl disable dphys-swapfile && apt-get install -y zram-tools && echo -e "ALGO=zstd\nPERCENT=50" > /etc/default/zramswap && systemctl enable --now zramswap'
```

---

## 5. Odlehčení systému: Vypnutí zbytečného hardwaru a služeb
Raspberry Pi 2 nemá Bluetooth, Wi-Fi ani mobilní modem. Tento příkaz vypne nepotřebné služby na pozadí a omezí paměť pro grafický čip na minimum (16 MB), čímž uvolní dalších cca 60 MB RAM.

```bash
sudo bash -c 'systemctl disable --now bluetooth.service hciuart.service ModemManager.service triggerhappy.service cups.service 2>/dev/null || true; echo -e "\ngpu_mem=16\ndtparam=audio=off\ncamera_auto_detect=0\ndisplay_auto_detect=0" >> /boot/firmware/config.txt'
```

---

## 6. Bezpečnost a základní nástroje (volitelné, ale doporučené)
Nainstaluje přehledný správce procesů (`htop`), síťové nástroje, firewall (`ufw` s povoleným SSH) a ochranu proti hádání hesla (`fail2ban`).

```bash
sudo bash -c 'apt-get install -y htop mc curl git ufw fail2ban && ufw allow ssh && ufw --force enable && systemctl enable --now fail2ban'
```

---

## 7. Webové rozhraní pro správu přes prohlížeč (Cockpit)
Pokud nechcete vše ovládat jen přes příkazovou řádku, nainstaluje lehký webový panel dostupný na adrese `https://raspberrypi.local:9090`.

```bash
sudo apt install -y cockpit
```

---

## 8. Finální restart a kontrola
Po spuštění výše uvedených kroků Raspberry Pi restartujte, aby se aktivovaly úpravy v `fstab`, `config.txt` a `log2ram`:

```bash
sudo reboot
```

### Rychlé příkazy pro kontrolu po restartu
* **Volné místo na SD kartě a v RAM (`tmpfs` / `log2ram`):** `df -h`
* **Spotřeba operační paměti a `zram`:** `free -h`
* **Teplota procesoru Raspberry Pi:** `vcgencmd measure_temp`

## 9. Jednořádkový skript pro maximální odlehčení Raspberry Pi OS Lite
Pokud už máte Raspberry Pi OS Lite, tímto příkazem odstraníte zbytečné balíčky (triggerhappy, modemmanager, avahi, bluez, man-db), vypnete zbytečné služby a necháte systém na holém základu:

```bash
sudo bash -c 'apt-get purge -y --auto-remove triggerhappy modemmanager bluez bluetooth avahi-daemon cups* man-db apt-listchanges 2>/dev/null || true; systemctl disable --now apt-daily.timer apt-daily-upgrade.timer man-db.timer 2>/dev/null || true; apt-get clean'
```
