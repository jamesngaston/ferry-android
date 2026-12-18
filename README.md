# Ferry for Android

Standalone Android client for **Ferry** (the local-network file transfer protocol from [rustyfiles](https://github.com/gelenmedya/rustyfiles)). Transfer files between Windows, macOS, and Android on the same Wi-Fi without a full file manager.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/nearby-devices.jpg" width="200" alt="Nearby devices and speed test"><br><sub>Nearby Devices & Speed Test</sub></td>
    <td align="center"><img src="docs/screenshots/transfers.jpg" width="200" alt="Active and completed transfers"><br><sub>Transfers (Mac & Windows)</sub></td>
    <td align="center"><img src="docs/screenshots/settings.jpg" width="200" alt="Ferry Settings"><br><sub>Settings & Received Folder</sub></td>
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
- **Background service:** Foreground service with a `MulticastLock` and a **Stop** button on the notification.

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

## Contributing & Security

- See [CONTRIBUTING.md](CONTRIBUTING.md) for build, test, and pull request guidelines.
- See [SECURITY.md](SECURITY.md) for reporting security issues privately.

## License

MIT — see [LICENSE](LICENSE).
