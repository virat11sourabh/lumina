# Lumina

**Developed by Sourabh ❤️**

Private, offline Android gallery with an encrypted Vault. No cloud account required, no cloud upload, no ads, no subscription.

## Download

**[Download Lumina.apk](https://github.com/virat11sourabh/lumina/releases/latest/download/Lumina.apk)**

This link is permanent: it always serves the newest release.

- **Current version:** 1.2.1
- Android 8.0 (API 26) or newer
- Signed release APK · package `com.sourabh.lumina`
- Size: 3.3 MB
- SHA-256 (1.2.1): `F2C4C51FD0D78422DD82D846243002422578EA4D9B95DB171E7029879006D38A`
- Signing certificate SHA-256: `18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024`

## Install

1. Open the download link on your Android device.
2. Download **Lumina.apk**.
3. Open the file and allow installs from your browser when Android asks.
4. Future versions install over the existing app. Photos, settings, and the Vault stay in place.

## What's new in 1.2.1

- **PIN entry now matches your PIN.** A 4-digit PIN shows 4 dots and unlocks after 4 digits; a 6-digit PIN shows 6 and unlocks after 6.
- Creating or changing a PIN now lets you choose **4 digits** or **6 digits** up front, and only accepts that many.
- Existing PINs keep working; Lumina remembers the length after the first unlock.
- Includes 1.2.0's **in-app updates** (Settings → App updates → Check) and 1.1.0's **"Developed by Sourabh ❤️"** credit and optional local Gmail / mobile sign-in.

## Highlights

- **Modern gallery:** Material 3 interface, date-grouped photos and videos, albums, search, favorites, zoom, and a video player.
- **Encrypted Vault:** AES-256-GCM with keys held in the Android Keystore, PIN + biometrics, recovery code, and auto-lock.
- **Optional local profile:** sign in with a Gmail address or mobile number. It is stored only on this device, is not verified, and nothing is sent anywhere.
- **Private by design:** your photos and videos are never uploaded. The only network request is an update check you start — no analytics, no cloud account, no cloud upload.
- **Expandable libraries:** link SD cards, USB drives, or locally synced cloud folders. Lumina imposes no storage quota; capacity is whatever your device or linked storage provides.

## Security notes

- Vault files are encrypted on-device and excluded from Android backup.
- The Vault key never leaves the Android Keystore and is bound to this app installation.
- Uninstalling the app or clearing its data destroys the Vault key.
- Always update with an APK signed by the same key; this project uses one permanent signing key.
- The updater checks the download's SHA-256 and signing certificate before opening Android's installer.
- The optional Gmail/mobile profile is **not authentication**. It cannot contact Google or send an SMS. The profile is local metadata only and can be removed with Sign out.

## Verify

```
SHA-256: F2C4C51FD0D78422DD82D846243002422578EA4D9B95DB171E7029879006D38A
Signing certificate SHA-256: 18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024
```

Compare the APK hash with `Get-FileHash Lumina.apk -Algorithm SHA256` (Windows) or `sha256sum Lumina.apk` (Linux/macOS).
