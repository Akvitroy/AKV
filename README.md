# AKVITROY Invoice & Dispatch System (AKV)

Progressive Web App (PWA) for **AKVITROY** customer invoicing, waybills, parcel stickers, courier dispatch handover proof, and GitHub-synced records.

## Files Included (Upload All to GitHub)

- `index.html` — Full app with CENTRUM-style entire-system passcode lock gate, saved-invoice password protection, PDF exports, JSON backup/restore, and GitHub API sync
- `invoices.json` — Empty JSON database file synced via GitHub API
- `manifest.json` — Standalone installable PWA config (`short_name: "AKV"`, white/black theme)
- `sw.js` — Service worker for offline app shell caching (bypasses cache for `invoices.json` & GitHub API)
- `icon-192.png` — Final **AKV** logo icon (192x192)
- `icon-512.png` — Final **AKV** logo icon (512x512)
- `icon-512-maskable.png` — Adaptive maskable **AKV** logo icon for Android/OS cropping
- `apple-touch-icon.png` — iOS Home Screen **AKV** logo icon (180x180)

## Setup on GitHub Pages

1. Create a GitHub repository (use a **Private** repository if you store real customer invoices in `invoices.json`).
2. Upload all 8 files above to the root of your repository.
3. Go to **Settings > Pages**, choose branch `main` and `/ (root)`, then save.
4. Open the published URL on your phone or desktop and tap **Install App (AKV)** / **Add to Home Screen**.
5. On first load, create your **System Passcode** to lock the entire app.
6. Inside the app, open **GitHub Cloud Storage Sync**, enter your GitHub username, repo name, branch (`main`), path (`invoices.json`), and a **Personal Access Token** (`repo` scope), then click **Save GitHub Settings** to Pull/Push records directly to GitHub.
