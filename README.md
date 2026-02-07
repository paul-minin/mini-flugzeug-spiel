# mini-flugzeug-spiel

Kleines HTML5-Canvas-Spiel: fliege mit dem Flugzeug, weiche Hindernissen aus und sammle Punkte. Funktioniert mit Tastatur (Pfeile / W S) und Touch (Auf/Weg-Tasten). 

## Lokales Ausführen
- Einfach `index.html` im Browser öffnen (für lokale Dateibasis funktioniert es in den meisten Browsern).
- Für lokale Server (empfohlen):
  - Python 3: `python -m http.server 8000` und dann `http://localhost:8000` öffnen

## Veröffentlichen auf GitHub (manuell)
1. Im Projektordner initialisieren:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: mini-flugzeug-spiel"
   ```
2. Erstelle ein neues Repo auf GitHub (z. B. `mini-flugzeug-spiel`) über die Webseite oder CLI (`gh repo create`).
3. Füge Remote hinzu und pushe:
   ```bash
   git remote add origin https://github.com/DEINBENUTZERNAME/mini-flugzeug-spiel.git
   git branch -M main
   git push -u origin main
   ```

## GitHub Pages (optional)
- Aktiviere Pages in `Settings → Pages` und wähle Branch `main` (oder verwende `gh` CLI: `gh repo edit --enable-pages` oder `gh pages -d .`).

## Lizenz
MIT — siehe LICENSE

Viel Spaß! Wenn du möchtest, kann ich das Repository auch komplett für dich vorbereiten oder ein GitHub-Repo anlegen und hochladen — dann bräuchte ich noch die Erlaubnis, wie du das gern hättest.