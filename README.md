# BETTER 2027

A free, personal-use habit and life dashboard.

## Quick start on your Mac
1. Unzip `BETTER-2027.zip`.
2. Open `index.html` in a modern browser (Chrome or Safari).
3. Your entries save in that browser on that device.

For PWA installation and offline caching, serve it over HTTPS (for example GitHub Pages) or localhost. Opening the HTML directly still works for daily use, but browser install/offline features may not be available.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new public repository named `better-2027`.
2. Upload `index.html`, `manifest.webmanifest`, and `service-worker.js` to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Open the Pages URL once on each device.
6. On iPhone/iPad Safari: Share → Add to Home Screen. On Mac Chrome: use the install icon or menu → Save and share → Install page as app.

## Manual backup and restore
Use the Backup button on each device to download a JSON backup. Transfer that file to your other device (AirDrop, iCloud Drive, or Files), open BETTER 2027 there, choose Restore, and select the backup. Restore replaces the current app data on that device, so export first if you want to preserve both sets.

## Privacy and limitations
- No account, analytics, paid API, or external database is used.
- Data is stored in browser local storage on the current device.
- Your devices do not sync automatically. Back up and restore manually.
- Clearing browser website data can erase entries. Export backups regularly.
- This is a starter personal tracker, not a financial, medical, or cloud backup service.
