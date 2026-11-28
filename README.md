# Android Lite

[![Release](https://img.shields.io/github/v/release/adeltalaat1/android-lite?label=Download&color=1877F2)](https://github.com/adeltalaat1/android-lite/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)](#requirements)
[![Android](https://img.shields.io/badge/Android-9.0%20Pie%20(low__ram)-3DDC84)](#features)
[![Root](https://img.shields.io/badge/Root-su%20%2B%20adb%20root-E53935)](#root--data-access)

A portable, ultra-lightweight **Android 9 (`low_ram`)** environment built on **QEMU 11.1.0 (`WHPX`)** and **scrcpy 5.0.1**, stripped of Google Play bloatware and tuned exclusively for running **Facebook Lite** with full **Root (`su` / `adb root`)** access and zero background services when closed.

---

## Features

- **100% Portable & Self-Contained:** No Windows emulator installers, background services, ads, or registry entries (`~1.14 GB` extracted).
- **Zero Idle Footprint:** Closing the phone window shuts Android down cleanly (`0 MB` RAM, `0%` CPU).
- **Low Resource Usage:** Configured with `-m 640M`, `-smp 1`, and `ro.config.low_ram=true` (`~712 MB` host RAM, `~1.5%` idle CPU, `0%` QEMU GPU via `-display none`).
- **True Portrait Phone Window:** Mirrors cleanly through `scrcpy` (`540x960`) with native `Ctrl+V` clipboard pasting.
- **Instant Auto-Launch:** Automatically opens **Facebook Lite (`v471`, `arm64-v8a`)** via `Arm-NativeBridge 9.0` right when boot completes.
- **Ready-to-Use Root Access:** Includes `su` and `adb root` on isolated port `127.0.0.1:25555` for direct access to `/data/data/com.facebook.lite`.
- **Clean Snapshot Included:** Built-in `clean_fb_lite` QCOW2 snapshot with pre-compiled `.odex` for instant resets.

---

## Download

Download the complete portable archive **`android_lite.7z`** from the [**Latest Release**](https://github.com/adeltalaat1/android-lite/releases/latest).

| Property | Value |
| :--- | :--- |
| **Archive** | `android_lite.7z` |
| **Compressed Size** | `910.58 MB` (`954,813,447` bytes) |
| **Extracted Size** | `~1.14 GB` |
| **SHA-256** | `42F308D36E8BABEE2FD70563415B791DB8196A77885107BEF46339CA8113E62D` |

---

## Requirements

- **OS:** Windows 10 or Windows 11 (`64-bit`)
- **Virtualization:** Hardware virtualization (`VT-x` / `AMD-V`) and **Windows Hypervisor Platform (`WHPX`)** enabled in Windows Features
- **Archive Tool:** [7-Zip](https://www.7-zip.org/) (recommended for extracting `.7z`)

---

## Quick Start

1. Download `android_lite.7z` from the [Releases](https://github.com/adeltalaat1/android-lite/releases/latest) page and extract it anywhere (e.g., `D:\android_lite`).
2. Double-click **`1_Open_Facebook_Lite.bat`**.
3. Wait a few seconds for boot — the portrait phone window opens directly on **Facebook Lite**.
4. Close the window when finished to automatically power off Android cleanly.

---

## Included Launcher Scripts

All shortcuts route through `android_ctl.ps1` using the bundled `scrcpy\adb.exe` on `127.0.0.1:25555` (isolated from physical USB Android devices):

| Script | Purpose |
| :--- | :--- |
| `1_Open_Facebook_Lite.bat` | Starts QEMU headlessly, launches Facebook Lite, opens `scrcpy` portrait window, and auto-stops VM on close. |
| `2_Root_Shell.bat` | Opens an interactive `adb root` shell directly inside `/data/data/com.facebook.lite`. |
| `3_Pull_FB_Data.bat` | Pulls `/data/data/com.facebook.lite` into `fb_data_backup\<timestamp>\` and opens Explorer. |
| `4_Stop_Android.bat` | Gracefully syncs and shuts down any running Android Lite QEMU instance. |
| `5_Reset_Clean_State.bat` | Restores the `clean_fb_lite` QCOW2 snapshot back to the fresh compiled state. |
| `6_Paste_Clipboard.bat` | Fallback helper to inject Windows clipboard text via `adb shell input text`. |

---

## Root & Data Access

- **Inside Android:** Built-in `su` binary (`/system/xbin/su`).
- **From Windows (`ADB`):** Connect via `scrcpy\adb.exe -s 127.0.0.1:25555 root` for direct pull/push on `/data/data/com.facebook.lite`.

---

## Architecture Stack

| Component | Details |
| :--- | :--- |
| **Hypervisor** | Portable `QEMU 11.1.0` (`WHPX`, `-cpu qemu64`, `1` vCPU, `640 MB` RAM) |
| **OS** | Debloated `Android-x86 9.0-r2` (`64-bit`, `ro.config.low_ram=true`, no GApps) |
| **ARM Translation** | `Arm-NativeBridge 9.0` (`libhoudini` for `arm64-v8a` & `armeabi-v7a`) |
| **Display** | Headless `VESA VGA` (`800x600`, `HWACCEL=0`) mirrored via `scrcpy 5.0.1` (`540x960`) |
| **Storage** | Compressed `qcow2` image (`android.qcow2`) with `clean_fb_lite` snapshot |
