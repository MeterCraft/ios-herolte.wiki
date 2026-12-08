# iOS 16 on the Galaxy S7 (`herolte`)

This wiki is the short, task-oriented documentation for running the **iPhone X
iOS 16.7.16 userland on a flat Samsung Galaxy S7 (SM-G930F, Exynos 8890)**.
The repository is [MeterCraft/ios-herolte](https://github.com/MeterCraft/ios-herolte);
the detailed engineering log is
[HEROLTE_PROGRESS.md](https://github.com/MeterCraft/ios-herolte/blob/herolte/HEROLTE_PROGRESS.md).

> **Read first:** installation **erases all of USERDATA** (Android data) and
> **replaces the BOOT partition**. Back up everything. Apple's iOS root,
> `d22ap.adt` and the Wi-Fi firmware are **not** distributed here; you build
> the root from your own IPSW and take the firmware from your own phone.

## Start here

| Page | What it covers |
| --- | --- |
| [Installation](Installation) | build the one-flash TWRP ZIP, flash it, first boot, back to Android |
| [On-device IPA installer](On-Device-IPA-Installer) | install an `.ipa` from Safari on the phone, no PC |
| [Test media](Test-Media) | 48 kHz audio, baseline photos, the Range-capable LAN server |
| [Troubleshooting](Troubleshooting) | black screen, missing app icon, audio "error", slow Safari |
| [Limitations](Limitations) | what does not work and why |
| [Building](Building) | kernel, root image, GPU userland, installer and ZIP builder |

## What works

The home screen, apps, GPU acceleration (Mali-T880 through OpenGL ES / Mesa
Panfrost), all 8 cores with thermal limits, touch, buttons, battery, Wi-Fi
(WPA2), Bluetooth, the front camera, the loudspeaker, iOS wallpapers and the
Control Center blur. The port is usable day to day apart from the gaps in
[Limitations](Limitations).

## What this fork adds

- A complete Linux build path, with packages for Fedora, Debian/Ubuntu, Arch
  and openSUSE.
- A one-flash, self-verifying TWRP ZIP (`tools/build-twrp-zip.py`).
- An on-device IPA installer reachable at `http://127.0.0.1:8081/`.
- Test media that actually plays in Safari: 48 kHz AAC-LC with `+faststart`,
  MP3 and PCM WAV fallbacks, baseline JPEGs with thumbnails, and a server that
  answers HTTP `Range`.
- Measured boot logs and evidence in `HEROLTE_PROGRESS.md`.

## Start iOS from TWRP

Always start iOS with **TWRP → Reboot → System**. Rebooting from inside iOS
can leave the touch panel unpowered.

## Status

Device work is from the 2026-12-07 Linux build and the earlier iSH/media
session. The 2026-12-08 media, installer and TWRP ZIP changes were validated on
the PC only; the phone was not reachable that day.
