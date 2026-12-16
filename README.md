# Device Mask

**Device Mask** is an LSPosed module that lets selected apps see a different
device identity — model, manufacturer, country, operator, timezone, EID and
SIM details — while the real device stays untouched. It is display-only
spoofing: the checker or tester app shows the chosen values, the real eSIM,
hardware, SIM and system values are never changed.

- Package: `io.github.snzlabs.devicemask`
- Current version: **1.0.41** (versionCode 82)
- Requires: rooted Android (KernelSU or Magisk) + LSPosed / Vector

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
3. Open Device Mask, tick the same apps in the Target apps list, pick a
   model and country, and save.
4. Force-stop the target app and reopen it.

No root permission needs to be granted to Device Mask itself.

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
