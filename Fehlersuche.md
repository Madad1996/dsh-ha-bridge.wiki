# Fehlersuche

## Entitäten sind „nicht verfügbar"

1. Läuft die DSH-Statusbrücke? Auf DSH-Rechner prüfen:

   ```bash
   curl -s -H "Authorization: Bearer $TOKEN" "http://<DSH-HOST>:3080/api/ha-voice/status"
   ```

2. Stimmen Host und Port im Integrationseintrag?
3. Erlaubt die Firewall der HA-Instanz ausgehende Verbindungen zum DSH-Port?
4. Steht im HA-Protokoll (Filter `dsh_bridge`) eine konkrete Ursache?

## „Der Brücken-Token wurde abgelehnt (HTTP 401)"

- Der Token im Integrationseintrag weicht von `bridgeToken` in der
  DSH-Konfiguration ab.
- Token geändert? Eintrag löschen und neu anlegen, siehe
  [Konfiguration](Konfiguration).

## Einrichtung bricht mit „Keine Verbindung zum DSH-Statusendpunkt" ab

- Host/Port falsch, Tippfehler, oder DSH läuft nicht.
- Die Prüfung nutzt denselben Pfad wie später der Betrieb; wenn sie scheitert,
  kann auch der Coordinator nichts abrufen.
- Kurz gegentesten: `curl -v http://<DSH-HOST>:3080/api/ha-voice/status`.

## Werte sind veraltet

- Attribut `aktualisiert` mit der aktuellen Uhrzeit vergleichen.
- Abfrageintervall prüfen (Standard 30 s, Options-Flow).
- Bei `binary_sensor … verbunden = on`, aber altem `aktualisiert`: DSH aktualisiert
  seinen Status nicht selbst – dann liegt es auf der DSH-Seite.

## HACS bietet kein Update an

- Es muss ein GitHub-**Release** zum Tag geben, nicht nur einen Tag.
- Nach einem neuen Release in HACS „Neu laden" bzw. die Repository-Liste
  aktualisieren.

## Nach dem Update fehlen Entitäten

- HA neu starten; Python-Module werden nur beim Start geladen.
- Im Protokoll nach `dsh_bridge` suchen: Importfehler nennen die Datei.

## Doppelte Status-Sensoren

Wenn zusätzlich ein REST-Sensor `sensor.dsh_status` existiert, stammt er aus einer
älteren Konfiguration. Er ist nicht Teil dieser Integration und kann gelöscht
werden (Entwicklerwerkzeuge → Zustände → `DELETE /api/states/sensor.dsh_status`).

## Logs ansehen

Einstellungen → System → Protokolle, Filter `dsh_bridge`. Alternativ in
`config/home-assistant.log` nach `dsh_bridge` suchen.
