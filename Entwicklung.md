# Entwicklung

## Aufbau

```
custom_components/dsh_bridge/
  __init__.py         Setup, Plattform-Forwarding, Reload bei Options-Änderung
  config_flow.py      Config- und Options-Flow, Verbindungstest
  coordinator.py      Polling des Status-Endpunkts (10 s Timeout)
  sensor.py           Status-, Freigabe- und Antwort-Sensor
  binary_sensor.py    Verbunden-Sensor
  const.py            Domäne, Defaults, Pfad
  manifest.json       Manifest (config_flow, local_polling, version)
  strings.json        Texte
  translations/       de.json, en.json
```

Keine externen Abhängigkeiten: nur `aiohttp` und `voluptuous`, die Home Assistant
ohnehin mitbringt. `requirements` bleibt leer.

## Lokal prüfen

```bash
python3 -m py_compile custom_components/dsh_bridge/*.py
```

JSON-Dateien validieren:

```bash
for f in custom_components/dsh_bridge/manifest.json \
         custom_components/dsh_bridge/strings.json \
         custom_components/dsh_bridge/translations/*.json; do
  python3 -c "import json,sys;json.load(open(sys.argv[1]))" "$f" && echo "ok $f"
done
```

Gegen eine laufende Brücke testen:

```bash
curl -s -H "Authorization: Bearer $TOKEN" "http://<DSH-HOST>:3080/api/ha-voice/status" | python3 -m json.tool
```

## Release

HACS installiert ausschließlich Releases:

1. `version` in `custom_components/dsh_bridge/manifest.json` erhöhen.
2. Commit mit kurzer Beschreibung.
3. Tag `vX.Y.Z` setzen und pushen.
4. Auf GitHub ein **Release** zu genau diesem Tag anlegen.
5. In HACS aktualisieren.

Ohne Schritt 4 sieht HACS keine neue Version.

## Konventionen

- Entitäts-IDs und Übersetzungsschlüssel stabil halten; Umbenennungen brechen
  Automationen.
- Neue Felder des Status-Endpunkts nur additiv ergänzen und immer mit
  Standardwerten lesen (`data.get(...)`), damit ältere DSH-Versionen weiterlaufen.
- Texte auf Deutsch und Englisch pflegen (`strings.json`, `translations/`).
- Keine Zugangsdaten, IP-Adressen oder lokalen Pfade im Repository.
