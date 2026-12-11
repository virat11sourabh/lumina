# Lumina

**Developed by Sourabh ❤️**

Private, offline Android gallery with an encrypted Vault. No cloud account required, no cloud upload, no ads, no subscription.

## Download

**[Download Lumina.apk](https://github.com/virat11sourabh/lumina/releases/latest/download/Lumina.apk)**

This link is permanent: it always serves the newest release.

- **Current version:** 1.2.0
- Android 8.0 (API 26) or newer
- Signed release APK · package `com.sourabh.lumina`
- Size: 3.3 MB
- SHA-256 (1.2.0): `97BE0B29D8C32E8FB2CB6A972CF77F746AF24848FBBE05C55E961FBC07922F04`
- Signing certificate SHA-256: `18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024`

## Install

1. Open the download link on your Android device.
2. Download **Lumina.apk**.
3. Open the file and allow installs from your browser when Android asks.
4. Future versions install over the existing app. Photos, settings, and the Vault stay in place.

## What's new in 1.2.0

- **In-app updates:** open **Settings → App updates**, tap **Check**, download the new release, and install it without leaving Lumina.
- Downloads are verified against the SHA-256 in the release notes and must be signed with the same key before Android's installer opens.
- Update checks happen only when you tap **Check**. There are no background pings.
- Includes 1.1.0: the **"Developed by Sourabh ❤️"** credit and the optional local Gmail / mobile sign-in.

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
SHA-256: 97BE0B29D8C32E8FB2CB6A972CF77F746AF24848FBBE05C55E961FBC07922F04
Signing certificate SHA-256: 18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024
```

Compare the APK hash with `Get-FileHash Lumina.apk -Algorithm SHA256` (Windows) or `sha256sum Lumina.apk` (Linux/macOS).
