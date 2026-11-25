# Funktionsweise

## Überblick

```
DSH (Host mit Agenten und Freigaben)
  │  GET /api/ha-voice/status      Bearer <bridgeToken>
  ▼
Home Assistant
  └── dsh_bridge (Coordinator, pollt alle 30 s)
        ├── sensor.deepseek_harness_status
        ├── sensor.deepseek_harness_offene_freigaben
        ├── sensor.deepseek_harness_letzte_antwort
        └── binary_sensor.deepseek_harness_verbunden
```

Die Integration läuft komplett in Home Assistant. Auf DSH-Seite gibt es kein
Push-Ziel und keine Anmeldung bei HA: HA ist der Client, DSH antwortet nur.

## Der Status-Endpunkt

`GET http://<DSH-HOST>:3080/api/ha-voice/status` mit
`Authorization: Bearer <bridgeToken>`:

```json
{
  "ok": true,
  "version": "1.1.0",
  "updated_at": "2026-01-01T12:00:00.000Z",
  "status": {
    "state": "bereit",
    "detail": "Im Wohnzimmer sind es 22 Grad.",
    "session": "a1b2c3d4",
    "pending": 0,
    "updated_at": "2026-01-01T11:59:58.000Z"
  },
  "presence": {
    "home": true,
    "known": true,
    "mode": "primary",
    "sources": [
      { "entity_id": "device_tracker.phone", "state": "home", "home": true }
    ]
  },
  "approvals": { "voice": true, "requireHome": true, "timeoutSeconds": 30 },
  "announce_entity": "assist_satellite.satellit",
  "ha_url": "http://homeassistant.local:8123"
}
```

Ohne gültigen Token antwortet DSH mit `401`. Das ist die einzige
Authentifizierung; der Endpunkt gehört deshalb in ein vertrauenswürdiges Netz und
nicht ins Internet.

## Zustandszuordnung

| DSH-Zustand | Bedeutung |
|---|---|
| `bereit` | kein Turn aktiv |
| `arbeitet` | ein Agent bearbeitet gerade etwas |
| `wartet auf Freigabe` | eine Berechtigungsanfrage ist offen |
| anderer Wert | wird unverändert übernommen; das Icon bleibt neutral |
| keine Antwort | Entität `nicht verfügbar` |

## Abfrage und Verfügbarkeit

- Der Coordinator (`DataUpdateCoordinator`) fragt im eingestellten Intervall.
- Ein einzelner Fehlschlag macht die Entitäten noch nicht unbrauchbar; bleibt er
  bestehen, meldet HA sie als `nicht verfügbar` (`available = false`).
- `binary_sensor.deepseek_harness_verbunden` spiegelt den letzten Abfrageerfolg
  und ist damit auch für Automationen nutzbar.
- Beim Start von HA wird sofort einmal abgefragt; danach im Intervall.

## Grenzen

- Die Integration schreibt nichts nach DSH, sie liest nur.
- Sie legt keinen Conversation-Agenten an und ändert keine Pipelines.
- Der Status ist eine Momentaufnahme der letzten 30 Sekunden; sehr kurze
  Zwischenzustände können ungesehen bleiben.
- Das Zeitstempel-Attribut `aktualisiert` kommt von DSH, nicht von HA. Weichen
  beide deutlich ab, hinkt die Abfrage oder DSH aktualisiert seinen Status nicht.
