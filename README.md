# Home Clock

A draggable world clock for Android 8.0 and newer. Home Clock uses the phone’s time zone database and time format and works offline.

[Latest release](https://github.com/InukaWijerathna/Home-Clock-App/releases/latest) · [Release history](https://github.com/InukaWijerathna/Home-Clock-App/releases)

Release v1.1.1 lists `HomeClock-v1.1.1.apk` and `SHA256SUMS.txt`.

1. Search for a country or city and select a time zone.
2. Tap **Show clock**, allow Home Clock to display over other apps, and return to the app.
3. Drag the clock to move it. Tap it to change the time zone or stop the overlay.

The foreground service keeps the clock running while you use other apps. Android may hide overlays on sensitive screens.

## Build

Open the project root in Android Studio with Android SDK 35 and JDK 17. From a terminal, run `./gradlew assembleDebug` (Windows users can run `gradlew.bat assembleDebug`).

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. It uses a different signing key from the downloadable APK. Uninstall the downloaded version before installing a local debug build.

## Copyright and source availability

Copyright © 2027 Inuka Wijerathna. All rights reserved to the original work.

Source code is provided for reference. No open-source license is granted. Third-party components remain subject to their respective licenses.
