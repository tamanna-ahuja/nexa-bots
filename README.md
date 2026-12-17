# Nexa Bots — Android app by STNexa AI

The game is `app/src/main/assets/index.html`, shown full screen in a WebView. It works offline.

## Build the APK
1. Open this folder in Android Studio (File → Open), and wait for Gradle sync to finish.
2. Run **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
3. The APK is at `app/build/outputs/apk/debug/app-debug.apk`. Copy it to your phone and install it.

From a terminal you can run `./gradlew assembleDebug` instead.

## For the Play Store
Use **Build → Generate Signed App Bundle / APK**, choose *Android App Bundle*, create a keystore (keep it safe, you need it for every update), and upload the `.aab` to Google Play Console.

Package name: `com.stnexaai.nexabots`. To change the game, edit `index.html` and rebuild. Raise `versionCode` in `app/build.gradle.kts` for each Play Store update.
