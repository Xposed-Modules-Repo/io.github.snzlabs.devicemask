[![English](https://img.shields.io/badge/Language-English-blue)](README.md) [![中文](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-red)](README.zh-CN.md) 

# Device Mask

Source / releases: https://github.com/SnzLabs/device-mask

![version](https://img.shields.io/badge/version-v1.0.44-blue)
![Android](https://img.shields.io/badge/Android-8.1%2B-green)
![LSPosed](https://img.shields.io/badge/LSPosed%20%2F%20Vector-module-teal)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

**Device Mask** is an LSPosed module that lets selected apps see a different
device identity — model, manufacturer, country, operator, timezone, EID and
SIM details — while the real device stays untouched. It is display-only
spoofing: the checker or tester app shows the chosen values, the real eSIM,
hardware, SIM and system values are never changed.

- Package: `io.github.snzlabs.devicemask`
- Current version: **1.0.44** (versionCode 85)

## What's new in v1.0.44
- Diagnose now shows the true, accurate status with clear wording
- Previous login can be restored easily, with a Copy username button
- Notifications now also appear in the system notification bar
- eSIM support now follows your EID toggle setting exactly
- Update popup now has a Download button for the latest version
- Screenshots are allowed on the login screen
- General stability and reliability improvements

- Requires: rooted Android (KernelSU or Magisk) + LSPosed / Vector
- **No root permission needs to be granted to Device Mask itself.**

## Preview

<p>
  <img src="screenshots/preview-model.jpg" alt="Device Mask - model and country" width="300">
  <img src="screenshots/preview-privacy.jpg" alt="Device Mask - privacy and device IDs" width="300">
</p>

## What you can do with it

- **Spoof your device** — make any selected app see a different phone:
  model, manufacturer, brand, fingerprint and codename, from 1068
  real models.
- **Spoof your location and country** — GPS coordinates, country and
  timezone follow the country you pick (220 countries, 301 timezones).
- **Spoof your network** — operator, operator name, MCC/MNC, SIM serial
  (ICCID), IMSI and phone number, per SIM.
- **Spoof your EID** — the eSIM identifier shown to apps can be changed
  to the one that belongs to the chosen device.
- **Enable eSIM support** — apps that check whether the device supports
  eSIM see it as supported.
- **Spoof the rest too** — IMEI, MAC address, WebView user-agent and
  more, each with its own on/off switch.

## How to use

1. Install Device Mask and activate it in LSPosed / Vector.
2. Tick the target apps in LSPosed / Vector scope.
3. Open Device Mask, tick the same apps in the **Target apps** list, pick a
   model and country, and save. (Both ticks are needed: LSPosed/Vector
   scope **and** the in-app Target apps list.)
4. Force-stop the target app and reopen it.

No root permission needs to be granted to Device Mask itself — just
activate it in LSPosed / Vector and tick your target apps.

## Features

- **1068 device models** across all major brands, each with its real
  fingerprint and codename.
- **220 countries** with operators, dial codes, timezones and GPS
  coordinates; **301 timezones**.
- **Per-function toggles** for every spoofed field.
- **Random all** — one tap randomises the device identity and SIM/mobile
  fields within your chosen country, with correct per-country phone
  number formats. A floating shortcut button keeps it one tap away.
- Works on older LSPosed versions as well as the latest.
