AZNAG ORDER — Offline-ready update

Files added/updated:
- index.html: saves the pasted WhatsApp text and converted table data locally in this browser/device; shows online/offline status; registers the service worker.
- service-worker.js: caches the app shell and the SheetJS library after it is first loaded online.
- manifest.json and icon files are retained.

Deploy:
1. Upload the contents of this folder to the existing GitHub Pages repository, keeping the same paths.
2. Commit the changes.
3. Open the app once while online and wait for it to finish loading.
4. Close and reopen it, then test with Airplane Mode enabled.

Important limitations:
- Local saved data stays in that browser/device. It is not shared with other staff phones.
- This project has no backend/API, so queued orders cannot synchronize to a central server or across devices.
- The Excel library is cached after it has successfully loaded once online. If it has not been cached, use the CSV fallback while offline.
- Do not clear Safari/site data if you need to retain locally saved order text and converted rows.
