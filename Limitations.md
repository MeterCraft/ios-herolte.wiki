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

## Verification status (2026-12-09)

The phone booted the 2026-12-07 Linux-built root to the home screen and again
on 2026-12-08 with the drop package that contains the installer. That boot
showed, on the device:

- the combined media page loaded and displayed the thumbnails,
- no track played,
- tapping a photo did not open it,
- `http://127.0.0.1:8081/` did not answer,
- iSH still did not work.

On 2026-12-09 the same device, with drop package 1796822694, verified:

- **the installer works**: `diag.html`'s loopback probe returned `reached`,
  and `installer.log` records `GET /health`, `GET /`, `GET /apps` and Safari's
  icon requests. The supervisor started the daemon once (`pid 87`, start
  1/20), so the 2026-12-08 "does not answer" was client-side;
- **media elements do not work**: the files are fetched with `206` and the
  right MIME type, `canPlayType` says `maybe`, but the player returns
  `MEDIA_ERR_SRC_NOT_SUPPORTED`. The ring shows 107 `mediaserverd` crashes at
  `pc 0x0`, each after a 1024x768 `'420f'` surface and four
  `no EAGLContext given` lines;
- **Safari can lose networking**: 28 WebKit WebContent/GPU children exited
  with `xstat 0x9` (SIGKILL, jetsam). The phone still pinged, but no page
  loaded. Restart through TWRP, not from iOS.

Still not device-verified: the WebAudio path and 440 Hz tone in `audio.html`,
the in-page 700 px photo viewer, Safari performance and the full 5.83 GiB ZIP
flash (needs an external SD card or USB OTG). iSH does launch on 2026-12-09
(`exec iSH`, pid 478, no `EXIT iSH` and no crash report), but interactive use
was not checked. The lock screen sometimes hangs and a boot takes about
3 minutes; that is a separate, open problem.

The installer's link-time `libz.1.dylib` was checked: it is not a file in the
staged root, but it is present in the iPhone X dyld shared cache. It is not
the cause. `tools/herolte-collect-twrp.py` collects the ring, `installer.log`,
crash reports and drop hashes from TWRP read-only.

The last device-confirmed working set is the 2026-12-07 Linux-built root:
iPhone X / iOS 16.7.16 / 32 GB, Wi-Fi, sound, GPU, iSH installed in
`/Applications` (its icon needed a clean extra boot). See
[HEROLTE_PROGRESS.md](https://github.com/MeterCraft/ios-herolte/blob/herolte/HEROLTE_PROGRESS.md).
