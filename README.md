# Lumina

**Developed by Sourabh ❤️**

Private, offline Android gallery with a modern **Aurora** design, on-device AI shortcuts, an offline Places map, and an encrypted Vault. No cloud account required, no cloud upload, no ads, no subscription.

## Download

**[Download Lumina.apk](https://github.com/virat11sourabh/lumina/releases/latest/download/Lumina.apk)**

This link is permanent: it always serves the newest release.

- **Current version:** 1.2.2
- Android 8.0 (API 26) or newer
- Signed release APK · package `com.sourabh.lumina`
- Size: 3.5 MB
- SHA-256 (1.2.2): `69D415E07F10E62AAFA33EF72B8F81CF440FB77DF3B02BAB5CA1E291FDD02815`
- Signing certificate SHA-256: `18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024`

## Install

1. Open the download link on your Android device.
2. Download **Lumina.apk**.
3. Open the file and allow installs from your browser when Android asks.
4. Future versions install over the existing app. Photos, settings, and the Vault stay in place.

## What's new in 1.2.2

- **Brand-new Aurora look:** deep cosmic dark and pearl light themes, Sora typography, animated aurora background, colour-rich glass cards and gradient buttons, and a floating five-tab dock (Photos, Albums, Places, Vault, Settings).
- **On-device AI shortcuts:** Best picks, On this day, Screenshots, Top videos, and Places map — all computed on your phone, with no server involved.
- **New Places map:** geotagged photos appear as pins on a bundled offline world map with city names. Tap "Find me" to sort places by distance; tap "Allow photo GPS" once so Android shares the GPS tags already inside your photos.
- **Smarter search:** quick suggestion chips and keywords like video, screenshot, favorite, located, and year or month.
- Includes all 1.2.1 PIN-length fixes and 1.2.0 in-app updates (Settings → App updates → Check).

## Highlights

- **Modern gallery:** Aurora design in cosmic dark or pearl light, date-grouped photos and videos, albums, smart search, favorites, zoom, and a video player.
- **On-device AI shortcuts:** Best picks, On this day, Screenshots, Top videos, and Places map keep your library organized without any cloud processing.
- **Places without the cloud:** photo GPS tags are read only on your device and matched against an offline map and city list bundled in the app. "Find me" uses approximate location only when you tap it, keeps it in memory for that session, and never stores or sends it.
- **Encrypted Vault:** AES-256-GCM with keys held in the Android Keystore, PIN + biometrics, recovery code, and auto-lock.
- **Optional local profile:** sign in with a Gmail address or mobile number. It is stored only on this device, is not verified, and nothing is sent anywhere.
- **Private by design:** your photos and videos are never uploaded. The only network request is an update check you start — no map downloads, no geocoding requests, no analytics, no cloud account, no cloud upload.
- **Expandable libraries:** link SD cards, USB drives, or locally synced cloud folders. Lumina imposes no storage quota; capacity is whatever your device or linked storage provides.

## Security notes

- Vault files are encrypted on-device and excluded from Android backup.
- The Vault key never leaves the Android Keystore and is bound to this app installation.
- Uninstalling the app or clearing its data destroys the Vault key.
- Always update with an APK signed by the same key; this project uses one permanent signing key.
- The updater checks the download's SHA-256 and signing certificate before opening Android's installer.
- The optional Gmail/mobile profile is **not authentication**. It cannot contact Google or send an SMS. The profile is local metadata only and can be removed with Sign out.
- Places reads photo GPS tags on-device after you tap "Allow photo GPS". "Find me" uses approximate location only while you use it, keeps it in memory for the session, and never saves or transmits it.
- The offline world map shape data and city list are bundled with the APK; Places makes no map or geocoding network requests.

## Verify

```
SHA-256: 69D415E07F10E62AAFA33EF72B8F81CF440FB77DF3B02BAB5CA1E291FDD02815
Signing certificate SHA-256: 18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024
```

Compare the APK hash with `Get-FileHash Lumina.apk -Algorithm SHA256` (Windows) or `sha256sum Lumina.apk` (Linux/macOS).
