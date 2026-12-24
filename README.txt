PKS: sumluvinjourney — iPad PWA package

Files:
- index.html: the website
- manifest.webmanifest: installable web app settings
- service-worker.js: offline app-shell cache
- pks-icon-192.png / pks-icon-512.png: app icons

Important:
1. This package must be served from an HTTPS website to install as a Home Screen web app and use its service worker. Opening index.html directly from Files is useful for previewing but does not enable full PWA installation/offline caching.
2. Personal records are stored in this browser on this iPad using localStorage. They are not uploaded to a server.
3. Use BACK UP DATA regularly and save the downloaded JSON file somewhere separate (for example, Files/iCloud Drive). RESTORE imports a previous PKS backup and replaces the current browser data.
4. Do not clear Safari website data for the hosted PKS site. Browser storage is not a substitute for backups. iPadOS/browser behaviour and device failure can still cause data loss.
5. This build does not yet provide strong password-based encryption. The iPad passcode and keeping the device private are important. Do not treat a simple website login screen as secure encryption.
