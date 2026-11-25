# Konfiguration

## Config-Eintrag

Ein Eintrag beschreibt genau eine Brücke: Host, Port und Token. Die Kombination
aus Host und Port ist eindeutig; ein zweiter Eintrag mit derselben Adresse wird
mit *bereits konfiguriert* abgelehnt.

Der Token wird in der HA-Konfiguration (`.storage/core.config_entries`) abgelegt
und erscheint nicht in der Oberfläche.

## Optionen

Über **Konfigurieren** am Integrationseintrag:

| Option | Standard | Bereich | Wirkung |
|---|---|---|---|
| `scan_interval` | 30 s | 10–600 s | Abstand zwischen zwei Status-Abfragen |

Kurze Intervalle liefern schnelleres Feedback, kosten aber alle 10 Sekunden eine
HTTP-Anfrage und einen HA-Zustandswechsel. 30 Sekunden sind ein guter Kompromiss;
unter 10 Sekunden verweigert HA die Einstellung.

## Host, Port oder Token ändern

Über **Konfigurieren** (Neu konfigurieren) am Integrationseintrag: Host, Port und
Token lassen sich direkt ändern, die Entitäten und ihre IDs bleiben erhalten.

Wurde nur der Token in DSH geändert, meldet Home Assistant die Integration als
*Authentifizierung erforderlich* und bietet **Erneut authentifizieren** an – dort
reicht der neue Token.

Ein Löschen und Neuanlegen ist damit nicht mehr nötig und sollte die Ausnahme
bleiben.

## Diagnosedaten

Am Integrationseintrag lässt sich ein Diagnose-Download erzeugen. Er enthält den
letzten Status, die Optionen und die Adresse – der Token wird **geschwärzt**
(`**REDACTED**`). Gut geeignet, um Fehler zu melden, ohne Zugangsdaten
weiterzugeben.

## Verhalten bei Fehlern

Die Integration schreibt ihre Fehler ins normale HA-Protokoll
(Einstellungen → System → Protokolle, Filter `dsh_bridge`):

| Meldung | Bedeutung |
|---|---|
| `Der Brücken-Token wurde abgelehnt (HTTP 401)` | Token falsch oder in DSH geändert |
| `Unerwartete Antwort von DSH: HTTP 404` | Statusbrücke auf DSH nicht aktiv oder falscher Pfad |
| `DSH nicht erreichbar: …` | Netzwerk, Host, Port oder Firewall |
| `Zeitüberschreitung beim Abruf des DSH-Status` | DSH antwortet nicht innerhalb von 10 Sekunden |

Nach drei fehlgeschlagenen Abfragen werden die Entitäten `nicht verfügbar`, bis
die Brücke wieder antwortet.
