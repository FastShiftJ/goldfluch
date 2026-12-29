# Goldfluch

Ein 3D-Endlosläufer für den Browser im Stil von Temple Run. Du hast einen goldenen Götzen gestohlen und fliehst vor drei Tempelwächtern durch den Dschungel.

## Spielen

`index.html` in einem aktuellen Browser mit WebGL öffnen. Es gibt keinen Build-Schritt. Three.js und die Schriften werden aus dem Netz geladen, deshalb ist eine Internetverbindung nötig.

| Aktion | Handy | Tastatur |
|---|---|---|
| Spur wechseln, an Ecken abbiegen | nach links oder rechts wischen | ← → oder A D |
| Springen | nach oben wischen | ↑, W oder Leertaste |
| Rutschen | nach unten wischen | ↓ oder S |
| Pause | Knopf oben links | Esc oder P |

## Inhalt

- Zufällig erzeugte Strecke mit Ecken, Abzweigungen, Brücken und Säulengängen
- Hindernisse: Wurzeln, Mauern, Steintore, Statuen, Feuer, Lücken
- Fundstücke: Magnet, Schild, Sprint und Doppelgold, im Laden verbesserbar
- 19 Aufgaben, die den Punkte-Multiplikator erhöhen
- Grafik, Musik und Geräusche entstehen vollständig im Code

Bestwert, Münzen und Verbesserungen liegen im `localStorage` des Browsers.

## Technik

Alles steckt in `index.html`: HTML, CSS und JavaScript mit [Three.js](https://threejs.org/) 0.160.0.
