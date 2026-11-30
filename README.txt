====================================================
LET US LEARN - Android APK & GitHub Setup Guide
====================================================

DEFAULT LOGIN CREDENTIALS:
- User ID  : 9832690012
- Password : GJAPM3201C
(You can enable Fingerprint Lock or change ID/Password inside the Profile tab.)

FILES INCLUDED IN THIS ZIP:
1. index.html    -> Complete LET US LEARN web application
2. manifest.json -> Android PWA app configuration
3. sw.js         -> Offline Service Worker required for APK packaging
4. icon-512.png  -> App launcher icon (512x512)
5. README.txt    -> This setup guide

HOW TO GET YOUR FREE ANDROID APK (3 STEPS):

STEP 1: EXTRACT THIS ZIP
- On Android: Open your 'Files' app, tap LET-US-LEARN-Ready.zip, and tap 'Extract'.
- On PC/Laptop: Right-click LET-US-LEARN-Ready.zip and click 'Extract All'.

STEP 2: UPLOAD TO GITHUB PAGES (FREE HOSTING)
1. Go to https://github.com and sign in (or create a free account).
2. Tap the '+' icon at the top right -> 'New repository'.
3. Name it: let-us-learn
4. Select 'Public' and tap 'Create repository'.
5. Tap 'uploading an existing file'.
6. Select the 4 extracted app files:
   - index.html
   - manifest.json
   - sw.js
   - icon-512.png
   (Upload the files directly, NOT the zip file itself.)
7. Scroll down and tap 'Commit changes'.
8. Open repository 'Settings' -> 'Pages' (left menu).
9. Under 'Branch', select 'main' and '/ (root)', then tap 'Save'.
10. Wait 1-2 minutes and refresh. Copy your live link:
    https://YOUR-USERNAME.github.io/let-us-learn/

STEP 3: GENERATE & INSTALL THE APK
1. Open https://www.pwabuilder.com in your browser.
2. Paste your GitHub Pages link and tap 'Start'.
3. Tap 'Package for Stores' -> 'Android' -> 'Generate Package'.
4. Download the zip, extract it, and tap 'app-release-signed.apk' on your phone to install!
