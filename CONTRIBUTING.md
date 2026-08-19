# Mitwirken

Fehlerberichte und Vorschläge gern als Issue.

## Fehler melden

Hilfreich sind:
- Browser und Version
- Adresse der Seite, auf der es auftrat
- Ausgabe der Konsole (F12), Zeilen mit `[Trapezzini Filter]`
- Bei nicht erkannten Beiträgen: der genaue Titel

## Lokal testen

Es gibt keinen Build-Schritt — der Ordner wird direkt geladen.

**Chrome:** `chrome://extensions` → Entwicklermodus → „Entpackte Erweiterung laden"
**Firefox:** `about:debugging#/runtime/this-firefox` → „Temporäres Add-on laden"

Nach Änderungen an `popup.css` oder `popup.html` die Erweiterung neu laden,
sonst zeigt der Browser die zwischengespeicherte Fassung.

## Bekannte Stolperstellen

Reddit ändert das Layout regelmäßig. Bricht die Erkennung, liegt es meist an den
Selektoren in `collectPosts()` und `getPostTitle()` in `content.js`. Das aktuelle
Layout nutzt `<shreddit-post post-title="...">`.

## Grafiken

Bitte keine Pull Requests mit neuen Fassungen der bestehenden Symbolgrafik — die
Rechte daran liegen nicht bei diesem Projekt (siehe LICENSE).
