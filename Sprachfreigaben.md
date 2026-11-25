# Sprachfreigaben

Die Sprachfreigabe gehört nicht zur Integration, sondern zur DSH-Seite: DSH fragt
über den Assist-Satelliten um Erlaubnis, wenn ein Werkzeug eine Freigabe braucht.
Die Integration zeigt nur, *dass* gerade etwas offen ist
(`offene_freigaben`, Zustand `wartet auf Freigabe`).

## Ablauf

1. Ein Werkzeug von DSH braucht eine Freigabe (zum Beispiel ein Schreibzugriff
   außerhalb des Arbeitsordners).
2. DSH prüft die Anwesenheit: Handy-Tracker zuerst, dann Person, dann
   Präsenzsensor.
3. Ist jemand zuhause, fragt der Satellit:
   „DeepSeek Harness fragt: … Soll ich das erlauben? Sag Ja oder Nein."
4. „Ja" erteilt eine **einmalige** Erlaubnis, „Nein" lehnt ab.
5. Unklare Antwort: eine Nachfrage („Bitte sag nur Ja oder Nein").
6. Keine Antwort, niemand zuhause oder Sprachfreigabe aus: der nächste Kanal
   übernimmt, üblicherweise Telegram, sonst die Browser-Freigabe.

Der Sprachweg läuft bewusst **vor** Telegram, damit dieselbe Frage nicht doppelt
kommt. Während ein Sprechdialog läuft, gehen weitere Freigaben direkt an Telegram.

## Einstellungen auf DSH-Seite

In der DSH-Konfigurationsdatei der Brücke:

| Feld | Standard | Bedeutung |
|---|---|---|
| `voiceApproval` | `true` | Freigaben per Sprache abfragen |
| `requireHome` | `true` | nur fragen, wenn jemand zuhause ist |
| `approvalTimeoutSeconds` | `30` | Wartezeit auf die gesprochene Antwort |
| `announceEntity` | Satellit | welcher Satellit fragt und ansagt |

## Was die Integration damit zu tun hat

- Sie zeigt `wartet auf Freigabe` und die Anzahl offener Anfragen.
- Sie zeigt **nicht**, worum es inhaltlich geht; das steht nur im Sprachdialog und
  im Freigabe-Audit von DSH.
- Über Attribut `sprachfreigabe` ist sichtbar, ob DSH diesen Weg nutzt.

## Grenzen

- Der Satellit kann nur eine Frage gleichzeitig stellen.
- Die Spracherkennung muss „Ja" oder „Nein" verstehen; alles andere fällt zurück.
- Ohne Präsenz wird nicht gesprochen (`requireHome`).
- Wer die Sprachfreigabe nicht will, setzt `voiceApproval: false`; dann bleibt
  Telegram und der Browser.
