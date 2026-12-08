# AsterWatch v1.2.0

**Android package:** `io.sl4m3d.asterwatch`  
**Target device for first real-world test:** Samsung Galaxy S23  
**Watch target:** Apple Watch Series 6

AsterWatch is an independent Android research/diagnostics app. It has a dark device dashboard, Bluetooth LE discovery, public advertisement diagnostics, GATT connection-state reporting, USB-OTG inventory, and setup-readiness information.

## Important reality check

**AsterWatch does not currently perform Apple Watch system pairing, first-time setup, activation, Apple Account sign-in, or iCloud provisioning.** A Bluetooth scan, an Android Bluetooth bond, or a GATT connection is not the same thing as Apple Watch pairing.

The app does not ask for, store, or transmit Apple Account passwords. It does not bypass Activation Lock or impersonate Apple services. The Apple Watch setup and activation system is proprietary and the experimental research paths are not verified for a Galaxy S23 + Apple Watch Series 6.

## Implemented in this source

- Native Android app using Kotlin and Jetpack Compose.
- Dark dashboard and navigation.
- Bluetooth LE scan with Android-version-aware permission handling.
- Public advertisement inspection and cautious Apple manufacturer-data heuristic.
- Device list with signal strength and scan status.
- GATT connection diagnostics; the app reports Android's actual connection state rather than claiming watchOS pairing.
- USB Host / OTG inventory: attached device names, VID:PID, interface counts, and permission status.
- Setup preflight for Android API level, ABI and USB Host feature.
- In-app explanations of pairing, activation and Apple Account limitations.
- Unit tests for BLE classification helpers.
- GitHub Actions workflow for tests, lint, debug/release APK builds, artifacts, and tag-based GitHub Releases.

## Build locally

Requirements: Android Studio or Android SDK, JDK 17, internet access for Gradle and Maven dependencies.

```bash
./gradlew testDebugUnitTest lint assembleDebug
```

On Windows:

```bat
gradlew.bat testDebugUnitTest lint assembleDebug
```

The bootstrap script downloads the pinned Gradle 8.10.2 distribution on first run. It is not the official Gradle Wrapper JAR; CI installs the same Gradle version using `gradle/actions/setup-gradle`.

Debug APK output:

`app/build/outputs/apk/debug/app-debug.apk`

## GitHub Actions

1. Upload/extract this project into the root of your GitHub repository.
2. Keep `.github/workflows/asterwatch-release.yml` in that exact path.
3. Push to `main` or run **Actions → AsterWatch Android CI and Release** for a test build.
4. Create and push a tag such as `v1.2.0` to publish a GitHub Release containing the APKs and checksums.

## First S23 test

1. Install the **debug APK** from the Actions artifact.
2. Open AsterWatch and grant Bluetooth permissions when prompted.
3. Turn on Bluetooth on the S23 and bring the watch nearby.
4. Start a scan and note whether any device is detected.
5. If an Apple-related advertisement appears, treat it only as a discovery clue, not proof of pairing support.
6. Send the app version, Android version, scan result and any error text. Do not send Apple Account credentials.

## Project structure

- `app/src/main/java/io/sl4m3d/asterwatch/` — app UI and Bluetooth/USB diagnostics
- `app/src/test/` — unit tests
- `assets/` — logo and brand concept
- `.github/workflows/asterwatch-release.yml` — CI and release workflow
- `BUILD_STATUS.md` — current verification status
- `RESEARCH.md` — technical research and boundaries

## Privacy and affiliation

The app requests Bluetooth permissions for BLE discovery and USB permissions only when relevant. It does not require an app backend or account. AsterWatch is independent and is not affiliated with Apple Inc. Apple Watch is a trademark of Apple Inc.
