# Kompletní průvodce: HP Neverstop Laser 1000w (převzetí, reset, instalace a údržba)

## 1. Převzetí tiskárny z druhé ruky: Co si ohlídat
Než začnete cokoliv nastavovat, udělejte kontrolu hardwaru a vytiskněte si stavovou zprávu přímo z tlačítek tiskárny:

* **Vytištění stavové stránky:** Zapněte tiskárnu a podržte tlačítko **Informace (i)** na 3 sekundy. Vytiskne se přehled, kde uvidíte zbývající kapacitu toneru, stav zobrazovacího válce a počet vytištěných stran.
* **Životnost zobrazovacího válce (HP 104A):** Tiskárna nemá klasickou kazetu, ale samostatný optický válec s životností **20 000 stran**. Pokud má tiskárna najeto kolem 18–20 tisíc stran, čeká vás investice do nového válce (originál stojí kolem 1 700 Kč, neoriginální od cca 900 Kč).
* **Kvalita tisku a podávání papíru:** Zkontrolujte, zda na vytištěné informační stránce nejsou svislé šmouhy, tečky nebo šedý závoj (známka poškrábaného či opotřebovaného válce) a zda tiskárna plynule bere papír ze zásobníku.
* **Kontrola plnicího otvoru:** Otevřete horní kryt a zkontrolujte posuvný kryt plnicího portu vpravo – nesmí být poškozený ani ucpaný zaschlým tonerem.

---

## 2. Kompletní reset do továrního nastavení
Aby se vymazala Wi-Fi síť, heslo a případný PIN předchozího majitele:

* **Reset Wi-Fi a sítě (nejrychlejší):** Na zapnuté tiskárně stiskněte a podržte současně tlačítko **Wi-Fi** a tlačítko **Storno (červený křížek)** po dobu **3 až 5 sekund**. Kontrolka Wi-Fi začne blikat modře – tiskárna je odpojená od staré sítě a připravená na nové nastavení.
* **Úplný tovární reset přes webové rozhraní (EWS):** Pokud se k tiskárně připojíte přes USB nebo Wi-Fi Direct, zjistěte z informační stránky její IP adresu (u Wi-Fi Direct bývá `192.168.223.1`). Zadejte ji do internetového prohlížeče, přejděte do záložky **System (Systém) > Service (Servis)** a klikněte na **Restore defaults (Obnovit výchozí nastavení)**. *(Poznámka: Počítadlo vytištěných stran se tímto nevynuluje).*

---

## 3. Návod na připojení: Od nejjednoduššího po pokročilé

### A. Nejjednodušší: Přes USB kabel (Windows i Debian)
* **Windows 10 / 11:** Propojte tiskárnu kabelem USB-A / USB-B. Windows si ovladač stáhnou samy přes Windows Update. Pro pokročilejší nastavení tisku si můžete z webu [Podpory HP](https://hp.com) stáhnout pouze *Základní ovladače (Basic Drivers)* bez nutnosti instalovat aplikaci HP Smart.
* **Linux Debian:** Moderní Debian používá systém CUPS a bezovladačový tisk (IPP). Stačí tiskárnu připojit přes USB, otevřít v systému správce tisku (*Nastavení > Tiskárny* nebo rozhraní na `http://localhost:631`) a tiskárna se sama objeví jako *HP Neverstop Laser 1000w*.

### B. Středně pokročilé: Připojení k domácí Wi-Fi bez aplikace
Pokud nechcete tiskárnu na kabelu a nechcete používat mobilní aplikaci:
1. **Přes tlačítko WPS:** Podržte tlačítko **Wi-Fi** na tiskárně (3 sekundy, dokud nebliká) a do 2 minut stiskněte tlačítko **WPS** na vašem routeru. Jakmile kontrolka na tiskárně svítí trvale modře, je v síti.
2. **Přes webové rozhraní (bez WPS):** Zapněte na tiskárně **Wi-Fi Direct** (tlačítko s ikonou mobilu/signálu), vytiskněte si informační stránku (podržet **i** na 3 s) a připojte počítač k Wi-Fi síti tiskárny (`DIRECT-xx-HP Neverstop...`). V prohlížeči otevřete adresu `http://192.168.223.1`, přejděte do sekce **Networking (Síť) > Wireless (Bezdrátová síť)**, vyberte svou domácí Wi-Fi a zadejte heslo. Poté počítač přepněte zpět na domácí Wi-Fi.

### C. Pokročilé: Nastavení v Linux Debian (HPLIP a pevná IP)
V Debianu funguje tiskárna spolehlivě přes balíček **HPLIP** (HP Linux Imaging and Printing):
1. **Instalace balíčků:** V terminálu nainstalujte podporu pro HP a grafickou utilitu:
   ```bash
   sudo apt update && sudo apt install hplip hplip-gui
   ```
2. **Spuštění průvodce:** Spusťte v terminálu příkaz `hp-setup`. Zvolte typ připojení (*USB* nebo *Network/Ethernet/Wireless*), průvodce tiskárnu najde, stáhne případný proprietární plug-in a nakonfiguruje ji v CUPS.
3. **Statická IP adresa (doporučeno pro Wi-Fi):** Aby tiskárna v Debianu po restartu routeru „nezmizela“, nastavte jí v administraci vašeho routeru (DHCP rezervace) nebo přímo v jejím webovém rozhraní (EWS) pevnou IP adresu. Tiskárnu pak v Debianu přidáte natvrdo přes protokol `ipp://VAŠE_IP_ADRESA/ipp/print`.

---

## 4. Doplňování toneru: Kde, čím a jak
Tato tiskárna nepoužívá výměnné kazety, ale sype se do ní tonerový prášek pomocí speciální „injekční stříkačky“ (Toner Reload Kit).

* **Čím doplňovat:** Používejte náplně s označením **HP 103A** (1 balení = 2 500 stran, cca 300–350 Kč) nebo výhodnější dvojbalení **HP 103AD** (2× 2 500 stran, cca 550 Kč). Koupíte je v běžných e-shopech s elektronikou (Alza, CZC/Allegro, Datart) i ve specializovaných obchodech s tonery. *(Poznámka: Lze koupit i neoriginální plnicí sady od cca 200 Kč, ale originál je u tohoto typu plnění jistější kvůli mechanismu pístu).*
* **Kdy doplňovat:** Na předním panelu tiskárny je ukazatel hladiny toneru se **3 čárkami** (+1 / +2). Tiskárna dovolí doplnit toner až ve chvíli, kdy hladina klesne a rozsvítí se bílá ikona **Doplnit toner (+1 nebo +2)**. Pokud se ji pokusíte doplnit dříve, zásobník je plný a pojistka vás nepustí.
* **Jak postupovat při doplňování:**
  1. Vezměte tubu s tonerem a **několikrát s ní silně zatřeste**, aby se prášek uvnitř uvolnil (zabráníte tím zaseknutí pístu).
  2. Odstraňte oranžovou pojistku a víčko z tuby.
  3. Na tiskárně odsuňte krytku plnicího otvoru (vpravo nahoře pod víkem).
  4. Zasuňte tubu do otvoru a **otočte jí o 180° po směru hodinových ručiček**, dokud nezacvakne.
  5. Zatlačte píst tuby úplně dolů až na doraz – tím se toner vytlačí do zásobníku tiskárny.
  6. Otočte tubou o 180° zpět proti směru hodinových ručiček, vytáhněte ji a zavřete krytku na tiskárně.

---

## 5. Co si u tiskárny dlouhodobě hlídat
* **Netlačit píst silou:** Pokud jde píst při doplňování ztuha, vyjměte tubu a znovu ji protřepejte. Násilným zatlačením můžete ulomit plastový mechanismus plnicího portu.
* **Sledovat ukazatel +1 / +2:** Jedna tuba (2 500 stran) zvedne ukazatel o jeden stupeň. Pokud tiskárna ukazuje +2, můžete doplnit dvě tuby najednou.
* **Čistota uvnitř tiskárny:** Pokud při doplňování přece jen unikne trochu prášku, nikdy ho nevysávejte běžným domácím vysavačem (jemný toner projde filtrem a zničí motor vysavače) – otřete ho pouze suchým nebo lehce navlhčeným hadříkem.
