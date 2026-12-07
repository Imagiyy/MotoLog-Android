# 🏍️ MotoLog Android

Offline-first motorcycle telemetry, GPS ride tracker, garage logbook, and daylight-readable handlebar cockpit application built for gloved hands on Android.

[![Release](https://img.shields.io/github/v/release/Imagiyy/MotoLog-Android?style=for-the-badge&color=15803d)](https://github.com/Imagiyy/MotoLog-Android/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Imagiyy/MotoLog-Android/releases)
[![Storage](https://img.shields.io/badge/Data-100%25%20On--Device-0f766e?style=for-the-badge)](#permissions--privacy)
[![License](https://img.shields.io/badge/License-Freeware-475569?style=for-the-badge)](#license--contact)

![MotoLog Telemetry & KMP Architecture](https://github.com/Imagiyy/MotoLog-Android/releases/download/v2.1.0/motolog-hero.png)

---

## ⚡ Quickstart & Downloads

Download the signed APK from [GitHub Releases](https://github.com/Imagiyy/MotoLog-Android/releases) and open it directly on your Android 8.0+ phone:

| Version | Asset | Size | Notes | Download |
| :--- | :--- | ---: | :--- | :--- |
| **`v2.1.0`** *(Latest)* | `MotoLog.apk` | 41.05 MiB | Sanzo Wada 4-theme redesign, distinct gauge dials, 2s hold-to-stop, open-air GPS fixes, map overlay & privacy updates | [Download v2.1.0](https://github.com/Imagiyy/MotoLog-Android/releases/download/v2.1.0/MotoLog.apk) |
| **`v2.0.0`** | `MotoLog.apk` | 41.21 MiB | Splash screen, custom color studio, MapLibre vector summaries, mileage reset | [Download v2.0.0](https://github.com/Imagiyy/MotoLog-Android/releases/download/v2.0.0/MotoLog.apk) |
| **`v1.0.0`** | `MotoLog.apk` | 20.23 MiB | Initial production release | [Download v1.0.0](https://github.com/Imagiyy/MotoLog-Android/releases/download/v1.0.0/MotoLog.apk) |

> **Upgrading from `v2.0.0`?** `v2.1.0` uses the exact same release signing certificate (`CN=MotoLog`), so it installs directly over `v2.0.0`. Upgrading from `v1.0.0` still requires backing up via **Settings → Data Ownership & Backup** first.

<details>
<summary>🛠️ Installation guide, v2.1.0 changelog, 4 Sanzo Wada themes, and SHA-256 checksums</summary>

### Installation
1. Download `MotoLog.apk` on your Android device.
2. Open the downloaded file and allow **Install unknown apps** if prompted.
3. Grant **Location** and **Notifications** permissions when starting your first ride.

### What's New in `v2.1.0`
- **Sanzo Wada 4-Theme Design System & WCAG AAA Digits:** Replaced high-saturation neon UI with four traditional palettes (*Sumi & Shu*, *Ai & Kincha*, *Matcha*, and daylight *Washi*), two-voice tabular typography (`>= 16sp` mid-ride labels), and speed-alert threshold arc blending.
- **4 Distinct Speedometer Dial Styles:** Unique gauge geometries (`Segmented arc`, `Compass spokes`, `Chronograph dial`, `Woodblock step ticks`) across themes plus unified Sumi & Shu launcher and splash icons.
- **Cockpit & Rider Safety Ergonomics:** 2-second **Hold-to-Stop** ring gesture, tappable active-bike selector even with an empty garage, swipe/pill Moving vs Overall telemetry toggle, and cleaner Live HUD controls.
- **Open-Air GPS Reliability Fixes:** Hardened Fused Location distance accumulation, spike gating, and background signal handling to prevent open-air dropouts and distance undercounting.
- **Map & Privacy Polish:** Fixed MapLibre presentation crash when toggling pan/zoom lock, decluttered Ride Detail map overlays (`Slow to fast` top-left, attribution bottom-right, single fullscreen toggle), and added an offline in-app Privacy Policy screen.

### 4 Sanzo Wada Cockpit Themes
Sumi & Shu (Ink & Vermilion) · Ai & Kincha (Indigo & Gold) · Matcha (Deep Moss Green) · Washi (Warm Daylight Paper)

### Official SHA-256 Checksums
| Release | SHA-256 Digest |
| :--- | :--- |
| `MotoLog.apk` (`v2.1.0`) | `274b60cd7a0de494c4633a3c47e317a6fef06338e1e4eda63c8dcf0719979a23` |
| `MotoLog.apk` (`v2.0.0`) | `4bdbe122e23b539d20006199119f0e30afd6ac1ff938044f0d2c145098ad314e` |
| `MotoLog.apk` (`v1.0.0`) | `a18cfdd817898a08f61e8321f5242fff13a5b3d0571833200ecae23690e6542e` |

</details>

---

## ✨ Key Features

- **Glanceable Glove-Friendly UI:** WCAG AAA telemetry digits, mixed-case calm labels (`>= 16sp` mid-ride), subtle tonal surfaces, and large (`>= 56dp`) touch targets built for handlebar mounts.
- **Smart GPS Filtering & Auto-Pause:** Suppresses stationary drift and GPS spikes, handles signal gaps safely, pauses at stops, and records reliably under lock screen.
- **Garage, Fuel & Maintenance Logs:** Track multiple motorcycles, fuel economy cycles, barometric elevation, and GPX/CSV/ZIP exports.
- **Turn-by-Turn Navigation:** Supports OSRM/Photon or GraphHopper routing with Bluetooth helmet TTS voice prompts.

---

## 🛡️ Permissions & Privacy

- **Used only while riding:** Fine/Coarse Location, Foreground Location Service, and live notification controls. Never requests background location.
- **Never collected:** Zero background covert location tracking, zero analytics SDKs, and zero cloud accounts.
- **Full Policy:** Read the complete policy in [PRIVACY_POLICY.md](PRIVACY_POLICY.md) or directly inside **Settings → About & Compliance → Privacy Policy** in the app.
- **Release-Only Repository:** This public repository publishes compiled Android releases and user documentation only.

---

## 📄 License & Contact

**Freeware — All Rights Reserved © 2026 [Imagiyy](https://github.com/Imagiyy).**

- **Issues & Feedback:** Open an issue in [Imagiyy/MotoLog-Android/issues](https://github.com/Imagiyy/MotoLog-Android/issues)
- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)
