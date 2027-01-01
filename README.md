# Barber Bee Kasir — Android project

This project wraps the supplied `Barber Bee Kasir.html` in an Android WebView. It keeps the original interface and JavaScript logic, with browser local storage enabled for app-local records and a file picker for JSON restore.

## Build APK in Android Studio
1. Open this folder (`BarberBeeAndroid`) in Android Studio.
2. Let Gradle sync and install any requested Android SDK platform (API 35).
3. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Alternative: GitHub Actions
Push this project to a GitHub repository, then open **Actions > Build Barber Bee APK > Run workflow**. Download the `Barber-Bee-Kasir-APK` artifact after the workflow succeeds.

## Important notes
- This is a debug APK build setup, not a Play Store-signed release.
- The original HTML starts with sample transactions and expenses. In the app, open **Atur > Hapus data contoh** before entering real business records.
- Data is stored locally on that Android app installation. It is not automatically synchronized to other phones. Use **Download backup JSON** regularly and keep the backup safe.
- The original HTML's CSV/JSON download implementation may behave differently inside WebView; test export on the target phone before relying on it. JSON restore is supported through Android's file picker.
