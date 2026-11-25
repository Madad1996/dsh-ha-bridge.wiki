# Changelog

## 1.1.0 — 2026-11-25

- **Erneut authentifizieren**: Lehnt die Brücke den Token ab (HTTP 401), meldet
  Home Assistant das und fragt den neuen Token ab, ohne den Eintrag zu löschen.
- **Neu konfigurieren**: Host, Port und Token lassen sich nachträglich ändern,
  Entitäten bleiben erhalten.
- **Diagnosedaten** zum Download, Token geschwärzt.
- Klarere Fehlermeldungen im Protokoll.

## 1.0.1 — 2026-11-25

- Repository bereinigt: keine lokalen Pfade, IP-Adressen oder Schlüssel mehr in
  Dateien und Dokumentation.
- `host` ist jetzt ein Pflichtfeld ohne Vorgabe; die Adresse wird bei der
  Einrichtung eingetragen statt im Code hinterlegt.
- Erste vollständige Dokumentation im Wiki.

## 1.0.0 — 2026-11-25

- Erste Veröffentlichung.
- Config-Flow mit Host, Port und Brücken-Token; Options-Flow für das
  Abfrageintervall.
- Sensoren: Status, offene Freigaben, letzte Antwort (deaktiviert).
- Verbunden-Sensor über den Coordinator.
- Deutsche und englische Übersetzungen.
- Keine externen Abhängigkeiten, reines Local Polling.
