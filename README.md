[![English](https://img.shields.io/badge/Language-English-blue)](README.md) [![中文](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-red)](README.zh-CN.md)

# Device Mask

Source / releases: https://github.com/SnzLabs/device-mask

![version](https://img.shields.io/badge/version-v1.0.46-blue)
![Android](https://img.shields.io/badge/Android-8.1%2B-green)
![LSPosed](https://img.shields.io/badge/LSPosed%20%2F%20Vector-module-teal)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

**Device Mask** is an LSPosed module that lets selected apps see a different
device identity — model, manufacturer, country, operator, timezone, EID and
SIM details — while the real device stays untouched. It is display-only
spoofing: the checker or tester app shows the chosen values, the real eSIM,
SIM and phone are never changed.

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

Requires: Android 8.1+ · LSPosed / Vector with libxposed API 101+.

## What it does

Pick a device profile — from 1,177 real models or your own custom values —
and apply it per target app. Target apps then read the profile's identity
instead of the real one:

- **1,177 device models** — 21 brands, 44 countries, searchable picker.
- **Device identity** — model, manufacturer, brand, device, product, board,
  hardware, build fingerprint, build ID, display, Android version, SDK,
  security patch, build date, bootloader, radio.
- **Identifiers** — Android ID, IMEI, MEID, serial, hardware serial,
  advertising ID (GAID), GSF ID, Widevine DRM ID, MediaDRM ID, Firebase
  Installation ID, installation / instance IDs, device ID, Build ID, display
  ID, boot ID, network ID and vendor identifiers (OAID/VAID/AAID, Samsung
  device ID, Huawei ODID, Xiaomi / Transsion / Vivo / Oppo / OnePlus IDs).
- **eSIM / SIM** — "Enable eSIM support" (on by default) shows a selected
  operator's eSIM profile: operator, country, ICCID, IMSI, EID, phone number,
  MCC/MNC, network type, roaming and SIM state, plus a ready-to-scan
  activation QR code. "Keep real eSIM" keeps your real eSIM's identity
  (EID / ICCID / IMSI / number) while the device identity is still masked.
- **Location & time** — timezone, locale / language, country, GPS / network
  coordinates, Wi-Fi details (SSID / BSSID / MAC / IP / signal), Bluetooth
  name / address, cell info (LAC / CID / TAC / PCI / EARFCN / ARFCN / signal).
- **Hardware** — CPU / SoC, GPU, RAM, storage, display (resolution / density /
  refresh rate), battery (level / status / health / temperature / voltage /
  capacity / charge cycles), sensors, cameras, audio sample rates, Vulkan /
  OpenGL, WebView user agent.
- **Per-app profiles** — a different identity for each target app, with
  custom values, randomize, import / export and profile backup.
- **Scope helper** — search installed apps, tick them in the LSPosed scope,
  and the module handles scope approval requests for you.
- **Diagnose** — checks LSPosed scope, hook status, target apps and
  identifier leaks.
- **Safety & tools** — PIN lock with fingerprint unlock, hide app icon,
  automatic backup, QR tools (scan / create / copy / save / share).

## How to use

1. Install the APK and enable **Device Mask** in LSPosed / Vector.
2. In LSPosed, tick the target apps you want masked in the module scope.
3. Open Device Mask, choose a device profile and a country / operator.
4. Force-stop and reopen the target app — it now sees the masked identity.

## Notes

- Display-only: no real eSIM, SIM or device data is modified.
- Some apps cache identifiers; clear their storage after changing a profile.
- Tested with LSPosed / Vector on Android 8.1 – 16.

## License

MIT — see the source repository:
https://github.com/SnzLabs/device-mask
