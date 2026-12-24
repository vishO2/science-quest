SCIENCE QUEST – ANDROID/PWA PACKAGE

This package keeps your original HTML science app and adds:
- PWA manifest and app icons
- Service worker for offline caching of the app shell
- Home-screen installation support

IMPORTANT:
1. A service worker cannot run when you open index.html as file:// on your phone.
2. Upload the contents of this folder to an HTTPS host (for example GitHub Pages).
3. Open the published HTTPS URL in Chrome, wait for it to load, then use Chrome menu > Install app (or Add to Home screen).
4. Open the app once while online before testing offline.
5. Google Fonts in the original file are external, so those fonts may fall back when offline. The app itself and its bundled HTML should still load.

This is an installable PWA, not yet a signed standalone APK. For an APK, package the published PWA with PWABuilder / Trusted Web Activity after verifying it works.
