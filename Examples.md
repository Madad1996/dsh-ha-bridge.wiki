# Examples

## Dashboard card

```yaml
type: entities
title: DeepSeek Harness
entities:
  - entity: sensor.deepseek_harness_status
    secondary_info: last-changed
  - entity: sensor.deepseek_harness_offene_freigaben
  - entity: binary_sensor.deepseek_harness_verbunden
```

Compact tile:

```yaml
type: tile
entity: sensor.deepseek_harness_status
name: DSH
color: teal
```

## Notify when DSH waits for an approval

```yaml
alias: DSH waiting for approval
trigger:
  - platform: state
    entity_id: sensor.deepseek_harness_status
    to: "wartet auf Freigabe"
action:
  - service: notify.mobile_app_phone
    data:
      title: DeepSeek Harness
      message: >-
        DSH needs a decision: {{ state_attr('sensor.deepseek_harness_status', 'letzte_antwort') }}
mode: single
```

## Binary sensor "DSH busy"

```yaml
template:
  - binary_sensor:
      - name: DSH busy
        unique_id: dsh_busy
        state: >
          {{ states('sensor.deepseek_harness_status') in ['arbeitet', 'wartet auf Freigabe'] }}
```

## Dim the light while DSH works

```yaml
alias: DSH working - dim light
trigger:
  - platform: state
    entity_id: sensor.deepseek_harness_status
    to: "arbeitet"
    for: "00:02:00"
action:
  - service: light.turn_on
    target:
      entity_id: light.office
    data:
      brightness_pct: 40
mode: single
```

## Report an outage

```yaml
alias: DSH bridge offline
trigger:
  - platform: state
    entity_id: binary_sensor.deepseek_harness_verbunden
    to: "off"
    for: "00:05:00"
action:
  - service: persistent_notification.create
    data:
      title: DSH bridge not answering
      message: Check that DSH runs and the status endpoint is reachable.
```

## History

The sensors are ordinary HA entities, so history, statistics, and long-term data
work without extra setup. For "how long was DSH busy today", use the history of
`sensor.deepseek_harness_status` or a `history_stats` sensor on `arbeitet`.
