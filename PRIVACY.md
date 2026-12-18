# Privacy Policy

Ferry for Android has no telemetry, no analytics, no crash reporting, and no accounts. It does not collect, store, or send any information about you or your files to any external server.

## Network Activity

Ferry only communicates on your local network (Wi-Fi / LAN) when you use it:

| Activity | When | What is sent | How to turn it off |
|---|---|---|---|
| **mDNS discovery** (`_rustyfiles._udp.local.`) | While Receive Visibility is **Trusted** or **Everyone** | Your configured device name, OS (`android`), device ID, and link speed estimate | Set Receive Visibility to **Off** or tap **Stop** on the notification |
| **File transfers & pairing** (QUIC + TLS 1.3) | When you pair, measure speed, or send/receive files | Direct encrypted traffic between your Android device and the selected peer | Decline offers, or set Receive Visibility to **Off** |

## Local Storage & Permissions

- **App-private storage (`filesDir` / `cacheDir`):** Stores your generated TLS identity, trusted peers list, and temporary staged files during a transfer (cleaned up when the transfer finishes).
- **Received files:** Saved to `Downloads/Ferry` via `MediaStore`, or to the folder you select via Android's Storage Access Framework.
- **Permissions:** Only network/Wi-Fi multicast (`INTERNET`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`), foreground service (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`), and notifications (`POST_NOTIFICATIONS`) are requested.
