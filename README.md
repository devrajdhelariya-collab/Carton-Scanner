# Offline Box & Carton QR Tracker (v1)

A lightweight, offline-first web app (PWA) for RF terminals to track which **Carton QR** is packed inside which **Box QR**, prevent duplicate scans, filter by date range, and export/link directly to Excel (`.csv`).

## Files to Upload to GitHub
Upload all 4 files (plus this `README.md`) to the root of your GitHub repository:
- `index.html` — The main app
- `manifest.json` — Allows installing the app on your RF terminal home screen
- `sw.js` — Service worker that caches the app for 100% offline use
- `icon.svg` — App icon

## How to Host on GitHub Pages (Free)
1. Go to [github.com](https://github.com) and click **New repository**.
2. Name it `carton-qr-tracker`, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file** and drag all files from this folder into the browser.
4. Click **Commit changes**.
5. Open **Settings** → **Pages**.
6. Under **Build and deployment** → **Branch**, select `main` and `/ (root)`, then click **Save**.
7. Wait 1–2 minutes. GitHub will give you a live link like:
   `https://<your-username>.github.io/carton-qr-tracker/`

## How to Use on Your RF Terminal (Offline)
1. Connect the RF terminal to Wi-Fi once and open your GitHub Pages link in Chrome or Edge.
2. Wait a few seconds so the offline cache installs automatically.
3. Optional: Tap the browser menu (**⋮**) → **Add to Home screen** / **Install app** to launch it full-screen.
4. Turn off Wi-Fi if needed—the app keeps working completely offline!
5. Enter your **Scanner / Operator Name** (first-time setup), scan a **Box QR**, then scan each **Carton QR**.
6. Tap **+ New Box** when moving to the next box, and use **Link Single Excel (.csv)** (Chrome/Edge desktop/supported devices) or **Download Excel (.csv)** to save your records.

## Important Note About Data Storage
- GitHub Pages hosts the **app code only**—it does not send your scanned records to GitHub.
- All records stay saved locally on each RF device in browser storage until exported or cleared.
- Use **Import (.csv)** to merge exported files from multiple RF terminals into one master sheet without duplicates.
