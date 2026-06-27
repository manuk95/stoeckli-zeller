# STÖCKLI & ZELLER

Website für das Schweizer Live-Duo STÖCKLI & ZELLER.

Die Website ist ein responsiver, barrierearm umgesetzter Onepager in reinem HTML, CSS und JavaScript. Sie benötigt weder Framework noch Build-Schritt und ist für GitHub Pages vorbereitet.

## Dateistruktur

```text
stoeckli-zeller/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    ├── icons/
    │   └── favicon.svg
    └── img/
        └── duo-placeholder.svg
```

## Lokales Öffnen

`index.html` im Browser öffnen. Da alle Pfade relativ sind, funktioniert die Website direkt ohne lokalen Webserver und ohne Installation.

## GitHub Pages Deployment

GitHub Pages kann ohne Build-Schritt direkt aus dem Repository bereitgestellt werden:

1. Repository auf GitHub öffnen.
2. **Settings** öffnen.
3. **Pages** öffnen.
4. Unter **Source** die Option **Deploy from a branch** wählen.
5. Als Branch **main** wählen.
6. Als Ordner **/root** wählen.
7. **Save** anklicken.

Nach der ersten Bereitstellung zeigt GitHub die veröffentlichte Adresse im Bereich **Settings → Pages** an. Falls Pages bereits aktiviert wurde, ist dort auch der aktuelle Status sichtbar.

## Texte anpassen

Alle sichtbaren Inhalte befinden sich in `index.html`. Überschriften, Abschnitte und Platzhalter können dort direkt bearbeitet werden. Schweizer Rechtschreibung mit `ss` beibehalten.

## Bilder ersetzen

Das neutrale Duo-Platzhalterbild liegt unter `assets/img/duo-placeholder.svg`. Ein echtes Bild kann im selben Ordner abgelegt und der Pfad im Hero-Bereich von `index.html` angepasst werden. Für gute Darstellung wird ein hochauflösendes Hochformat mit ruhigem Hintergrund empfohlen. Den Alt-Text dabei ebenfalls aktualisieren.

Der Favicon-Platzhalter liegt unter `assets/icons/favicon.svg` und kann durch ein finales SVG-, PNG- oder ICO-Favicon ersetzt werden.

## Kontaktformular aktivieren

Das Formular ist absichtlich statisch und versendet noch keine Daten. Für den produktiven Einsatz kann beispielsweise Formspree, Netlify Forms oder eine eigene serverseitige Mail-Lösung angebunden werden. Dabei müssen `action`, `method` und gegebenenfalls die Feldnamen in `index.html` angepasst werden. Vor der Aktivierung sind Datenschutz und Einwilligung zu prüfen.

## Offene Platzhalter

- Duo- und Musikerbilder
- Telefonnummer und definitive Kontaktangaben
- Konzerttermine
- Songliste oder Repertoireangaben, falls gewünscht
- Fotos, Videos und Hörbeispiele
- Open-Graph-Vorschaubild und definitive Website-Adresse
- Impressum
- Datenschutzerklärung
- Technische Anbindung des Kontaktformulars

## Hinweis

Bilder, Kontaktangaben, Termine, Songliste, Impressum und Datenschutz müssen noch final ergänzt werden. Es wurden bewusst keine Termine, Songs, Telefonnummern oder Adressen erfunden.
