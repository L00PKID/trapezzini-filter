# Datenschutzerklärung

**Trapezzini Filter** — Stand: 19. August 2026

## Kurzfassung

Diese Erweiterung erhebt keine Daten, überträgt keine Daten und stellt keinerlei
Netzwerkverbindungen her. Alles bleibt auf dem Gerät.

## Welche Daten gespeichert werden

Ausschließlich die folgenden Einstellungen, ausschließlich lokal über die
`chrome.storage.local`-Schnittstelle des Browsers:

| Schlüssel | Inhalt |
|---|---|
| `filterEnabled` | Ob der Filter aktiv ist (ja/nein) |
| `colorScheme` | Gewähltes Farbschema der Oberfläche |
| `glowEnabled` | Ob die Rahmenanimation läuft (ja/nein) |
| `filteredCount` | Anzahl der bisher ausgeblendeten Beiträge (eine Zahl) |

Diese Werte verlassen das Gerät nicht. Sie werden weder an den Autor noch an
Dritte übermittelt.

## Welche Daten nicht erhoben werden

Die Erweiterung erhebt keine personenbezogenen Daten, keine Reddit-Kennung, keine
Anmeldedaten, keinen Browserverlauf, keine IP-Adresse, keine Nutzungsstatistik
und keine Analysedaten. Es findet keine Werbung und kein Verkauf von Daten statt.

## Zugriff auf Seiteninhalte

Das Content-Script wird ausschließlich auf folgenden Adressen ausgeführt:

- `https://www.reddit.com/r/wallstreetbetsGER/*`
- `https://www.reddit.com/r/mauerstrassenwetten/*`
- die entsprechenden Adressen auf `old.reddit.com`

Dort liest es allein die Titel der angezeigten Beiträge, um zu entscheiden, ob
ein Beitrag ausgeblendet wird. Die Titel werden im Arbeitsspeicher geprüft und
nicht gespeichert, protokolliert oder weitergegeben. Auf allen anderen Seiten ist
die Erweiterung inaktiv.

## Berechtigungen

- **`storage`** — speichert die oben genannten Einstellungen lokal.
- **Zugriff auf die genannten Subreddit-Adressen** — nötig, um Beitragstitel zu
  lesen und Treffer auszublenden.

Weitere Berechtigungen werden nicht angefordert.

## Externe Dienste

Keine. Die Erweiterung bindet keine Bibliotheken, Schriften, Zählpixel oder
sonstigen Inhalte von fremden Servern ein.

## Löschen der Daten

Beim Deinstallieren der Erweiterung entfernt der Browser die gespeicherten
Einstellungen automatisch. Der Zählerstand lässt sich jederzeit über die
Schaltfläche „Zähler zurücksetzen" im Popup auf null setzen.

## Änderungen

Änderungen an dieser Erklärung werden in dieser Datei im Repository
veröffentlicht. Das Datum oben gibt den jeweils aktuellen Stand an.

## Kontakt

Fragen bitte als Issue im GitHub-Repository stellen.
