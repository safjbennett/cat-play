# Cat Play

A fullscreen cat-entertainment web app. Mice scurry between holes, birds fly through, bugs crawl by, and a laser dot teases — with synthesized squeaks, chirps, and wing flaps. Lock button in the top-right ignores cat paws.

## Why a hosted version

Opening the HTML directly from the iOS Files app uses the `file://` protocol, which blocks Web Audio, fullscreen, and PWA "Add to Home Screen" features. Hosting it on Vercel gives a real `https://` URL and everything works.

## Deploy options (pick one)

### Easiest: drag-and-drop deploy

1. Go to https://vercel.com/new
2. Sign in with GitHub, GitLab, or email
3. Click **"Browse"** under the deploy area, or drag this whole `cat-play-vercel/` folder onto the page
4. Vercel auto-detects it as a static site — click **Deploy**
5. You get a URL like `https://cat-play-xxxx.vercel.app`
6. Open that URL in Safari on your iPhone/iPad

### Vercel CLI (one command)

If you have Node installed:

```bash
cd cat-play-vercel
npx vercel --prod
```

Follow the prompts (it'll ask you to log in the first time). When it finishes you'll get a production URL.

### GitHub method

1. Create a new repo and push this folder's contents to it
2. On vercel.com, click **"Add New Project"** → import the repo → Deploy
3. Every future `git push` redeploys

## Using it on the iPad/iPhone

1. Open the Vercel URL in Safari
2. Tap **"Tap to begin"** — this is required so Safari allows audio playback
3. For true edge-to-edge fullscreen: tap the Share button → **"Add to Home Screen"** → launch from the home screen icon (Safari's URL bar disappears, looks like a real app)

## Lock button

Top-right corner. Tap-and-hold for 0.25 seconds to lock. Once locked, the canvas ignores all paws/taps. To unlock, hold the lock button for **1.5 seconds** (a yellow progress bar fills along the top edge). Cats don't do sustained holds, so they can't unlock it.

## Local preview before deploying

```bash
cd cat-play-vercel
npx serve .
```

Then open the printed URL on your phone (must be on the same Wi-Fi network).

## Files

- `index.html` — the whole app (HTML + CSS + JS in one file)
- `manifest.json` — PWA manifest for "Add to Home Screen"
- `vercel.json` — Vercel config (cache headers, clean URLs)
- `package.json` — convenience scripts
