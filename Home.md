# DeepSeek Harness für Home Assistant

Diese Integration macht den Status von **DeepSeek Harness (DSH)** in Home Assistant
sichtbar: läuft gerade ein Turn, wartet DSH auf eine Freigabe, was war die letzte
Antwort, und ist die Brücke überhaupt erreichbar.

Sie ist eine reine **Status-Integration**. Sie steuert DSH nicht, stellt keinen
Conversation-Agenten bereit und ändert keine vorhandenen Pipelines, Agenten oder
Automationen.

## Voraussetzungen

- Home Assistant 2025.1 oder neuer
- DSH läuft im selben Netz und ist von der HA-Instanz erreichbar
- Auf DSH ist die Statusbrücke aktiv (liefert `GET /api/ha-voice/status`)
- Der Brücken-Token aus der DSH-Konfiguration

## Schnellstart

1. HACS → Integrationen → ⋮ → *Benutzerdefinierte Repositories* → dieses Repository,
   Kategorie **Integration**.
2. Installieren, Home Assistant neu starten.
3. Einstellungen → Geräte & Dienste → Integration hinzufügen → **DeepSeek Harness**
   → Host, Port (Standard `3080`) und Brücken-Token eintragen.

Danach stehen ein Gerät und vier Entitäten bereit. Details unter
[Installation](Installation) und [Entitäten](Entitaeten).

## Seiten

| Seite | Inhalt |
|---|---|
| [Installation](Installation) | HACS, manuelle Installation, Neustart, Einrichtung |
| [Konfiguration](Konfiguration) | Felder, Optionen, Token ändern |
| [Funktionsweise](Funktionsweise) | Datenfluss, Status-Endpunkt, Verfügbarkeit |
| [Entitäten](Entitaeten) | Alle Entitäten und Attribute |
| [Beispiele](Beispiele) | Dashboard, Automationen, Template-Sensoren |
| [Sprachfreigaben](Sprachfreigaben) | Wie DSH per Sprache um Erlaubnis fragt |
| [Fehlersuche](Fehlersuche) | 401, „nicht verfügbar", veraltete Werte |
| [Entwicklung](Entwicklung) | Aufbau, Tests, Release |
| [Changelog](Changelog) | Versionshistorie |
