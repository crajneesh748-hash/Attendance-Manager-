ATTENDANCE MANAGER — iPhone PWA

This is an installable Progressive Web App package with offline caching.
To install it as a true offline-capable Home Screen app on iPhone:
1. Upload the contents of this folder to a static HTTPS host (for example GitHub Pages).
2. Open the hosted HTTPS URL in Safari on the iPhone.
3. Tap Share > Add to Home Screen > Add.
4. Open it once while online; the app files will then be cached for offline use.

Important:
- Opening index.html directly from the Files app is not enough to install a service-worker PWA.
- Attendance records are stored in Safari website storage on that iPhone. Do not clear website data; export backups regularly.
- This is a web app, not an App Store-signed native iOS app.
