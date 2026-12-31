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
  bestehen bleiben). Über **„Alle Daten löschen (App zurücksetzen)“** lassen
  sich die Standardzähler jederzeit wiederherstellen.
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
- 🛡️ **Automatische lokale Sicherung** – bei jeder Datenänderung wird
  automatisch ein zeitgestempelter Schnappschuss im Browser angelegt (bis zu
  5 Versionen, direkt per Klick wiederherstellbar). Zusätzlich kann ein
  automatischer JSON-Datei-Download aktiviert/deaktiviert werden.
- 💾 **Export** – Excel (`.xlsx`) und CSV (`.csv`) mit drei Bereichen/Blättern
  (Zählerstände, Verbrauch je Zeitraum, Tarife) sowie eine vollständige
  JSON-Sicherung inkl. aller Einstellungen zum Wiederherstellen oder
  Übertragen auf ein anderes Gerät.
- 🌗 **Modernes Design mit Hell-/Dunkelmodus** – klares Card-Layout mit
  dezentem Status-Badge für das letzte Auto-Backup; folgt automatisch den
  Systemeinstellungen und ist manuell umschaltbar.
- 🌍 **5 Sprachen** *(in der kompakten HTML-Vorlage aktuell `de` & `en`,
  erweiterbar um `es`, `zh`, `ru`)* – umschaltbar über das Sprach-Dropdown
  oben rechts.
- 📱 **Installierbar als PWA** – „Zum Startbildschirm hinzufügen“ auf
  Smartphone/Tablet möglich (Manifest & Icons sind eingebettet).

## Schnellstart

Diese App besteht aus **einer einzigen Datei**: [`LocalMeterLog.html`](./LocalMeterLog.html).

**Option A – lokal öffnen (einfachste Variante):**
```bash
git clone https://github.com/<dein-nutzername>/localmeterlog.git
cd localmeterlog
# Datei einfach im Browser öffnen, z. B.:
open LocalMeterLog.html      # macOS
xdg-open LocalMeterLog.html  # Linux
start LocalMeterLog.html     # Windows
```

**Option B – über GitHub Pages hosten:**
1. Repository-Einstellungen → *Pages* → Branch `main`, Ordner `/ (root)`.
2. Die App ist danach unter `https://<dein-nutzername>.github.io/<repo>/LocalMeterLog.html`
   erreichbar (funktioniert auch dort komplett clientseitig, ohne Backend).

**Option C – lokal per Mini-Server** (z. B. falls Browser-Sicherheitsrichtlinien
das direkte Öffnen als `file://` einschränken):
```bash
python3 -m http.server 8080
# dann im Browser: http://localhost:8080/LocalMeterLog.html
```

Es sind **keine Abhängigkeiten, kein `npm install` und kein Build-Schritt**
nötig. Es gibt bewusst **keine Cloud- oder Google-Drive-Anbindung**. Die einzige
externe Ressource ist die Excel-Bibliothek ([SheetJS](https://sheetjs.com)), die
bei Bedarf für den `.xlsx`-Export von einem CDN nachgeladen wird – der
CSV-Export und alle Backup-Funktionen laufen vollständig offline.

## Datenschutz & Datenspeicherung

- Alle Zählerstände, Zählernummern, Tarife, Einstellungen und die letzten
  5 automatischen Sicherungs-Schnappschüsse werden ausschließlich im
  **`localStorage` des Browsers** auf diesem Gerät gespeichert.
- Es gibt **keine Server-Kommunikation, keine Cloud-Synchronisation, kein
  Tracking und keine Analytics**.
- Daten sind an den jeweiligen Browser/dieses Gerät gebunden. Für eine
  Übertragung auf ein anderes Gerät oder als externes Backup: automatischen
  JSON-Download aktiv lassen oder manuell „Sicherung speichern (.json)“ nutzen.
- Beim Löschen der Browserdaten (oder im privaten/inkognito-Modus nach
  Sitzungsende) gehen auch die Browser-Schnappschüsse verloren – für dauerhafte
  Sicherheit empfiehlt sich der aktivierte JSON-Download.

## Bedienung

### Zähler verwalten

Im Bereich „Zähler verwalten“ lassen sich Zähler aktivieren/deaktivieren,
mit einer Zählernummer versehen, als Zweirichtungszähler markieren und
vollständig löschen. Über das gestrichelte Kästchen „+ Neuen Zähler anlegen“
lässt sich jeder beliebige weitere Zähler mit eigenem Namen und eigener
Einheit hinzufügen.

### Tarife & Kosten

Pro Zähler können hinterlegt werden:
- **Arbeitspreis** (€ je Einheit bzw. je Abrechnungseinheit)
- bei Zweirichtungszählern zusätzlich die **Einspeisevergütung**
- eine **Grundgebühr** (monatlich oder jährlich), die anteilig für den
  gewählten Auswertungszeitraum in die Kosten einfließt

### Gas-Umrechnung (m³ → kWh)

Gaszähler messen in m³, abgerechnet wird aber in kWh. Über die Checkbox
„Verbrauch in Abrechnungseinheit umrechnen“ lassen sich **Zustandszahl**
(z. B. `0,9538`) und **Brennwert** (z. B. `10,000` kWh/m³ – auf der
Gasrechnung des Versorgers zu finden) hinterlegen. Die App berechnet daraus
automatisch den Verbrauch in kWh und darauf die korrekten Kosten. Diese
Funktion steht für jeden Zähler zur Verfügung, nicht nur für Gas.

### Zeitraum filtern

Auswertung und Diagramm lassen sich auf „Gesamtzeitraum“, „Letzte 365 Tage“,
„Letztes Jahr“ oder einen frei wählbaren Datumsbereich einschränken.

### Export & automatische Sicherung

| Export / Sicherung | Inhalt | Zweck |
|---|---|---|
| **Excel (`.xlsx`)** | Zählerstände, Verbrauch je Zeitraum, Tarife (3 Arbeitsblätter) | Weiterverarbeitung, Steuer-/Nebenkostenabrechnung |
| **CSV (`.csv`)** | wie Excel, als Textdatei mit `;`-Trennzeichen | Import in andere Programme, funktioniert offline |
| **Sicherung (`.json`)** | *alle* Daten inkl. Zähler-Definitionen, Tarife, Grundgebühren, Umrechnungsfaktoren | Manuelles Backup & Übertragung auf ein anderes Gerät |
| **Auto-Sicherung (Browser)** | Die letzten 5 Änderungsstände direkt in `localStorage` | Schnelle Wiederherstellung per Klick („Wiederherstellen“) |
| **Auto-Download (`.json`)** | Automatischer Download als `LocalMeterLog-AutoBackup_JJJJ-MM-TT_HH-MM.json` (1,5 s nach Änderungen, im Bereich abschaltbar) | Dauerhafte lokale Datei-Sicherung ohne Handarbeit |

## Mehrsprachigkeit

Die Oberfläche ist über das Sprach-Dropdown oben rechts umschaltbar.
Zahlen- und Datumsformate bleiben dabei bewusst immer im deutschen Format
(Komma als Dezimaltrennzeichen), um bestehende Daten konsistent zu halten.

Weitere Sprachen lassen sich einfach ergänzen: Im `<script>`-Block befindet
sich ein zentrales `I18N`-Objekt mit einem Übersetzungsschlüssel pro Sprache –
ein neuer Sprachblock nach demselben Schema (gleiche Schlüssel wie `de`)
genügt, plus ein zusätzlicher `<option>`-Eintrag im Sprach-Dropdown im HTML.

## Technischer Aufbau

- **Reines Vanilla HTML/CSS/JavaScript**, keine Frameworks, keine
  Build-Tools, alles in einer Datei.
- Persistenz und rotierende Auto-Sicherungen (max. 5 Stände) über die
  Browser-`localStorage`-API.
- Diagramme werden als **SVG** direkt im Browser gerendert (keine
  Chart-Bibliothek nötig).
- Excel-Export nutzt [SheetJS (xlsx)](https://github.com/SheetJS/sheetjs),
  das bei Bedarf per `<script>`-Tag von einem CDN nachgeladen wird.
- Als **Progressive Web App** einrichtbar (Manifest & Icons sind inline im
  `<head>` eingebettet).

## Bekannte Einschränkungen

- Browser erlauben aus Sicherheitsgründen kein stilles Überschreiben einer
  festen Datei im Dateisystem – daher legt die automatische Datei-Sicherung
  bei Bedarf eine neue JSON-Datei mit Zeitstempel im Download-Ordner an
  (lässt sich im Bereich *Import / Export / Sicherung / Reset* abschalten).
- Daten sind pro Browser/Gerät getrennt gespeichert (kein automatischer
  Geräte-Abgleich); Synchronisation erfolgt über die JSON-Sicherung.
- Der `.xlsx`-Export benötigt beim ersten Mal eine Internetverbindung, um die
  Excel-Bibliothek zu laden (danach im selben Browser-Tab zwischengespeichert);
  der CSV-Export funktioniert immer offline.

## Mitwirken

Issues und Pull Requests sind willkommen! Da das Projekt bewusst
abhängigkeitsfrei bleibt, gilt für Beiträge:

1. Änderungen ausschließlich an `LocalMeterLog.html` (kein Build-Prozess
   einführen).
2. Neue Übersetzungen bitte für **alle** vorhandenen Textschlüssel im
   `I18N`-Objekt ergänzen, nicht nur teilweise.
3. Vor dem Pull Request: Datei im Browser öffnen und die betroffenen
   Funktionen manuell durchklicken (es gibt keine automatisierten Tests).

Mit einem Pull Request stimmst du zu, dass dein Beitrag unter derselben
[Private-Use-Only License](./LICENSE) dieses Projekts bereitgestellt wird.

## Lizenz

[Private-Use-Only License](./LICENSE) – die Nutzung ist **ausschließlich für
private, nicht-kommerzielle Zwecke** gestattet. Kommerzielle Nutzung, Nutzung
durch Unternehmen/Organisationen sowie Einbindung in kommerzielle Produkte
oder Dienste sind ohne gesonderte Vereinbarung mit dem Urheberrechtsinhaber
nicht erlaubt. Details siehe [LICENSE](./LICENSE).

> Hinweis: Das ist keine von der Open Source Initiative anerkannte
> Open-Source-Lizenz (da kommerzielle Nutzung ausgeschlossen ist) – GitHub
> zeigt das Repository ggf. entsprechend als „ohne Standardlizenz“ an.
