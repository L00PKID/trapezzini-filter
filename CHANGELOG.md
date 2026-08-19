# Änderungsverlauf

Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/),
Versionierung nach [SemVer](https://semver.org/lang/de/).

## [1.3.0] — 2026-08-19

### Geändert
- `host_permissions` entfernt — die Erweiterung forderte Zugriff auf ganz
  reddit.com an, obwohl das Content-Script nur auf zwei Subreddits läuft. Die
  `matches`-Einträge genügen.

## [1.2.0] — 2026-08-19

### Hinzugefügt
- Neue Symbole in 16, 32, 48 und 128 px. Kleine Größen zeigen einen
  Kopfausschnitt, da die Ganzkörperfigur bei 16 px unlesbar wird.

### Behoben
- Symbolgrafik freigestellt — der schwarze Hintergrund erschien in der
  Symbolleiste als Kasten.

## [1.1.0] — 2026-08-19

### Hinzugefügt
- Normalisierung der Titel: doppelte Buchstaben werden zusammengezogen, dadurch
  greifen alle Schreibvarianten (Trappezini, Trapezini, Trappezzini).
- Unterstützung für das aktuelle Reddit-Layout (`shreddit-post`).
- Kleingeschriebene Subreddit-Adressen in `matches`, da Chrome im Gegensatz zu
  Reddit zwischen Groß- und Kleinschreibung unterscheidet.

### Geändert
- Geprüft wird nur noch der Titel statt des gesamten Beitragstexts. Vorher
  konnte ein Kommentar mit dem Begriff einen Beitrag auslösen.
- `run_at` auf `document_start`, damit Treffer nicht kurz aufblitzen.

### Behoben
- Zähler blieb auf null stehen. Der Zählstand ging per Nachricht ans Popup, das
  beim Scrollen aber geschlossen ist. Das Content-Script schreibt jetzt direkt
  in den Speicher.

## [1.0.0] — 2026-08-19

### Hinzugefügt
- Erste Fassung: blendet Beiträge mit „Trapezzini" im Titel aus.
- Popup mit Ein-/Ausschalter, Trefferzähler und acht Farbschemata.
- Animierter Rahmen-Glow, abschaltbar.
