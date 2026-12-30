[![English](https://img.shields.io/badge/Language-English-blue)](README.md) [![中文](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-red)](README.zh-CN.md) 

# Device Mask

Device Mask is an LSPosed module that changes what selected apps see as your device identity — model, brand, manufacturer, fingerprint, Android ID, IMEI, EID, SIM/eSIM, country, timezone and more. Pick from 1,177 real device models or enter custom values, and each target app sees the chosen identity while your real device stays untouched.

## Preview

| Home | Device | eSIM | Settings |
|---|---|---|---|
| ![Home](https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/01-main.jpg) | ![Device](https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/03-device-ids.jpg) | ![eSIM](https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/05-sim1.jpg) | ![Settings](https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/02-privacy.jpg) |

## Features

- **Device identity** — model, brand, manufacturer, device, product, board, hardware, build fingerprint, Android version, SDK, security patch and more, from 1,177 device models across 21 brands and 44 countries, or fully custom values
- **Identifiers** — Android ID, IMEI, MEID, serial, GAID, GSF ID, Widevine ID and vendor IDs (OAID/VAID/AAID, Samsung, Huawei, Xiaomi and others)
- **eSIM / SIM** — enable **Enable eSIM support** to show a selected operator profile (operator, country, ICCID, IMSI, EID, MCC/MNC, roaming, SIM state) with a ready-to-scan activation QR code, or keep your real eSIM identity
- **Location & time** — timezone, locale, country, GPS coordinates, Wi-Fi, Bluetooth and cell info
- **Hardware** — CPU/SoC, GPU, RAM, storage, display, battery, sensors and cameras
- **Per-app profiles** — a different identity for each target app, with randomize, import/export and backup
- **Diagnose** — checks LSPosed scope, hook status, target apps and identifier leaks
- **Safety & tools** — PIN lock with fingerprint unlock, hide app icon, QR tools

## How to use

1. Install the APK and enable **Device Mask** in LSPosed / Vector.
2. In LSPosed, tick the target apps you want masked in the module scope.
3. Open Device Mask, choose a device profile and a country / operator.
4. Force-stop and reopen the target app — it now sees the masked identity.

## Download

- LSPosed Store: search **Device Mask** in LSPosed, or get the latest release from this repository's Releases.
- Source & releases: https://github.com/SnzLabs/device-mask/releases

## Requirements

- Android 8.1+
- LSPosed / Vector with libxposed API 101+

## Package

`io.github.snzlabs.devicemask`

Current version: **1.0.46** (versionCode 87)

## What's new in v1.0.46

**Fix for Android 17 and 18 beta. Fully tested and working.**

- Android 17 support: device details (device name, brand, manufacturer, hardware, board, product, display ID) and fingerprint now apply correctly again in target apps on Android 17
- Target app count corrected: Home, messages and Diagnose now show the true number of ticked apps from LSPosed scope
- Scope approval handling corrected: apps already ticked in LSPosed scope no longer ask for approval again; approval is only requested for new apps
- Improved device detail spoofing coverage, including system property reads
- Smoother target app selection and scope handling
- General stability and reliability improvements

## v1.0.46 更新内容

**修复 Android 17 和 Android 18 beta。已完整测试，工作正常。**

- Android 17 支持：设备详情（设备名称、品牌、制造商、硬件、主板、产品、显示 ID）和指纹现在可在 Android 17 的目标应用中再次正确生效
- 目标应用数量已修正：主页、提示消息和 Diagnose 现在显示 LSPosed scope 中真实勾选的应用数量
- Scope 批准处理已修正：已在 LSPosed scope 中勾选的应用不再重复请求批准；仅新应用需要批准
- 设备详情伪装覆盖更全面，包括系统属性读取
- 目标应用选择和 scope 处理更流畅
- 整体稳定性和可靠性改进

## Notes

- Display-only: no real eSIM, SIM or device data is modified.
- Some apps cache identifiers; clear their storage after changing a profile.

## Source

https://github.com/SnzLabs/device-mask

## License

MIT
