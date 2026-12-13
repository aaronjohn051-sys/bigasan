# Bigasan POS (Rice Store) — offline Android app

Offline-first POS built with plain HTML/JS + Capacitor. Data lives in IndexedDB on the device.

## Get the APK (no Android Studio)
1. Create a GitHub repo and push this folder (`git init && git add . && git commit -m "init" && git push`).
2. Open the **Actions** tab → **Build Android APK** (runs on every push, or click *Run workflow*).
3. When it finishes, open the run and download the **bigasan-pos-apk** artifact (a zip containing `app-debug.apk`).
4. Copy the APK to your phone and install it (allow "install unknown apps").

## Notes
- Excel / JSON backups open the Android share sheet so you can save to Drive, Files, or send via Messenger/Gmail.
- SheetJS 0.18.5 is bundled in `www/lib/` so Excel export works with no internet.
- To test in a browser: open `www/index.html` (or run `npx serve www`).
