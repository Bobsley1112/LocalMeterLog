# LocalMeterLog 📈

Eine kleine, quelloffene Web-App zum Erfassen und Auswerten von Zählerständen –
**Strom, Gas, Wasser und beliebige weitere Zähler** (z. B. Wärmepumpe, Heizöl,
Pellets). Läuft komplett offline im Browser, speichert alle Daten **ausschließlich
lokal auf dem Gerät** und funktioniert als einzelne HTML-Datei ohne Installation,
Build-Prozess, Server oder Cloud-Anbindung.

## Screenshots

| Übersicht & Diagramm | Zähler verwalten | Tarife |
|---|---|---|
| ![Übersicht](docs/screenshot-overview.png) | ![Zähler verwalten](docs/screenshot-meters.png) | ![Tarife](docs/screenshot-tariffs.png) |

*(Platzhalter – bis eigene Screenshots unter `docs/` abgelegt werden, zeigt
GitHub hier defekte Bild-Links an. Einfach die drei PNG-Dateien mit genau
diesen Namen im Ordner `docs/` ergänzen.)*

## Inhaltsverzeichnis

- [Screenshots](#screenshots)
- [Funktionen](#funktionen)
- [Schnellstart](#schnellstart)
- [Datenschutz & Datenspeicherung](#datenschutz--datenspeicherung)
- [Bedienung](#bedienung)
  - [Zähler verwalten](#zähler-verwalten)
  - [Tarife & Kosten](#tarife--kosten)
  - [Gas-Umrechnung (m³ → kWh)](#gas-umrechnung-m--kwh)
  - [Zeitraum filtern](#zeitraum-filtern)
  - [Export & automatische Sicherung](#export--automatische-sicherung)
- [Mehrsprachigkeit](#mehrsprachigkeit)
- [Technischer Aufbau](#technischer-aufbau)
- [Bekannte Einschränkungen](#bekannte-einschränkungen)
- [Mitwirken](#mitwirken)
- [Lizenz](#lizenz)

## Funktionen

- 📋 **Beliebig viele Zähler** – Strom, Gas und Wasser sind vordefiniert,
  weitere Zähler (z. B. Wärmepumpe, Heizöl, Pellets) lassen sich frei mit
  Name und Einheit anlegen. Jeder Zähler ist löschbar (mindestens einer muss
  bestehen bleiben).
- 🔢 **Zählernummern** – pro Zähler hinterlegbar und im Export enthalten.
- ↔️ **Zweirichtungszähler** – für Strom mit Einspeisung (z. B. PV-Anlage):
  getrennte Erfassung von Bezug und Einspeisung inkl. eigener Statistik,
  Diagramm-Linien und Tarife.
- 💶 **Tarife & Grundgebühr** – Arbeitspreis pro Zähler sowie eine monatliche
  oder jährliche Grundgebühr, die anteilig auf den gewählten Zeitraum
  umgerechnet **und** als Info-Wert angezeigt wird.
- 🔥 **Gas-Umrechnung (Zustandszahl & Brennwert)** – da Gas in m³ abgelesen,
  aber in kWh abgerechnet wird, kann pro Zähler eine Umrechnung
  `m³ × Zustandszahl × Brennwert = kWh` aktiviert werden; die Kosten werden
  dann korrekt auf Basis der Abrechnungseinheit berechnet.
- 📊 **Statistik & Diagramm** – Durchschnittsverbrauch, letzter Zeitraum,
  Gesamtverbrauch, Kosten sowie ein modernes SVG-Verlaufsdiagramm je Zähler.
- 🗓️ **Zeitraum-Filter** – Gesamtzeitraum, letzte 365 Tage, letztes
  Kalenderjahr oder freie Datumsauswahl.
- 🛡️ **Automatische lokale Sicherung** – bei jeder Änderung wird automatisch
  ein zeitgestempelter Schnappschuss im Browser angelegt (die letzten 5 Versionen
  bleiben zur direkten Wiederherstellung erhalten). Optional lädt der Browser
  zusätzlich automatisch eine JSON-Backup-Datei herunter.
- 💾 **Export** – Excel (`.xlsx`) und CSV (`.csv`) mit drei Bereichen/Blättern
  (Zählerstände, Verbrauch je Zeitraum, Tarife) sowie eine vollständige
  JSON-Sicherung inkl. aller Einstellungen.
- 🌗 **Modernes Design mit Hell-/Dunkelmodus** – klares Card-Layout mit
  dezentem Status-Badge für das letzte Auto-Backup; folgt automatisch den
  Systemeinstellungen und ist manuell umschaltbar.
- 🌍 **Mehrsprachig** – umschaltbar über das Sprach-Dropdown im Header.
- 📱 **Installierbar als PWA** – „Zum Startbildschirm hinzufügen“ auf
  Smartphone/Tablet möglich (Manifest & Icons sind eingebettet).

## Schnellstart

Diese App besteht aus **einer einzigen Datei**: [`LocalMeterLog.html`](./LocalMeterLog.html).

**Option A – lokal öffnen (einfachste Variante):**
```bash
git clone [https://github.com/](https://github.com/)<dein-nutzername>/localmeterlog.git
cd localmeterlog
# Datei einfach im Browser öffnen, z. B.:
open LocalMeterLog.html      # macOS
xdg-open LocalMeterLog.html  # Linux
start LocalMeterLog.html     # Windows
