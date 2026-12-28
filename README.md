# Home Clock

Part of **Android Suite** — a collection of independent, focused Android applications.

A draggable world clock for Android 8.0 and newer. Home Clock uses the phone’s time zone database and time format and works offline.

[Download the existing signed APK](https://github.com/InukaWijerathna/android_Home-Clock/raw/main/downloads/HomeClock.apk) · [Releases](https://github.com/InukaWijerathna/android_Home-Clock/releases)

The source is prepared for v1.1.1. The updated signed APK is not yet published.

1. Search for a country or city and select a time zone.
2. Tap **Show clock**, allow Home Clock to display over other apps, and return to the app.
3. Drag the clock to move it. Tap it to change the time zone or stop the overlay.

The foreground service keeps the clock running while you use other apps. Android may hide overlays on sensitive screens.

## Build

Open the project root in Android Studio with Android SDK 35 and JDK 17. From a terminal, run `./gradlew assembleDebug` (Windows users can run `gradlew.bat assembleDebug`).

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. It uses a different signing key from the downloadable APK. Uninstall the downloaded version before installing a local debug build.
