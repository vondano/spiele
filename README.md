# Spiele

Landingpage: https://vondano.github.io/spiele/

Jedes Spiel liegt in einem eigenen Repo. Die Karten stehen in `spiele.json`:

- `name`, `beschreibung`, `bild` (16:9 in `vorschau/`)
- `pfad`: Adresse des Spiels, zum Beispiel `/sonnenland/`. Fehlt er und gibt es keine `downloads`, zeigt die Karte „Noch nicht hochgeladen“.
- `downloads`: für Spiele zum Herunterladen, Liste aus `text` (Beschriftung) und `pfad` (Adresse der Datei).

QR-Codes: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) von Kazuhiko Arase, MIT-Lizenz.
