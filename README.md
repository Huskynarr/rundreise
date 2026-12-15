# Rundreise durch Baden-Württemberg – Mathematik interaktiv

Klicke die kürzeste Tour durch Städte in Baden-Württemberg und vergleiche sie mit Nächster Nachbar, 2-opt und der exakten Lösung.

*Round trip through Baden-Württemberg* – Click the shortest tour through cities in Baden-Württemberg and compare it with nearest neighbour, 2-opt and the exact solution.

Lernspiel der Abteilung **Angewandte Mathematik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#rundreise`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- 40 Städte, 11 Level mit 5 bis 40 Städten, Bewertung mit Sternen
- Touren der Verfahren einblendbar, 2-opt-Schritte animiert
- Exakte Lösung (Held–Karp) bis 13 Städte
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Problem des Handlungsreisenden, NP-Schwere
- Heuristiken: Nächster Nachbar, 2-opt
- Dynamische Programmierung (Held–Karp)

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-rundreise`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/rundreise.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/rundreise und
  https://github.com/Huskynarr/rundreise

## Lizenz
MIT, siehe [LICENSE](LICENSE).
