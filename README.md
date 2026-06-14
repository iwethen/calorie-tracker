# Active Calories — GitHub Pages

A cloud-synced active-calorie tracker. Syncs across all your devices via Supabase.

## Files
- `index.html` — the app
- `manifest.webmanifest` — PWA manifest (installable app)
- `sw.js` — service worker (instant load + offline shell; never caches Supabase)
- `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` — app icons

## Deploy to GitHub Pages (one-time, ~5 min)

1. Go to **github.com** → **New repository**.
   - Name it e.g. `calories` (or anything).
   - Set it **Public** (Pages is free for public repos).
   - Click **Create repository**.

2. On the new repo page, click **uploading an existing file**.
   - Drag in **all** the files from this folder (index.html, sw.js, manifest.webmanifest, and the 4 icons).
   - Click **Commit changes**.

3. Go to repo **Settings** → **Pages** (left sidebar).
   - Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)** → **Save**.

4. Wait ~1 minute. The page will show your live URL:
   `https://<your-username>.github.io/calories/`

5. Open that URL on your phone and laptop.
   - **iPhone (Safari):** Share → Add to Home Screen → opens full-screen like an app.
   - **Android (Chrome):** menu → Install app / Add to Home screen.

## Updating later
Replace `index.html` (or any file) in the repo — every device gets the update
automatically. If the app looks stale after an update, bump the cache name in
`sw.js` (`active-calories-v1` → `-v2`) so the old cache clears.

## Note on privacy
Your Supabase anon key is embedded in `index.html`. Keep the repo/URL private to
your own use — anyone with the link can read/write your calorie data.
