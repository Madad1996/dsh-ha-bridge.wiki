# How it works

```
DSH host (agents, approvals)
  │  GET /api/ha-voice/status      Bearer <bridgeToken>
  ▼
Home Assistant
  └── dsh_bridge (coordinator, polls every 30 s)
        ├── sensor.deepseek_harness_status
        ├── sensor.deepseek_harness_offene_freigaben
        ├── sensor.deepseek_harness_letzte_antwort
        └── binary_sensor.deepseek_harness_verbunden
```

Everything runs inside Home Assistant. DSH has no push target and does not log
in to HA: HA is the client, DSH only answers.

## The status endpoint

`GET http://<DSH-HOST>:3080/api/ha-voice/status` with
`Authorization: Bearer <bridgeToken>`:

```json
{
  "ok": true,
  "version": "1.1.0",
  "updated_at": "2026-01-01T12:00:00.000Z",
  "status": {
    "state": "bereit",
    "detail": "It is 22 degrees in the living room.",
    "session": "a1b2c3d4",
    "pending": 0,
    "updated_at": "2026-01-01T11:59:58.000Z"
  },
  "presence": { "home": true, "known": true, "mode": "primary", "sources": [] },
  "approvals": { "voice": true, "requireHome": true, "timeoutSeconds": 30 },
  "announce_entity": "assist_satellite.satellite",
  "ha_url": "http://homeassistant.local:8123"
}
```

Without a valid token DSH answers `401`. That is the only authentication, so the
endpoint belongs on a trusted network, never on the public internet.

## State mapping

| DSH state | Meaning |
|---|---|
| `bereit` | no turn running |
| `arbeitet` | an agent is working |
| `wartet auf Freigabe` | an approval request is open |
| any other value | passed through unchanged, neutral icon |
| no answer | entity becomes `unavailable` |

## Polling and availability

- The `DataUpdateCoordinator` polls on the configured interval.
- A single failure does not break the entities; a persistent one marks them
  `unavailable`.
- `binary_sensor.deepseek_harness_verbunden` mirrors the last poll result and is
  therefore usable in automations.
- HA polls once at startup, then on the interval.

## Limits

- Read-only: the integration never writes to DSH.
- No conversation agent and no pipeline changes.
- The status is a snapshot of the last interval; very short states can be missed.
- The `aktualisiert` attribute comes from DSH, not from HA.
