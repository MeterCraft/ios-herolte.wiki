# Limitations

These are the known gaps of the port and of the 2026-12-08 additions. They are
recorded so that nobody "fixes" them by guessing.

## Hardware / iOS

| Area | State |
| --- | --- |
| Modem / calls / mobile data | Not working |
| Rear camera | Not working (front camera works) |
| Sensors | Not working |
| Deep sleep | Not working |
| Metal | No Metal driver. OpenGL ES works through Mesa Panfrost and the EAGL bridge; the Today view and App Library blurs are black |
| Vibration | The motor works from the kernel; iOS does not drive it |
| Wallpaper gallery thumbnails | Black |
| Touch after an iOS-internal reboot | The panel can lose power; start from TWRP (Reboot → System) |
| Wi-Fi throughput | About 11.7 Mbit/s, limited by the kernel's BCM4359 stack |
| Siri voices / audio | Not available |

## Apps

- The cores have **no pointer authentication**: apps and dylibs must be plain
  **arm64**, not arm64e-only.
- App Store IPAs are **FairPlay-encrypted** and cannot run. The App Store app
  cannot sign in or install anything.
- The on-device installer is not TrollStore: it relies on the port's disabled
  code-signing enforcement, not an AMFI/CoreTrust bypass.
- Apps that need Metal, a newer iOS, or a missing framework can install but
  fail at launch.

## Media

- iOS Music and Photos keep their own databases; loose files copied into
  `/private/var/herolte/media/` are not imported automatically.
- 48 kHz, baseline JPEG and `+faststart` are requirements of the test pack, not
  arbitrary choices; see [Test Media](Test-Media).
- The LAN server is for testing, not a general file server: no directory
  listings, no uploads.

## The TWRP ZIP

- It is built locally from **your** Apple-derived root; it is not committed,
  released or attached anywhere.
- It writes USERDATA and BOOT only. It deliberately does nothing to EFS,
  RECOVERY or the bootloader.
- If the ZIP is on internal storage, the script remounts `/data` read-only.
  An external SD card or USB OTG is the clean path.
- ZIP64 is required because the archive is over 4 GiB. TWRP's `unzip` on the
  tested builds reads it; a very old recovery may not.

## Verification status (2026-12-08)

The media fixes, installer source and TWRP ZIP builder were checked on the PC
only (curl/HTTP status, ImageMagick/ffprobe properties, Python/ZIP readback).
The phone was unreachable (no ping, lockdownd 62078 closed), so these are
**not device-verified** yet:

- audio playback after the 48 kHz / faststart change,
- opening the re-encoded photos in Safari,
- Safari performance,
- the on-device installer,
- flashing the generated ZIP.

The last device-confirmed state is the 2026-12-07 Linux-built root: iPhone X /
iOS 16.7.16 / 32 GB, Wi-Fi, sound, GPU, iSH installed in `/Applications`
(pending a clean extra boot for its icon). See
[HEROLTE_PROGRESS.md](https://github.com/MeterCraft/ios-herolte/blob/herolte/HEROLTE_PROGRESS.md).
