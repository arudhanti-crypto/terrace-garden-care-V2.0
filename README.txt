Terrace Garden Care - Version 2.0

Files:
- index.html: app screens and features
- manifest.webmanifest: installable PWA details
- sw.js: service worker with v2 cache name
- icon-192.png and icon-512.png: app icons

Version 2.0 additions:
- Reminder Center: due and upcoming watering/fertilizer tasks
- Daily Garden Checklist: six daily checks with progress saved on this device and reset each day
- Optional notification permission prompt from Reminder Center (notifications are shown when the user taps Enable reminder notifications; this is not an automatic background schedule)

Publishing update:
1. In your GitHub repository, replace the existing files with these six files from this ZIP.
2. Commit the changes to the main branch.
3. Wait for GitHub Pages to publish, then open the website in Chrome and refresh it.
4. Close and reopen the installed app. If it still shows the old version, open the website in Chrome, refresh once, then reopen the app.

Important:
- Existing plant, watering, fertilizer, and growth records remain in this browser's local storage when the same site origin is used.
- Data is stored on this device/browser and is not automatically synced to another device.
- Watering dates are reminders only. Check soil moisture and local conditions before watering.
