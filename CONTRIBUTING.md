# Contributing to Ferry for Android

Thanks for helping out!

## Building & Testing

You need:
- [Rust](https://rustup.rs) (stable) with the Android targets:
  `rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android`
- Android SDK (API 35) and NDK
- JDK 17 and Gradle 8.14

Run the Rust bridge tests:
```powershell
scripts\test-rust.cmd       # Windows
./scripts/test-rust.sh      # Linux / macOS
```

Build the native libraries (`librf_android.so` for `arm64-v8a`, `armeabi-v7a`, and `x86_64`), regenerate UniFFI Kotlin bindings, and assemble the APK:
```powershell
scripts\build-apk.cmd       # Windows
./scripts/build-apk.sh      # Linux / macOS
```

## Pull Requests

- **One change per pull request.** Small, focused PRs are easiest to review and merge.
- **Test on a real device** when possible and include screenshots or a short GIF for UI changes. Note your Android version and which peers (Windows / macOS) you tested against, as well as anything you did not test.
- **Keep generated/build artifacts out:** Do not commit `android/app/src/main/jniLibs/`, `android/app/src/main/java/uniffi/`, `android/local.properties`, or `target/` / `build/` folders.
- **Commit titles:** Short, plain English, under 72 characters.

## License

Ferry for Android is MIT licensed. By submitting a pull request, you agree that your contribution is licensed under [LICENSE](LICENSE).
