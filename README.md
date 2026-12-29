# Grenzschicht: Gate 9 – Browserversion

Fertig gebaute Web-Fassung des Spiels (Godot 4.8, ohne Threads, läuft auf GitHub Pages ohne besondere Server-Header).

## Online stellen

Settings → Pages → Source: „Deploy from a branch" → Branch `main`, Ordner `/ (root)` → Save.
Nach ein bis zwei Minuten liegt das Spiel unter `https://conlog06.github.io/gate9-wb/`.

## Dateien

- `index.html` – Seite mit Ladebalken
- `index.js`, `index.audio*.js` – Godot-Laufzeit
- `motor.bin` – Engine (WebAssembly, gzip-gepackt, wird im Browser entpackt)
- `spiel.bin` – Spieldaten (gzip-gepackt)
- `.nojekyll` – damit GitHub Pages die Dateien unverändert ausliefert

Spielstände liegen im Browser-Speicher des jeweiligen Geräts.
