# YouTube → NotebookLM (Mobile PWA) 📱

Progressive Web App für Android. Teile YouTube-Videos direkt aus der YouTube-App und sammle sie für NotebookLM.

## Deployment auf GitHub Pages (kostenlos)

### 1. GitHub Repository erstellen
1. Geh auf [github.com/new](https://github.com/new)
2. Name: `yt-to-notebooklm` (oder beliebig)
3. **Public** lassen
4. Repository erstellen

### 2. Dateien hochladen
1. Klick auf **"uploading an existing file"**
2. Zieh alle Dateien aus diesem Ordner rein:
   - `index.html`
   - `share.html`
   - `sw.js`
   - `manifest.json`
   - `icon-192.png`
   - `icon-512.png`
3. Commit

### 3. GitHub Pages aktivieren
1. Geh zu **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **(root)**
4. Save
5. Warte 1-2 Minuten → Deine URL ist: `https://DEIN-USERNAME.github.io/yt-to-notebooklm/`

### 4. PWA auf Pixel installieren
1. Öffne die URL in Chrome auf deinem Pixel 10 Pro
2. Chrome zeigt **"App installieren"** oder geh ins Chrome-Menü → **"Zum Startbildschirm hinzufügen"**
3. Die App erscheint auf deinem Homescreen

## Nutzung

### Video teilen
1. Öffne die **YouTube-App**
2. Bei einem Video → **Teilen**
3. Wähle **"YT→NLM"** aus der Teilen-Liste
4. Das Video wird automatisch gespeichert

### An NotebookLM senden
1. Öffne die PWA
2. Trage einmalig deine Notebook-URL ein
3. Klick **"An NotebookLM senden"**
4. URLs werden kopiert + NotebookLM öffnet sich
5. In NotebookLM: Quellen → Websites → Einfügen (Ctrl+V / long-press → Einfügen)

## Hinweise
- Share Target funktioniert nur wenn die PWA installiert ist (nicht nur im Browser)
- Die Daten werden lokal auf dem Gerät gespeichert (localStorage)
- Die PWA muss über HTTPS laufen (GitHub Pages macht das automatisch)
