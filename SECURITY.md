# Security Policy

## Reporting a Vulnerability

Please report security issues **privately** rather than in a public GitHub issue (using GitHub's private security advisories for this repository).

Include:
- What an attacker on the local network (or via a crafted file/URI) can do
- Which version or commit you tested
- Steps or a proof of concept to reproduce the issue

## Scope

- **In scope:** The Android app (`android/`) and its UniFFI bridge (`crates/rf-android/`), including foreground service handling, Storage Access Framework / `MediaStore` file writes, and Share Sheet URI staging.
- **Upstream `rf-nearby` protocol:** Vulnerabilities in the underlying Ferry QUIC/mDNS/TLS protocol (`rf-nearby`) should be reported privately to [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles/security/advisories/new).
