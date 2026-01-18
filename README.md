# Abrechnungsprogramm (GitHub Pages)

## Struktur

```
index.html
/css/styles.css
/js/app.js
/tessdata/deu.traineddata.gz
.nojekyll
```

## GitHub Pages aktivieren
1. Repository → **Settings** → **Pages**
2. **Deploy from a branch**
3. Branch: `main` | Folder: `/(root)`

## Hinweis
- Die OCR-Sprachdatei wird zuerst **lokal** von `tessdata/deu.traineddata.gz` geladen.
- Falls das fehlschlägt, versucht die App automatisch mehrere öffentliche Quellen.
