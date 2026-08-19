<img width="1400" height="560" alt="promo-large-1400x560" src="https://github.com/user-attachments/assets/2737e186-c0b8-4738-a145-281419ad5e2e" />

# Trapezzini Filter

Browser-Erweiterung für Chrome und Firefox, die auf r/wallstreetbetsGER und
r/mauerstrassenwetten alle Beiträge ausblendet, deren Titel „Trapezzini" enthält.

Kein Tracking, keine Server, keine externen Abhängigkeiten — die Erweiterung
arbeitet vollständig lokal im Browser.

---

## Funktionsweise

Ein Content-Script prüft die Titel aller Beiträge auf den beiden Subreddits und
setzt Treffer auf `display: none`. Ein `MutationObserver` erfasst auch Beiträge,
die beim Endlos-Scrollen nachgeladen werden.

### Schreibvarianten

Vor dem Vergleich werden Titel normalisiert: Kleinschreibung, Sonderzeichen
entfernt, doppelte Buchstaben zusammengezogen.

```
"RIP in Peperoni Trappezini"  ->  "ripinpeperonitrapezini"  ->  Treffer
"Trapezzini hat wieder recht" ->  "trapezinihatwiederecht"  ->  Treffer
"Trapez Aktien Analyse"       ->  "trapezaktienanalyse"     ->  kein Treffer
```

Dadurch greifen Trapezzini, Trappezini, Trapezini und Trappezzini gleichermaßen,
ohne dass „Trapez" allein fälschlich blockiert wird.

---

## Installation

### Aus dem Quellcode (Entwicklermodus)

**Chrome / Edge**

1. `chrome://extensions` öffnen
2. Entwicklermodus oben rechts aktivieren
3. „Entpackte Erweiterung laden" und den Ordner auswählen

**Firefox**

1. `about:debugging#/runtime/this-firefox` öffnen
2. „Temporäres Add-on laden" und die `manifest.json` auswählen

Temporär geladene Add-ons verschwinden in Firefox beim Neustart. Für dauerhafte
Installation muss das Paket bei addons.mozilla.org signiert werden.

---

## Bedienung

Über das Symbol in der Symbolleiste öffnet sich ein Popup mit:

| Element | Funktion |
|---|---|
| Schalter | Filter an/aus — beim Ausschalten erscheinen alle Beiträge sofort wieder |
| Zähler | Anzahl der bisher ausgeblendeten Beiträge, kumulativ |
| Farbschema | Acht Farbvarianten für die Oberfläche |
| Rahmen-Glow | Animation des Fensterrahmens abschaltbar |

Alle Einstellungen werden lokal gespeichert und überstehen einen Neustart.

---

## Projektstruktur

```
manifest.json     Manifest V3, Berechtigungen, Zielseiten
content.js        Erkennung und Ausblenden der Beiträge
popup.html        Aufbau des Popups
popup.css         Gestaltung, Farbschemata, Animationen
popup.js          Schalter, Farbwahl, Zähler
icon-*.png        Symbole in 16, 32, 48 und 128 px
```

---

## Berechtigungen

| Berechtigung | Wozu |
|---|---|
| `storage` | Speichert Filterstatus, Farbschema und Zählerstand lokal |
| Zugriff auf die beiden Subreddit-Adressen | Nötig, um Beitragstitel zu lesen und Treffer auszublenden |

Es werden keine weiteren Berechtigungen angefordert. Die Erweiterung stellt keine
Netzwerkverbindungen her.

---

## Anpassen

### Anderen Begriff filtern

In `content.js`:

```js
const NEEDLE = normalize('Trapezzini');
```

Den Begriff austauschen — die Normalisierung greift automatisch auch für
Schreibvarianten des neuen Begriffs.

### Weitere Subreddits

In `manifest.json` unter `content_scripts.matches` ergänzen. Reddit behandelt
Adressen unabhängig von Groß- und Kleinschreibung, Chrome dagegen nicht — daher
beide Schreibweisen eintragen:

```json
"https://www.reddit.com/r/DeinSubreddit/*",
"https://www.reddit.com/r/deinsubreddit/*"
```

---

## Fehlersuche

Konsole mit F12 auf dem Subreddit öffnen. Jeder Treffer wird protokolliert:

```
[Trapezzini Filter] Status: AN
[Trapezzini Filter] ausgeblendet: "RIP in Peperoni Trappezini"
```

Bleibt die Ausgabe leer, läuft das Script nicht — meist stimmt dann die Adresse
nicht mit den Einträgen in `matches` überein.

---

## Hinweise

Dieses Projekt steht in keiner Verbindung zu Reddit und wird von Reddit nicht
unterstützt.

Die Symbolgrafik basiert auf dem Community-Symbol von r/wallstreetbetsGER. Die
Rechte daran liegen bei den jeweiligen Urhebern, nicht beim Autor dieses
Projekts. Die MIT-Lizenz erstreckt sich ausschließlich auf den Quellcode.

---

## Lizenz

MIT — siehe [LICENSE](LICENSE).
