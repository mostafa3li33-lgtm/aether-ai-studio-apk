# Aether AI Studio — Android TWA APK Project

This directory contains a complete Android Trusted Web Activity (TWA) Gradle project targeting:
- **App URL:** https://ais-dev-p7biqptiibyqz4yiwhty3n-680214458080.europe-west3.run.app
- **Package ID:** `com.aetherstudio.twa`

## Build an APK locally
```bash
cd android
./gradlew assembleDebug
# Output: android/app/build/outputs/apk/debug/app-debug.apk
```

## Automated Cloud APK Build (GitHub Actions)
Push this repository to GitHub (or click **Push APK Builder to GitHub** in Aether Studio).
The included workflow `.github/workflows/build-android-apk.yml` compiles `app-debug.apk` and `app-release-unsigned.apk` on Ubuntu with JDK 17 + Android SDK 35 and attaches the downloadable `.apk` directly to the GitHub Actions run!

## Full-Screen Verification (Optional)
To hide the Chrome address bar inside the TWA, add your signing keystore's SHA-256 fingerprint to `ANDROID_SHA256_CERT` in AI Studio **Settings > Secrets** so `https://ais-dev-p7biqptiibyqz4yiwhty3n-680214458080.europe-west3.run.app/.well-known/assetlinks.json` verifies your APK.
