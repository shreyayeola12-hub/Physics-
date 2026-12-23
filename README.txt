PHYSICS UNIVERSE – INSTALLABLE WEB APP PACKAGE

CONTENTS
- index.html: your Physics Universe website
- manifest.webmanifest: app name, icon and home-screen display settings
- sw.js: offline cache support
- icons/: app icons

IMPORTANT
A PWA must be hosted on HTTPS (or localhost) for Chrome to offer Install app / Add to Home screen and for the service worker to work. Opening index.html directly from the phone's file manager will NOT enable PWA installation.

PUBLISHING
Upload the CONTENTS of this folder to a static website host that provides HTTPS. Keep the folder structure unchanged. Once the site is live at its HTTPS address:
1. Open that HTTPS address in Chrome on Android.
2. Open Chrome's three-dot menu.
3. Choose Install app (or Add to Home screen, depending on Chrome version).
4. Confirm Install.
5. Open the installed Physics Universe app once while online so its files can be cached for offline use.

Do not rename or remove index.html, manifest.webmanifest, sw.js, or the icons folder.
