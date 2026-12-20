Sandhya Kaala - Standalone PWA
Build 2026.12.20-15

Files:
- index.html
- manifest.webmanifest
- sw.js
- icon-180.png, icon-192.png, icon-512.png

Deploy:
Upload all files together to Cloudflare Pages (or any HTTPS static host), keeping them in the same folder/root.

iPhone install:
1. Open the deployed HTTPS link in Safari.
2. Tap Share.
3. Tap Add to Home Screen.
4. Keep the name Sandhya Kaala and tap Add.

Notes:
- No login is required.
- After the first successful load, the app shell and offline place list are cached for offline use.
- Location permission is requested only when the user taps Use my current location.
- Alerts: tap the bell icon at the top right to enable Pratah/Madhyahnikam/Sayam notifications
  (10 minutes before start) for the selected place, send a test, or
  disable them. On iPhone the app must be installed to the Home
  Screen (iOS 16.4+) for notifications. Alert delivery uses the
  sandhya-alerts Cloudflare Worker; only the push subscription,
  place coordinates, time zone and language are sent to it.
