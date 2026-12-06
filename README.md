# ASL Rules Desk (standalone)

Standalone, offline-capable web app (PWA): ASL Advanced Sequence of Play, Turn Phases, IFT / Morale / Rally / Close Combat / Ordnance engine, a searchable rulebook digest, Appendix 1 counters, OBA/Overrun flow charts, and chart scans from the Appendix 7 dividers.

No links to any other app or site. Everything is in this repo.

## Files
- `index.html` : the entire app (rule data embedded)
- `charts/`, `skin/` : chart scans and cover art
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` : install metadata
- `sw.js` : service worker for offline use

## Publish with GitHub Pages
Settings > Pages > Deploy from a branch > `main` / root. Open the page once while online.

## Install
- **iPad / iPhone (Safari):** Share > Add to Home Screen.
- **Android (Chrome):** menu > Install app.

## Updating
Replace `index.html`, bump `VERSION` in `sw.js`, commit.
