# Triple Trouble Android app

This is an Android Studio project for the Triple Trouble dice game. The game runs locally inside the app; it does not need an internet connection after installation.

## Build an APK using GitHub Actions (no Android Studio needed)

1. Sign in to GitHub and create a new **public** repository named `triple-trouble`.
2. Upload the contents of this project folder to the repository (the `.github` folder must be included).
3. Open the repository's **Actions** tab and select **Build Triple Trouble APK**.
4. Press **Run workflow** (or wait for the first push build to finish).
5. Open the completed workflow run. Under **Artifacts**, download `Triple-Trouble-APK`.
6. Extract the downloaded ZIP. It contains `app-debug.apk`.
7. Open the APK on your Android phone and allow installation from that source if Android asks.

The debug APK is suitable for installing and testing on your own Android device. A Play Store release would need a separately signed release build.

## Build locally

Open this folder in Android Studio and build the `app` debug variant, or run `gradle assembleDebug` with JDK 17 and Android SDK 35 installed.
