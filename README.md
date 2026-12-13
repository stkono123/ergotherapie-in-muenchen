# Ergotherapie in München

Website der Privatpraxis von Steffie Konopatzki, Herzogstraße 77, 80796 München.

Reine statische Website aus HTML und CSS. Es gibt keinen Build Schritt: Jede Datei wird so ausgeliefert, wie sie im Repository liegt. Gehostet wird über IONOS Deploy Now auf www.ergotherapie-in-muenchen.de.

## Aufbau

Jede Seite ist ein Ordner mit einer index.html, die Adresse ist also der Ordnername (z. B. /ergotherapie-kinder/).

- `index.html`: Startseite
- `ergotherapie-kinder/`, `ergotherapie-erwachsene/`, `elternberatung/`, `hausbesuche/`: Angebot
- `ueber-mich/`, `ablauf-und-kosten/`, `was-ist-ergotherapie/`, `ergotherapie-schwabing/`, `kontakt/`: Praxisinfo
- `impressum/`, `datenschutz/`: Rechtliches
- `404.html`: Fehlerseite
- `assets/css/site.css`: Gemeinsames Stylesheet für alle Seiten (Farben, Schrift, Bausteine)
- `assets/img/`: Logo, Portrait, Favicon Set (SVG, Apple Touch Icon, 192 und 512 px), dazu `favicon.ico` und `site.webmanifest` im Hauptordner
- `assets/fonts/`: Schrift Lato, lokal eingebunden (keine Verbindung zu Google Fonts)
- `.htaccess`: 301 Weiterleitungen von den alten WordPress Adressen
- `sitemap.xml`, `robots.txt`

Header, Navigation und Footer stehen in jeder Seite einzeln. Wer einen Menüpunkt ändert, muss das in allen index.html Dateien tun.

## Stand

- Alle Seiten tragen vorerst `noindex, nofollow`, solange die alte Seite noch läuft. Beim Livegang entfernen.
- Pinke Prüfhinweis Boxen markieren offene Punkte (rechtlich und inhaltlich). Vor dem Livegang klären und entfernen.
- In der `.htaccess` ist die Umleitung von www auf die Adresse ohne www vorbereitet, aber auskommentiert. Erst aktivieren, wenn beide Varianten in Deploy Now verbunden sind.
- Phase 2 Themenseiten (ADHS, LRS, Schlaganfall usw.) folgen nach dem Livegang.
