# Daily Nutrition Facts — PWA

## 1. Put it on GitHub Pages
1. Create a new GitHub repo (e.g. `nutrition-plan`).
2. Upload all files in this folder to the repo root: `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
3. In the repo, go to **Settings → Pages**.
4. Under **Source**, select the branch (usually `main`) and folder `/ (root)`, then save.
5. Wait a minute, then your app will be live at `https://YOUR-USERNAME.github.io/nutrition-plan/`.

## 2. Install it on your phone

**iPhone (Safari):**
1. Open the GitHub Pages link in Safari.
2. Tap the Share icon → **Add to Home Screen** → Add.

**Android (Chrome):**
1. Open the link in Chrome.
2. Tap the ⋮ menu → **Install app** (or you'll see an automatic install prompt).

It'll now open full-screen like a normal app, and works offline once loaded.

## 3. How the daily save works
Your checkmarks are saved automatically to your phone's local storage, keyed to that day's date. Come back tomorrow and everything is unchecked again, ready for a new day — no account or internet needed after the first load.

## Updating numbers later
All the food items and totals live near the top of the `<script>` section in `index.html` (`constantItems`, `altItems`, `SANDWICH`). Edit the values there and re-upload the file to GitHub if your plan changes.
