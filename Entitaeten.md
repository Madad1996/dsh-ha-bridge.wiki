# Entitäten

Alle Entitäten hängen am Gerät **DeepSeek Harness**. Die IDs ergeben sich aus
Gerätename + Entitätsname; benennst du das Gerät um, ändern sich die IDs und
damit Automationen.

## sensor.deepseek_harness_status

Zustand: `bereit`, `arbeitet`, `wartet auf Freigabe` oder ein von DSH gemeldeter
Wert.

| Attribut | Inhalt |
|---|---|
| `letzte_antwort` | Text der letzten Antwort (gekürzt auf 220 Zeichen) |
| `sitzung` | Kurzkennung der aktiven DSH-Sitzung |
| `offene_freigaben` | Anzahl offener Berechtigungsanfragen |
| `aktualisiert` | Zeitstempel der letzten Statusänderung in DSH (UTC) |
| `zuhause` | Ergebnis der Präsenzprüfung aus Sicht von DSH |
| `sprachfreigabe` | ob DSH Freigaben per Sprache abfragt |
| `ansage_entity` | Satellit, den DSH für Ansagen und Rückfragen nutzt |

Icon je Zustand: `mdi:robot-happy-outline` (bereit), `mdi:robot` (arbeitet),
`mdi:hand-back-right-outline` (wartet auf Freigabe).

## sensor.deepseek_harness_offene_freigaben

Numerischer Sensor (`measurement`), Anzahl der Anfragen, die auf eine Antwort
warten. Ideal für eine Automation, die bei `> 0` benachrichtigt.

## sensor.deepseek_harness_letzte_antwort

Der Antworttext als eigener Sensor. Standardmäßig **deaktiviert**, weil er
inhaltlich sensibel sein kann. Aktivieren über
Einstellungen → Geräte & Dienste → Entitäten → Filter `DeepSeek` → Entität öffnen
→ *Aktiviert*.

Der Zustand ist auf 250 Zeichen begrenzt (HA-Limit), der vollständige Text steht
im Attribut `text`.

## binary_sensor.deepseek_harness_verbunden

`on`, solange die letzte Abfrage des Status-Endpunkts erfolgreich war;
`off` bzw. `nicht verfügbar` bei Fehlern. Geräteklasse `connectivity`.

## update.deepseek_harness_update

Kommt von HACS, nicht von dieser Integration. Zeigt die installierte und die
neueste veröffentlichte Version und stößt Updates an.

## Entitätsnamen auf Deutsch

Deutsch ist die Standardsprache der Übersetzungen. Bei englischer HA-Sprache
heißen die Entitäten *Status*, *Open approvals*, *Last answer* und *Connected*.
