# Installation

## Über HACS

1. HACS öffnen → **Integrationen**.
2. Oben rechts ⋮ → **Benutzerdefinierte Repositories**.
3. URL `https://github.com/Madad1996/dsh-ha-bridge` eintragen, Kategorie
   **Integration**, **Hinzufügen**.
4. Das Repository erscheint in der Liste → öffnen → **Herunterladen**.
5. Home Assistant neu starten.

HACS zeigt Updates künftig über die Entität `update.deepseek_harness_update` an
und installiert sie auf Wunsch.

> HACS braucht ein GitHub-Release zum Tag. Ohne Release findet HACS keine Version.

## Manuell

```bash
scp -r custom_components/dsh_bridge <HA-HOST>:/config/custom_components/
```

Danach Home Assistant neu starten. Der Ordner muss exakt
`/config/custom_components/dsh_bridge` heißen.

## Einrichten

Einstellungen → Geräte & Dienste → **Integration hinzufügen** → *DeepSeek Harness*.

| Feld | Bedeutung | Beispiel |
|---|---|---|
| Host oder IP | Rechner, auf dem DSH läuft | `dsh.local` oder `192.0.2.10` |
| Port | Port der DSH-Weboberfläche | `3080` |
| Brücken-Token | Wert `bridgeToken` aus der DSH-Konfiguration | langer Hex-String |

Beim Absenden prüft die Integration den Status-Endpunkt. Schlägt das fehl, wird
die Einrichtung mit einer verständlichen Meldung abgebrochen und nichts
gespeichert.

## Nach der Installation

- Ein Gerät **DeepSeek Harness** mit Modell, Software-Version der Brücke und Link.
- Vier Entitäten, siehe [Entitäten](Entitaeten).
- Abfrageintervall standardmäßig 30 Sekunden, änderbar über *Konfigurieren*,
  siehe [Konfiguration](Konfiguration).

## Deinstallation

1. Einstellungen → Geräte & Dienste → **DeepSeek Harness** → Löschen.
2. HACS → Integrationen → *DeepSeek Harness* → **Entfernen**.
3. Home Assistant neu starten.

Die Integration legt außer ihrem Config-Eintrag nichts in Home Assistant an.
