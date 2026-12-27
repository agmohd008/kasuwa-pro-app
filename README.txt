KASUWA PRO — ANDROID-FIRST PWA STARTER
======================================

Included
- Offline-first local records using IndexedDB
- Product inventory with cost, selling price and stock quantity
- Multi-item sales, stock deduction and customer credit balances
- Customer records and repayment recording against an invoice
- Expense tracking
- Basic profit/loss reporting
- 80mm thermal receipt print layout (Android print service/Bluetooth print app compatibility depends on the phone/printer)
- JSON local backup and restore
- Dropbox OAuth 2.0 Authorization Code + PKCE, refresh token support, upload/download backup
- PWA manifest and service worker

IMPORTANT LIMITATIONS
- This is a browser-based installable PWA project, not a signed native APK.
- Host the files on an HTTPS static host before installing and connecting Dropbox.
- In Dropbox Developer Console, configure Scoped access > App folder, enable:
  files.content.write
  files.content.read
  files.metadata.read
- Turn ON "Allow public clients".
- Register the exact redirect URI after hosting. It is the deployed app URL including its path, e.g. https://YOUR-HOST/kasuwa-pro/ (use the exact URL you open).
- The Dropbox App Key is entered in the app's Backup & settings screen. Do NOT embed an App Secret or generate a long-lived access token.
- Dropbox backup is written to /KasuwaPro-backup.json in the app's dedicated App Folder.
- After authorization, backups run automatically after local data changes (debounced by 2.5 seconds). Test restore only after taking a current backup.

DEPLOYMENT
1. Upload index.html, app.js, manifest.webmanifest and sw.js to an HTTPS static host (GitHub Pages, Netlify, or another static host).
2. Open the hosted URL in Chrome on Android.
3. In Dropbox Developer Console > Settings > OAuth 2, add that exact hosted URL to Redirect URIs.
4. Open Kasuwa Pro > Backup & settings, paste the Dropbox App Key, tap Connect Dropbox, and approve access.
5. In Chrome menu, choose Install app / Add to Home screen.

DATA SAFETY
Records live in the browser storage on this phone. Do not clear browser data or uninstall until you have exported a JSON backup or confirmed Dropbox backup. This starter has not undergone production security review or extensive device/printer testing.
