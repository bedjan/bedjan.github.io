# Návod: instalace a nasazení mobilní úpravy `yt-play` a fronty (`ytq.js`)

Celý blok zkopíruješ jedním Ctrl+C a vložíš do poznámek / Markdownu. Obsahuje:
- kompletní bash skript, který uloží `/usr/local/bin/yt-play-mobile-patch`, udělá zálohu `/usr/local/bin/yt-play` i `/etc/yt-play/ytq.js`, odstraní odkazy `JPG`, vloží mobilní CSS se zdvojenými závorkami pro f-string, ověří syntaxi, doplní kompatibilní automatický posun fronty v `ytq.js` (polling `/ctl` + časovačová pojistka bez `Promise.any` pro starší WebView), případně otevře port `8089/tcp`, restartuje `yt-play.service` a vypíše URL,
- ukázku kompletního výstupu po spuštění.

## Bash skript

```bash
cat <<'EOF' | sudo tee /usr/local/bin/yt-play-mobile-patch >/dev/null
#!/usr/bin/env bash
set -euo pipefail

BIN="/usr/local/bin/yt-play"
YTQ="/etc/yt-play/ytq.js"
PORT="8089"
BAK_BIN="${BIN}.bak.full.$(date +%s)"
BAK_YTQ="${YTQ}.bak.full.$(date +%s)"

if [ ! -f "$BIN" ]; then
  echo "CHYBA: $BIN neexistuje." >&2
  exit 1
fi

cp -a "$BIN" "$BAK_BIN"
echo "Záloha: $BAK_BIN"

if [ -f "$YTQ" ]; then
  cp -a "$YTQ" "$BAK_YTQ"
  echo "Záloha: $BAK_YTQ"
fi

python3 - "$BIN" "$YTQ" <<'PY'
import ast
import re
import sys
from pathlib import Path

p = Path(sys.argv[1])
s = p.read_text(encoding="utf-8")

# 1) Odstraň staré odkazy JPG a předchozí mobilní CSS bloky
s = re.sub(r'<a href="/thumb\?id=[^"]*?"[^>]*>JPG</a>', "", s)
s = re.sub(r'<style id="ytp-mobile-(?:fix|layout)">.*?</style>', "", s, flags=re.S)

# 2) CSS se zdvojenými {{ }} pro Python f-string
css = (
    '<style id="ytp-mobile-fix">'
    'a[href^="/thumb"]{{display:none!important}}'
    '.sbar{{display:flex!important;flex-wrap:wrap!important;gap:4px!important;margin:0 0 8px!important;align-items:center!important}}'
    '.sbar .sbtn{{padding:4px 7px!important;font-size:11.5px!important;line-height:1.15!important;white-space:nowrap!important}}'
    '.row{{display:grid!important;grid-template-columns:116px minmax(0,1fr)!important;grid-template-areas:"thumb meta" "thumb acts"!important;gap:6px 10px!important;align-items:center!important;padding:10px!important}}'
    '.row>.t{{grid-area:meta!important;min-width:0!important}}'
    '.row>img{{grid-area:thumb!important;width:116px!important;max-width:116px!important;height:auto!important;border-radius:6px!important;display:block!important}}'
    '.row>div:last-child{{grid-area:acts!important;display:flex!important;flex-wrap:wrap!important;gap:6px!important;align-items:center!important}}'
    '@media (max-width:420px){{.row{{grid-template-columns:100px minmax(0,1fr)!important;gap:5px 8px!important}}.row>img{{width:100px!important;max-width:100px!important}}.sbar .sbtn{{padding:4px 6px!important;font-size:11px!important}}}}'
    '</style>'
)

# 3) Vložení před /ytq.js (nebo na konec)
marker = '<script src="/ytq.js"></script>'
if marker in s:
    s = s.replace(marker, css + marker, 1)
else:
    s = s + "\n" + css + "\n"

# 4) Kontrola syntaxe bez zápisu do __pycache__
ast.parse(s, filename=str(p))
p.write_text(s, encoding="utf-8")
print("PATCH_AND_AST_OK")

# 5) Kompatibilní automatický posun fronty v /etc/yt-play/ytq.js
ytq = Path(sys.argv[2])
if ytq.exists():
    js = ytq.read_text(encoding="utf-8")
    js = re.sub(
        r'\n\s*var lastPlay=0,wasActive=false,startedAt=Date\.now\(\); setInterval\(function\(\)\{.*?\},5000\);\n?',
        "\n",
        js,
        flags=re.S,
    )
    hook = (
        "\n  var lastPlay=0,wasActive=false,startedAt=Date.now();"
        " setInterval(function(){if(busy||act<0||!q.length)return;"
        " var nowMs=Date.now();"
        " fetch(\"/ctl\").then(function(r){return r.ok?r.text():\"\";})"
        ".then(function(t){var up=String(t||\"\").toUpperCase();"
        " if(/PLAYING|BUFFERING|SENT/.test(up)){wasActive=true;lastPlay=nowMs;}"
        " else if(wasActive&&/IDLE|STOPPED/.test(up)&&(nowMs-lastPlay>4000)){wasActive=false;startedAt=nowMs;if(act+1<q.length)next();}"
        " else if(!wasActive&&(nowMs-startedAt>240000)){startedAt=nowMs;if(act+1<q.length)next();}})"
        ".catch(function(){});},5000);\n"
    )
    if "startedAt" not in js:
        if "  render();" in js:
            js = js.replace("  render();", "  render();" + hook, 1)
        else:
            js = js + hook
    ytq.write_text(js, encoding="utf-8")
    print("YTQ_COMPAT_OK")
PY

# 6) Automatické povolení portu 8089, pokud běží firewall
if command -v ufw >/dev/null 2>&1 && ufw status 2>/dev/null | grep -qi "Status: active"; then
  ufw allow "${PORT}/tcp" >/dev/null
  echo "Firewall (ufw): povolen TCP port ${PORT}"
elif command -v firewall-cmd >/dev/null 2>&1 && firewall-cmd --state >/dev/null 2>&1; then
  firewall-cmd --permanent --add-port="${PORT}/tcp" >/dev/null
  firewall-cmd --reload >/dev/null
  echo "Firewall (firewalld): povolen TCP port ${PORT}"
else
  echo "Firewall: aktivní ufw/firewalld nenalezen (není třeba upravovat)"
fi

# 7) Restart služby s tvrdou pojistkou proti visícímu procesu
if ! systemctl restart yt-play; then
  systemctl stop yt-play || true
  pkill -9 -f '/usr/local/bin/yt-play' 2>/dev/null || true
  systemctl start yt-play
fi

sleep 1
echo "Stav služby: $(systemctl is-active yt-play)"

# 8) Ověření obsahu, ytq.js a výpis IP + portu
curl -sS "[http://127.0.0.1](http://127.0.0.1):${PORT}/?s=test" \
  | grep -oE 'ytp-mobile-fix|grid-template-areas|/thumb\?id=' \
  | sort -u || true
curl -sS "[http://127.0.0.1](http://127.0.0.1):${PORT}/ytq.js" | grep -o "startedAt" | head -n 1 || true

echo "--- Přístupové adresy ---"
echo "Lokálně: [http://127.0.0.1](http://127.0.0.1):${PORT}/"
for ip in $(hostname -I 2>/dev/null || true); do
  echo "Síť:     http://${ip}:${PORT}/"
done
echo "Port:    ${PORT}/tcp"
EOF
sudo chmod +x /usr/local/bin/yt-play-mobile-patch
sudo /usr/local/bin/yt-play-mobile-patch
```

## Očekávaný výstup po spuštění

```text
Záloha: /usr/local/bin/yt-play.bak.full.1766220000
Záloha: /etc/yt-play/ytq.js.bak.full.1766220000
PATCH_AND_AST_OK
YTQ_COMPAT_OK
Firewall: aktivní ufw/firewalld nenalezen (není třeba upravovat)
Stav služby: active
grid-template-areas
ytp-mobile-fix
startedAt
--- Přístupové adresy ---
Lokálně: [http://127.0.0.1:8089/](http://127.0.0.1:8089/)
Síť:     [http://10.0.0.151:8089/](http://10.0.0.151:8089/)
Port:    8089/tcp
```
