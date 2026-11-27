ATTENDANCEGUARD - WEBSITE + ANDROID PROJECT

WHAT IS INCLUDED
- www/index.html: your existing AttendanceGuard website prototype
- www/manifest.webmanifest + www/sw.js: PWA install/offline shell support
- capacitor.config.json + package.json: Capacitor Android wrapper setup

1) TEST THE WEBSITE/PWA
PWA installation requires HTTPS hosting (or localhost). Upload the contents of the www folder to an HTTPS static host. Open the site in Chrome on Android, then use Chrome menu > Install app (or Add to Home screen, depending on Chrome version).

2) BUILD THE ANDROID APK
Requirements: a computer with Node.js LTS, Android Studio, and Android SDK.
- Extract this project folder.
- Open a terminal in this folder and run: npm install
- Run: npx cap add android
- Run: npx cap sync android
- Run: npx cap open android
- In Android Studio, wait for Gradle sync. Use Build > Build Bundle(s) / APK(s) > Build APK(s).
- Android Studio will show the generated APK location.

IMPORTANT LIMITATIONS / SECURITY
This is a prototype packaging starter, not a production department deployment. The current HTML stores its data and demo session in browser localStorage. That means data is local to a browser/device and is not centrally synchronized or secure authentication. Do not enter real student personal data or deploy for official attendance yet. For a real CSE department rollout, add a secure backend, central database, server-side role permissions, proper login, HTTPS, backups, and audit logs. The chatbot and live backend are not implemented in this package yet.
