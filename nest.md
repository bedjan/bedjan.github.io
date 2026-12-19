#!/usr/bin/env bash
set -euo pipefail

BIN="/usr/local/bin/nest-ctl"
BAK="/tmp/nest-ctl.bak_full"
DATA_DIR="/var/lib/nest-ctl"
STREAMS="${DATA_DIR}/streams.json"
FAVS="${DATA_DIR}/favorites.json"
SVC="nest-ctl"
URL="http://127.0.0.1:8088/"

command -v python3 curl systemctl >/dev/null
[ -f "$BIN" ] || { echo "Chybi $BIN"; exit 1; }

# 1. Záloha před úpravou
[ -f "$BAK" ] || sudo cp -a "$BIN" "$BAK"
sudo cp -a "$BIN" "${BIN}.pre.$(date +%s)"

# 2. Adresář a výchozí JSON soubory (pokud ještě neexistují)
sudo mkdir -p "$DATA_DIR"
if [ ! -f "$FAVS" ]; then
  printf '[]\n' | sudo tee "$FAVS" >/dev/null
fi

# 3. Úprava /usr/local/bin/nest-ctl
sudo python3 - "$BIN" <<'PY'
import pathlib, py_compile, re, sys

path = pathlib.Path(sys.argv[1])
s = path.read_text(encoding="utf-8")

# ThreadingHTTPServer + daemon_threads
s = s.replace(
    "from http.server import BaseHTTPRequestHandler, HTTPServer",
    "from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer",
    1,
)
old_serve = 'HTTPServer(("0.0.0.0", 8088), Handler).serve_forever()'
new_serve = (
    'srv = ThreadingHTTPServer(("0.0.0.0", 8088), Handler)\n'
    '        srv.daemon_threads = True\n'
    '        srv.serve_forever()'
)
if old_serve in s:
    s = s.replace(old_serve, new_serve, 1)

# Popisek tlačítka: Relay -> Web (URL s relay=1 zůstává)
s = s.replace(">Relay</a>", ">Web</a>")

# Čerstvé načtení a atomický zápis favorites.json při kliknutí na hvězdičku
old_fav = 'sid = q["fav"][0]; fav_set.symmetric_difference_update({sid}); favs = sorted(fav_set)\n                json.dump(favs, open(FAV_FILE, "w", encoding="utf-8"), ensure_ascii=False, indent=2)'
new_fav = (
    'sid = str(q["fav"][0]).strip()\n'
    '                cur = [str(x).strip() for x in _read_json(FAV_FILE, []) if str(x).strip()]\n'
    '                fav_set = set(cur)\n'
    '                if sid: fav_set.symmetric_difference_update({sid})\n'
    '                favs = sorted(fav_set)\n'
    '                _tmp = FAV_FILE + ".tmp"\n'
    '                with open(_tmp, "w", encoding="utf-8") as _f:\n'
    '                    json.dump(favs, _f, ensure_ascii=False, indent=2); _f.write("\\n")\n'
    '                os.replace(_tmp, FAV_FILE)'
)
if old_fav in s:
    s = s.replace(old_fav, new_fav, 1)

# Záložky, _gmatch a oprava podmínky pro Oblíbené
lines = s.splitlines(keepends=True)
start = next((i for i, l in enumerate(lines) if "groups = [" in l), None)
if start is None:
    raise SystemExit("Nenalezen radek 'groups = ['")
end = next((i for i in range(start, min(start + 15, len(lines))) if ".lower())]" in lines[i]), None)
if end is None:
    raise SystemExit("Nenalezen konec bloku 'filtered = ['")

replacement = [
    '        groups = ["Oblíbené", "Vše", "České", "Rock", "80s", "90s", "Německé", "Český rozhlas", "Regionální"]\n',
    '        def _gmatch(st_item, g_name):\n',
    '            if g_name == "Vše": return True\n',
    '            sg = st_item.get("group", "Ostatní české")\n',
    '            if g_name == "České": return sg in ("České", "Český rozhlas", "Regionální", "Ostatní české")\n',
    '            return sg == g_name\n',
    '        filtered = [s for s in stations if (s.get("id") in fav_set if group == "Oblíbené" else _gmatch(s, group)) and (not search or search.lower() in (s.get("name","") + " " + s.get("group","")).lower())]\n',
]
lines[start:end + 1] = replacement
s = "".join(lines)

# Pojistka i pro případ, že by starý výraz zůstal jinde
s = s.replace(
    '(group != "Oblíbené" or s.get("id") in fav_set) and _gmatch(s, group)',
    '(s.get("id") in fav_set if group == "Oblíbené" else _gmatch(s, group))',
)

path.write_text(s, encoding="utf-8")
py_compile.compile(str(path), doraise=True)
PY

# 4. Systemd drop-in pro automatický restart
sudo mkdir -p "/etc/systemd/system/${SVC}.service.d"
printf '[Service]\nRestart=always\nRestartSec=2\nTimeoutStopSec=8\n' | sudo tee "/etc/systemd/system/${SVC}.service.d/override.conf" >/dev/null
sudo systemctl daemon-reload

# 5. Kontrola JSON dat
if [ -f "$STREAMS" ]; then
  python3 - "$STREAMS" "$FAVS" <<'PY'
import collections, json, sys
d = json.load(open(sys.argv[1], encoding="utf-8"))
st = d.get("stations", []) if isinstance(d, dict) else d
fav = json.load(open(sys.argv[2], encoding="utf-8"))
ids = {x.get("id") for x in st if isinstance(x, dict)}
counts = collections.Counter(x.get("group", "?") for x in st if isinstance(x, dict))
print("STANIC:", len(st), "SKUPINY:", dict(counts))
print("FAV_COUNT:", len(fav), "FAV_MATCH:", len(set(fav) & ids))
PY
else
  echo "POZOR: $STREAMS neexistuje."
fi

# 6. Restart a čekání na HTTP 200
sudo systemctl restart "$SVC"
code="000"
for _ in 1 2 3 4 5 6 7 8 9 10; do
  code="$(curl -s --max-time 2 -o /dev/null -w "%{http_code}" "$URL" || true)"
  [ "$code" = "200" ] && break
  sleep 0.5
done

echo "HTTP=$code"
if [ "$code" != "200" ]; then
  sudo journalctl -u "$SVC" -n 20 --no-pager -o cat
  exit 1
fi

# 7. Ověření tlačítek, Oblíbených a odezvy
curl -sS --max-time 3 "$URL" | grep -oE '>Nest</a>|>Web</a>' | sort -u
curl -sSG --data-urlencode "g=Oblíbené" "$URL" | grep -oE 'href="/\?fav=[^"]*"' | sort -u || true
for g in "Vše" "České" "Rock" "80s" "90s" "Německé"; do
  curl -sG --data-urlencode "g=$g" -o /dev/null -w "$g: total=%{time_total}s size=%{size_download}\n" "$URL"
done
