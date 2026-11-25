# Entities

All entities belong to the device **DeepSeek Harness**. Entity IDs derive from
the device name plus the entity name; renaming the device changes the IDs and
therefore automations.

## sensor.deepseek_harness_status

State: `bereit`, `arbeitet`, `wartet auf Freigabe`, or any value DSH reports.

| Attribute | Content |
|---|---|
| `last_answer` | last answer, truncated to 220 characters |
| `session` | short id of the active DSH session (last 8 characters) |
| `open_approvals` | number of open approval requests |
| `updated_at` | timestamp of the last status change in DSH (UTC) |
| `home` | presence result as seen by DSH |
| `voice_approval` | whether DSH asks for approvals by voice |
| `announce_entity` | satellite DSH uses for announcements and questions |

Icons: `mdi:robot-happy-outline` (ready), `mdi:robot` (working),
`mdi:hand-back-right-outline` (waiting for approval).

## sensor.deepseek_harness_offene_freigaben

Numeric sensor (`measurement`) with the count of open approval requests. Good for
an automation that fires when it is above zero.

## sensor.deepseek_harness_letzte_antwort

The answer text as its own sensor. Disabled by default because it can contain
sensitive content. Enable it under Settings → Devices & Services → Entities.

The state is limited to 250 characters (HA limit); the full text is in the `text`
attribute.

## binary_sensor.deepseek_harness_verbunden

`on` while the last poll succeeded, otherwise `off` / `unavailable`. Device class
`connectivity`.

## update.deepseek_harness_update

Provided by HACS, not by this integration. Shows installed and latest version and
triggers updates.

## Translations

German is the primary language of the translations; with an English Home
Assistant the entities are named *Status*, *Open approvals*, *Last answer*, and
*Connected*.

## Additional entities

| Entity | Type | Meaning |
|---|---|---|
| `sensor.deepseek_harness_last_activity` | timestamp | when DSH last changed its status |
| `sensor.deepseek_harness_response_time` | ms | round-trip time of the last poll |
| `binary_sensor.deepseek_harness_waiting_for_approval` | binary | true while an approval is pending |
| `binary_sensor.deepseek_harness_status_stale` | binary (problem) | bridge answers, but DSH has not updated its status for 10 minutes |
