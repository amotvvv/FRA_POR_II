# Português A1 — 15 minuti al giorno (PWA)

App PWA leggera per imparare Portoghese (livello A1) in 15 minuti al giorno per 20 lezioni.
Pensata per essere pubblicata su **GitHub Pages** senza build.

## ✨ Funzionalità
- 20 lezioni × ~15 minuti: vocabolario, frasi con **verbi in grassetto**, quiz (scelta multipla, riempi, associa, riordina)
- Sfida del giorno + curiosità culturale
- Timer 15:00, barra progresso, streak giornaliero
- PWA installabile su Android/iOS/Desktop (offline-ready con `sw.js`)
- Contenuti separati in `data/lessons.json` (facile aggiornare senza toccare il codice)
- Palette giallo/arancione, icona ispirata alla bandiera PT

## 📁 Struttura
```
index.html
css/styles.css
js/app.js
data/lessons.json
manifest.webmanifest
sw.js
icons/icon-192.png
icons/icon-512.png
.github/workflows/pages.yml   # (opzionale) Deploy automatico
.nojekyll
```

## 🚀 Pubblicazione rapida (GitHub Web UI)
1. Crea un nuovo repository (es. `pt-a1-pwa`).
2. Carica **tutti i file** contenuti in questo progetto nella **root** del repo.
3. Vai su **Settings → Pages**.
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` (root).
4. Attendi 1–2 minuti: la PWA sarà online all’URL GitHub Pages del repo.
5. Apri l’app e premi “Installa” per aggiungerla al telefono.

> In alternativa, attiva il workflow in `.github/workflows/pages.yml` (Actions → Enable) per deploy automatico.

## 🧪 Test in locale (senza server)
Apri `index.html` direttamente: funziona anche da file locale.
> Nota: il Service Worker si attiva solo da `http(s)` o `localhost`.

## ✏️ Aggiornare contenuti (senza riscrivere l’app)
Modifica `data/lessons.json`. Ogni lezione ha:
```json
{
  "title": "Lição X — ...",
  "vocab": [{"pt": "água", "it": "acqua"}],
  "phrases": ["Eu <b>bebo</b> água."],
  "quizzes": [ { "type": "multipleChoice", "q": "...", "options": [], "correctIndex": 0 } ],
  "challenge": "…",
  "culturalNote": "…"
}
```
Nei testi **evidenzia i verbi** con `<b>…</b>` per coerenza.

## 🔧 Personalizzazioni rapide
- **Nome app/icone**: `manifest.webmanifest`, cartella `icons/`
- **Colori**: `css/styles.css` (variabili CSS `--primary`, `--accent`, `--bg`)
- **Durata lezione**: cerca `15*60` in `js/app.js` e modifica.

## 🔐 Permessi & privacy
Nessun backend, nessun tracciamento. Progressi salvati in `localStorage` sul dispositivo.

## 📄 Licenza
MIT — libero uso e modifica a tuo rischio.
