# GregMat 960 — GRE vocab trainer

All 960 words from the GregMat 32-group list, with flashcards (spaced repetition), quizzes, search, personal notes and a 60-day plan.
Works offline and can be installed on your phone's home screen.

## Deploy on GitHub Pages
1. Create a new repository on GitHub (e.g. `gre-vocab`). It must be **public** for free GitHub Pages.
2. Upload every file in this folder (index.html, manifest.json, sw.js, the three .png icons, README.md) to the repository root.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`, then Save.
4. After 1–2 minutes the site is live at `https://<your-username>.github.io/gre-vocab/`.

## Install on your phone
- Android (Chrome): open the link → ⋮ menu → **Add to Home screen** / **Install app**.
- iPhone (Safari): open the link → Share → **Add to Home Screen**.

## Progress
Progress is stored on each device separately (browser storage). To move it between laptop and phone,
use **Save / settings → Copy backup** on one device and **Restore backup** on the other.

## Updating the site
After changing `index.html`, change `VERSION` in `sw.js` (e.g. `gre960-v2`) so installed copies pick up the new version.
