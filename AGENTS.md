# For AI coding agents working on Ferry for Android

See [CONTRIBUTING.md](CONTRIBUTING.md) for the human guide.

## Repository layout

- `crates/rf-android/`: Thin UniFFI (`0.32`) bridge exposing `rf-nearby` to Kotlin. `rf-nearby` is pulled from `https://github.com/gelenmedya/rustyfiles` via `Cargo.toml` (pinned `rev`).
- `android/`: Kotlin + Jetpack Compose (Material 3) Android app (`minSdk 26`, `targetSdk 35`, `arm64-v8a`).
- `scripts/build-rust.cmd` / `scripts/build-rust.sh`: Cross-compiles `librf_android.so` for Android ABIs and generates UniFFI Kotlin bindings into `android/app/src/main/java/uniffi/`.

## Rules

- **Keep it Ferry-only:** This app is intentionally a focused Ferry transfer client, not a general-purpose file manager.
- **Do not commit generated or local files:** `crates/rf-android/target/`, `android/.gradle/`, `android/build/`, `android/app/build/`, `android/local.properties`, `android/app/src/main/jniLibs/`, and `android/app/src/main/java/uniffi/` are gitignored.
- **Keep the UI thread non-blocking:** File staging, `MediaStore`/SAF exports, and Ferry network calls (`send`, `pair`, `forget`, `measureSpeed`) run off the main thread.
- **Commit titles:** Short, plain English, under 72 characters, describing what changed for the user.

## Building and testing

```powershell
cargo test --manifest-path crates/rf-android/Cargo.toml
scripts\build-apk.cmd
```
