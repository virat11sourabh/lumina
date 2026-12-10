# Lumina

Private, offline Android gallery with an encrypted Vault. No account, no cloud, no ads, no subscription.

## Download

**[Download Lumina.apk](https://github.com/virat11sourabh/lumina/releases/latest/download/Lumina.apk)**

This link is permanent: it always serves the newest release.

- Android 8.0 (API 26) or newer
- Signed release APK · package `com.sourabh.lumina`
- Size: 3.29 MB
- SHA-256 (v1.0.0): `DDB06BD1FEBC7CD14FF59A91704A07D5814D816F7777C4A3F284752CE501EB00`
- Signing certificate SHA-256: `18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024`

## Install

1. Open the download link on your Android device.
2. Download **Lumina.apk**.
3. Open the file and allow installs from your browser when Android asks.
4. Future versions install over the existing app. Photos, settings, and the Vault stay in place.

## Highlights

- **Modern gallery:** Material 3 interface, date-grouped photos and videos, albums, search, favorites, zoom, and a video player.
- **Encrypted Vault:** AES-256-GCM with keys held in the Android Keystore, PIN + biometrics, recovery code, and auto-lock.
- **Private by design:** no INTERNET permission, no analytics, no account, and no cloud upload.
- **Expandable libraries:** link SD cards, USB drives, or locally synced cloud folders. Lumina imposes no storage quota; capacity is whatever your device or linked storage provides.

## Security notes

- Vault files are encrypted on-device and excluded from Android backup.
- The Vault key never leaves the Android Keystore and is bound to this app installation.
- Uninstalling the app or clearing its data destroys the Vault key.
- Always update with an APK signed by the same key; this project uses one permanent signing key.

## Verify

```
SHA-256: DDB06BD1FEBC7CD14FF59A91704A07D5814D816F7777C4A3F284752CE501EB00
Signing certificate SHA-256: 18a823b10ecdd2f8660f1c2f6d17a1edf9546894845a1ca1b30cd7b64a202024
```

Compare the APK hash with `Get-FileHash Lumina.apk -Algorithm SHA256` (Windows) or `sha256sum Lumina.apk` (Linux/macOS).
