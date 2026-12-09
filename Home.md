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
- Test media for Safari: 48 kHz AAC-LC with `+faststart`, MP3 and PCM WAV
  fallbacks, baseline JPEGs with thumbnails, a Range-capable server, and a
  phone-side diagnostics page. The gallery and the audio player are separate
  pages so a crashing `mediaserverd` cannot take the photos down.
- Measured boot logs and evidence in `HEROLTE_PROGRESS.md`.

## Start iOS from TWRP

Always start iOS with **TWRP → Reboot → System**. Rebooting from inside iOS
can leave the touch panel unpowered.

## Credits

Maintained by [MeterCraft](https://github.com/MeterCraft): the Linux build
path and packaging, the one-flash TWRP ZIP with its phone-side verifier, the
on-device IPA installer, the test-media server and the re-encoded media, and
this wiki. The port builds on
[wardevsa/ios-a5xelte](https://github.com/wardevsa/ios-a5xelte) and on Apple's
open-source releases; see the repository's `README.md` for the full list.

## Status

The device booted the 2026-12-07 Linux-built root to the home screen and again
on 2026-12-08 with the drop package that contains the installer. That boot
showed three problems: `http://127.0.0.1:8081/` did not answer, the combined
media page played no audio, and opening a photo failed.

On 2026-12-09 the **installer was verified working**: the loopback probe in
`diag.html` returned `reached`, and `installer.log` records `GET /health`,
`GET /`, `GET /apps` and Safari's icon requests. The supervisor started the
daemon once (`pid 87`, start 1/20). The 2026-12-08 failure was client-side.

Media is still open. The files are fetched with `206` and the right MIME type,
and `canPlayType` says `maybe`, but the `<audio>` element kills
`mediaserverd` (crash at `pc 0x0` after a 1024x768 `'420f'` surface and four
`no EAGLContext given` lines). `audio.html` now also has a **WebAudio** path and
a 440 Hz tone that avoid that surface; neither has been run on the device yet.
The in-page 700 px photo viewer is also not re-verified. After heavy Safari use
WebKit's processes can be SIGKILLed by jetsam, after which no page loads even
though Wi-Fi is up; restart through TWRP. See [Limitations](Limitations).
