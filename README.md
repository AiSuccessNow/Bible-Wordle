# FUN Bible Wordle

A lightweight, Bible–themed Wordle-like. Guess a 5‑letter word to reveal a joyful KJV verse.
Built as a single HTML file with a PWA manifest, service worker, and tiny celebratory effects.

## ✨ Features
- Daily + two Bonus puzzles (client–side seeded so everyone gets the same Daily).
- KJV verse reveal after a correct solve.
- Tiered rewards: emoji confetti, keyboard ripple, tile sparkles, verse highlight, streak toast.
- Accessibility: color‑blind mode, reduced‑motion support, keyboard + on‑screen input.
- PWA: offline support, install nudge, maskable icons.
- Zero dependencies; works on GitHub Pages.

## 📁 Project structure
```
.
├─ index.html                  # The entire game (UI + logic)
├─ manifest.webmanifest        # PWA manifest
├─ sw.js                       # Service worker (offline / cache)
├─ favicon.png / favicon.ico
└─ icons/
   ├─ icon-192.png
   ├─ icon-512.png
   ├─ maskable-512.png
   └─ apple-touch-icon-180.png
```

## 🛠 Local development
> Service workers only work on **https** or **localhost**. Use a local server.

- Python: `python3 -m http.server 5173` then open <http://localhost:5173>
- Node: `npx serve -l 5173` then open <http://localhost:5173>

Edits to `index.html` are hot‑reloaded by your browser on refresh.  
If the service worker caches an older version, do a **hard refresh** (Shift+Reload) once.

## 🚀 Deploy to GitHub Pages (Actions)
This repo already includes a workflow at `.github/workflows/pages.yml`.
1. Push to **main** (or trigger the workflow manually via the **Actions** tab).
2. In **Settings → Pages**, set **Source = GitHub Actions** (one‑time).
3. The site will publish at `https://<user>.github.io/<repo>/`.

### Alternative: Pages from `/docs`
If you prefer **Pages → Source = GitHub Pages / docs folder**, move these files into `/docs` and change the workflow path to `docs` in `upload-pages-artifact`.

## 🔧 Customization
- **Word list and verses:** Edit the `ANSWERS` array in `index.html`. Each item is `{ w, ref, verse }` (word must be 5 letters).
- **Theme colors:** Adjust CSS variables in the `<style>` block (`--bg`, `--panel`, etc.).
- **Confetti / rewards:** Tweak counts and durations in `celebrate()`, `keyboardRipple()`, `tileSparkle()`.
- **Install prompt text:** See `installNudgeSetup()` strings.

## 🧰 Troubleshooting
- **Board/keyboard disappeared?** Check the browser console for JS syntax errors. Any parse error will stop rendering.
- **Stale assets:** Hard refresh (Shift+Reload) to bypass the service worker once after deploys.
- **iOS install prompt:** iOS Safari lacks `beforeinstallprompt`; we show a “How” tip instead.

## 📜 License
MIT (or your preferred license).
