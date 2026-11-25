# Beispiele

## Dashboard-Karte

```yaml
type: entities
title: DeepSeek Harness
entities:
  - entity: sensor.deepseek_harness_status
    secondary_info: last-changed
  - entity: sensor.deepseek_harness_offene_freigaben
  - entity: binary_sensor.deepseek_harness_verbunden
```

Kompakte Kachel mit Statusfarbe:

```yaml
type: tile
entity: sensor.deepseek_harness_status
name: DSH
color: teal
```

## Benachrichtigung, wenn DSH auf eine Freigabe wartet

```yaml
alias: DSH wartet auf Freigabe
trigger:
  - platform: state
    entity_id: sensor.deepseek_harness_status
    to: "wartet auf Freigabe"
action:
  - service: notify.mobile_app_handy
    data:
      title: DeepSeek Harness
      message: >-
        DSH braucht eine Entscheidung: {{ state_attr('sensor.deepseek_harness_status', 'letzte_antwort') }}
mode: single
```

## Binärsensor „DSH beschäftigt"

```yaml
template:
  - binary_sensor:
      - name: DSH beschäftigt
        unique_id: dsh_beschaeftigt
        state: >
          {{ states('sensor.deepseek_harness_status') in ['arbeitet', 'wartet auf Freigabe'] }}
```

## Automation: Licht dimmen, solange DSH arbeitet

```yaml
alias: DSH arbeitet – Licht dimmen
trigger:
  - platform: state
    entity_id: sensor.deepseek_harness_status
    to: "arbeitet"
    for: "00:02:00"
action:
  - service: light.turn_on
    target:
      entity_id: light.arbeitszimmer
    data:
      brightness_pct: 40
mode: single
```

## Ausfall melden

```yaml
alias: DSH-Brücke offline
trigger:
  - platform: state
    entity_id: binary_sensor.deepseek_harness_verbunden
    to: "off"
    for: "00:05:00"
action:
  - service: persistent_notification.create
    data:
      title: DSH-Brücke antwortet nicht
      message: Prüfe, ob DSH läuft und der Status-Endpunkt erreichbar ist.
```

## Verlauf

Die Sensoren sind normale HA-Entitäten: Statistik, Verlauf und Langzeitdaten
funktionieren ohne Zusatzarbeit. Für „wie lange war DSH heute beschäftigt" eignet
sich der Verlauf von `sensor.deepseek_harness_status` oder ein
`history_stats`-Sensor auf `arbeitet`.
