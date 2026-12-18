<h1 align="center">Ferry for Android</h1>

<p align="center">
  <b>Fast, encrypted local-network file transfers between Windows, macOS, and Android.</b><br>
  Standalone Android client for the <b>Ferry</b> protocol from <a href="https://github.com/gelenmedya/rustyfiles">rustyfiles</a> — no full file manager, no account, no cloud.
</p>

<p align="center">
  <a href="https://github.com/jamesngaston/ferry-android/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/jamesngaston/ferry-android?label=release&labelColor=232326&color=38bdf8"></a>
  <a href="#requirements"><img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B_(arm64_%7C_armv7_%7C_x86__64)-3d3d44?labelColor=232326"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-3d3d44?labelColor=232326"></a>
</p>

<p align="center">
  <a href="https://github.com/jamesngaston/ferry-android/releases/latest/download/ferry-android.apk"><img alt="Download APK for Android" src="https://img.shields.io/badge/Download_APK-3DDC84?style=for-the-badge&logo=android&logoColor=black"></a>
  <a href="https://github.com/jamesngaston/ferry-android/releases"><img alt="All Releases" src="https://img.shields.io/badge/All_Releases-232326?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/nearby-devices.jpg" width="200" alt="Nearby devices and speed test"><br><sub>Nearby Devices &amp; Speed Test</sub></td>
    <td align="center"><img src="docs/screenshots/transfers.jpg" width="200" alt="Active and completed transfers"><br><sub>Transfers (Mac &amp; Windows)</sub></td>
    <td align="center"><img src="docs/screenshots/settings.jpg" width="200" alt="Ferry Settings"><br><sub>Settings &amp; Received Folder</sub></td>
    <td align="center"><img src="docs/screenshots/share-sheet.jpg" width="200" alt="Android Share Sheet"><br><sub>Android Share Sheet</sub></td>
  </tr>
</table>

## Features

- **Automatic discovery & encrypted transfer:** mDNS (`_rustyfiles._udp.local.`) and QUIC + TLS 1.3 via `rf-nearby` (protocol v1).
- **6-digit TLS pairing:** Pair devices once to trust them, with optional auto-accept from trusted devices.
- **Send from anywhere:** Use **Send Files** (opens the system chooser so third-party file managers like MiXplorer appear) or share directly from any app via the Android Share Sheet.
- **Send to IP fallback:** Connect directly by `IP:Port` when multicast/mDNS is blocked on a network.
- **Speed test:** Measure upload/download throughput and round-trip time to a peer.
- **Configurable save location:** Received files default to `Downloads/Ferry` via `MediaStore`, or you can pick any folder in Settings.
- **Background service:** Foreground service with a `MulticastLock` and an **Exit** button on the notification.

## Requirements

- Android 8.0 (API 26) or newer (`arm64-v8a`, `armeabi-v7a`, `x86_64`)
- [rustyfiles](https://github.com/gelenmedya/rustyfiles) running on your Windows PC or Mac on the same local network

## Building from source

Prerequisites: Rust (`rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android`), Android SDK & NDK, JDK 17, and Gradle 8.14.

1. Build the Rust native libraries (`arm64-v8a`, `armeabi-v7a`, `x86_64`) and generate UniFFI Kotlin bindings:
   - Windows:
     ```cmd
     scripts\build-rust.cmd
     ```
   - Linux / macOS:
     ```bash
     ./scripts/build-rust.sh
     ```
2. Run the Rust bridge tests:
   - Windows:
     ```cmd
     scripts\test-rust.cmd
     ```
   - Linux / macOS:
     ```bash
     ./scripts/test-rust.sh
     ```
3. Build the APK (`debug` by default, or pass `release`):
   - Windows:
     ```cmd
     scripts\build-apk.cmd
     ```
   - Linux / macOS:
     ```bash
     ./scripts/build-apk.sh
     ```

## Docs

- [CONTRIBUTING.md](CONTRIBUTING.md) — build, test, and pull request guidelines
- [SECURITY.md](SECURITY.md) — reporting security issues privately
- [PRIVACY.md](PRIVACY.md) — local-network activity and permissions

## License

MIT — see [LICENSE](LICENSE).
