#!/usr/bin/env bash
set -euo pipefail

BIN="/usr/local/bin/nest-ctl"
BAK="/tmp/nest-ctl.bak_groups"
STREAMS="/var/lib/nest-ctl/streams.json"
SVC="nest-ctl"
URL="http://127.0.0.1:8088/"

# 1. Kontrola základních nástrojů a cílového skriptu
command -v python3 curl systemctl >/dev/null
[ -f "$BIN" ] || { echo "Chybi $BIN"; exit 1; }

# 2. První záloha (nepřepisuje existující čistou zálohu)
[ -f "$BAK" ] || sudo cp -a "$BIN" "$BAK"
sudo cp -a "$BIN" "${BIN}.pre.$(date +%s)"

# 3. Úprava groups + _gmatch + filtered v /usr/local/bin/nest-ctl
sudo python3 - "$BIN" <<'PY'
import pathlib, py_compile, sys

path = pathlib.Path(sys.argv[1])
lines = path.read_text(encoding="utf-8").splitlines(keepends=True)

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
    '        filtered = [s for s in stations if (group != "Oblíbené" or s.get("id") in fav_set) and _gmatch(s, group) and (not search or search.lower() in (s.get("name","") + " " + s.get("group","")).lower())]\n',
]

lines[start:end + 1] = replacement
path.write_text("".join(lines), encoding="utf-8")
py_compile.compile(str(path), doraise=True)
PY

# 4. Kontrola struktury streams.json (pokud existuje)
if [ -f "$STREAMS" ]; then
  python3 - "$STREAMS" <<'PY'
import collections, json, sys
data = json.load(open(sys.argv[1], encoding="utf-8"))
stations = data.get("stations", []) if isinstance(data, dict) else data
counts = collections.Counter(x.get("group", "?") for x in stations if isinstance(x, dict))
print("STANIC:", len(stations), "SKUPINY:", dict(counts))
PY
else
  echo "POZOR: $STREAMS neexistuje (ocakava se objekt s klicem 'stations')."
fi

# 5. Restart služby a čekání na HTTP 200
sudo systemctl restart "$SVC"
code="000"
for _ in 1 2 3 4 5 6 7 8; do
  code="$(curl -s -o /dev/null -w "%{http_code}" "$URL" || true)"
  [ "$code" = "200" ] && break
  sleep 0.5
done

echo "HTTP=$code"
if [ "$code" != "200" ]; then
  sudo journalctl -u "$SVC" -n 15 --no-pager -o cat
  exit 1
fi

# 6. Ověření záložek a odezvy
curl -sS --max-time 3 "$URL" | grep -oE 'href="/\?g=[^"]+"' | sort -u
for g in "Vše" "České" "Rock" "80s" "90s" "Německé"; do
  curl -sG --data-urlencode "g=$g" -o /dev/null -w "$g: total=%{time_total}s size=%{size_download}\n" "$URL"
done
