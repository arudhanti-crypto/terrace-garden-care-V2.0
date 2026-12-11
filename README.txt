Terrace Garden Care — PWA-ready project

This folder contains the phone-friendly app plus the web app manifest, icons and service worker needed for PWA packaging.

To make a real Android APK using only a phone:
1. Upload the contents of this folder to a public HTTPS static website you control (for example, a GitHub Pages site).
2. Open the published HTTPS site in Chrome and confirm the app loads.
3. Open PWABuilder.com, enter the exact HTTPS site URL, then choose Package for stores > Android > Generate Package.
4. For a personal installable APK, choose the Other Android packaging option if offered. Select a new signing key if you want a signed installable build, and keep the signing key and its passwords private and backed up.
5. Download the package ZIP, extract it in Files, find the .apk and install it. Only install the APK you generated yourself.

The APK is a Trusted Web Activity wrapper around the hosted website. It needs the website to remain online for app content and weather updates. Garden entries/photos are stored in the browser's local storage on that device. This is a prototype, not a native app-store release.
