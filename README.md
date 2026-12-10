# Lumina

**Developed by Sourabh ❤️**

Private, offline Android gallery with an encrypted Vault. No cloud account required, no cloud upload, no ads, no subscription.

## Download

**[Download Lumina.apk](https://github.com/virat11sourabh/lumina/releases/latest/download/Lumina.apk)**

This link is permanent: it always serves the newest release.

- **Current version:** 1.1.0
- Android 8.0 (API 26) or newer
- Signed release APK · package `com.sourabh.lumina`
- Size: 3.3 MB
- SHA-256 (1.1.0): `FF55C2511938E750D5D97B47574495AD0AD0067D407411245078A94CA28144B9`
- Signing certificate SHA-256: `18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024`

## Install

1. Open the download link on your Android device.
2. Download **Lumina.apk**.
3. Open the file and allow installs from your browser when Android asks.
4. Future versions install over the existing app. Photos, settings, and the Vault stay in place.

## What's new in 1.1.0

- Added **"Developed by Sourabh ❤️"** credit across onboarding, Settings, and the profile screen.
- Added an optional **local sign-in** screen with Gmail and mobile number options.

## Highlights

- **Modern gallery:** Material 3 interface, date-grouped photos and videos, albums, search, favorites, zoom, and a video player.
- **Encrypted Vault:** AES-256-GCM with keys held in the Android Keystore, PIN + biometrics, recovery code, and auto-lock.
- **Optional local profile:** sign in with a Gmail address or mobile number. It is stored only on this device, is not verified, and nothing is sent anywhere.
- **Private by design:** no INTERNET permission, no analytics, no cloud account, and no cloud upload.
- **Expandable libraries:** link SD cards, USB drives, or locally synced cloud folders. Lumina imposes no storage quota; capacity is whatever your device or linked storage provides.

## Security notes

- Vault files are encrypted on-device and excluded from Android backup.
- The Vault key never leaves the Android Keystore and is bound to this app installation.
- Uninstalling the app or clearing its data destroys the Vault key.
- Always update with an APK signed by the same key; this project uses one permanent signing key.
- The optional Gmail/mobile profile is **not authentication**. Lumina has no INTERNET permission, so it cannot contact Google or send an SMS. The profile is local metadata only and can be removed with Sign out.

## Verify

```
SHA-256: FF55C2511938E750D5D97B47574495AD0AD0067D407411245078A94CA28144B9
Signing certificate SHA-256: 18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024
```

Compare the APK hash with `Get-FileHash Lumina.apk -Algorithm SHA256` (Windows) or `sha256sum Lumina.apk` (Linux/macOS).
