JEE Comeback 2027 — installable offline web app

IMPORTANT:
- This package must be hosted on an HTTPS website before Chrome will offer Install/Add to Home screen.
- After hosting, open the website once while online. The service worker caches the app so it can reopen offline.
- Your tracker entries are stored in the browser on that device. Use the in-app Export backup regularly.
- Do not open index.html directly from Downloads; local file:// pages cannot register a service worker.

Files:
- index.html: tracker
- manifest.webmanifest: app name, icon and display settings
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

After hosting:
1. Open the HTTPS site in Chrome on Android.
2. Wait for the page to finish loading.
3. Open Chrome menu (⋮) and choose Install app / Add to Home screen if offered.
4. Launch it once. Then test by turning off internet and reopening it.
