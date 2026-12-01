# Nibble Snake

A cute, fast, swipe-controlled take on classic Snake. Installable as a PWA and playable offline.

- **Steer:** swipe anywhere (or arrow keys / WASD on desktop). Space pauses.
- **Rules:** classic. Walls and your own tail end the run; every fruit makes you faster.
- **Extras:** sound and vibration toggles, auto-pause when the app is hidden, light and dark themes.

## Project layout

```
public/
  index.html             the whole game (HTML, CSS, JS in one file)
  manifest.webmanifest   PWA manifest
  sw.js                  service worker (offline cache)
  icons/                 app icons (SVG source + PNGs)
vercel.json              static hosting config for Vercel
```

There is no build step and no dependencies.

## Run locally

```bash
npx serve public
# or
python3 -m http.server 8080 --directory public
```

Open the address it prints. The service worker only runs on `localhost` or over HTTPS.

## Deploy to Vercel

1. In Vercel, **Add New → Project** and import this GitHub repo.
2. Leave Framework Preset as **Other**. `vercel.json` already sets the output directory to `public` with no build command.
3. Deploy. Every push to `main` redeploys automatically.

Or from the CLI: `npx vercel --prod`.

## Install on a phone

- **Android (Chrome):** open the site, then tap **Install app** in the menu (or the install prompt).
- **iPhone (Safari):** tap **Share → Add to Home Screen**.

## Shipping updates

When you change anything in `public/`, bump `VERSION` in `public/sw.js` (for example `nibble-v2`) so installed copies pick up the new files.
