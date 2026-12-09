# Troubleshooting

## iOS does not boot / no touch

- Start iOS with **TWRP → Reboot → System**, never by rebooting from inside
  iOS. An iOS-internal reboot can leave the touch panel without power.
- Read the kernel log from TWRP:

  ```sh
  python3 tools/herolte-log-pull.py adb boot.txt
  ```

  Attach it to an issue with a photo of the screen. Check that the drop package
  was written (`HEROLTE DROP: package ... 0 failed`) and that `xnu` reached
  `launchd`.

## The first boot is very slow (minutes)

That is expected. `hero-run` rebuilds the LaunchServices database on the first
boot after a root or drop change. Leave the phone untouched. Rebooting during
the rebuild restarts it.

## An installed app has no icon

- Look on the **last** home-screen page and in the App Library first.
- Settings → General → iPhone Storage: if the app is listed, it is installed
  and only SpringBoard has not shown the icon.
- `LSRegisterURL` sometimes returns `-1` on the install boot. The code then
  sets `lsdb3.gone`, and the **next clean boot** rebuilds the database. Boot
  once more and leave it alone.
- If it is still missing after a clean boot, pull the log and search for
  `HEROLTE DROP`, `hero-run: app`, `LSRegisterURL` and
  `registerApplication`.

## Audio shows "error" in Safari, or the page is silent

- Open `audio.html`, not the photo page: the gallery deliberately contains no
  `<audio>` element, because `mediaserverd` crashes on this port and could take
  the page down with it.
- Use `tools/serve-test-media.sh`, not `python3 -m http.server`. iOS Safari
  needs `206 Partial Content`; the stock Python server only sends `200`.
- Check the response with `curl` as shown in [Test Media](Test-Media).
- Try `00-speaker-test.wav` first. If it plays, the audio device is fine and
  the problem is the AAC/MP3 file or decoder. If it is silent too, the audio
  plug-in did not load; `audio.html` shows the `MediaError.code` and
  `diag.html` shows `canPlayType` for each format.
- The tracks are 48 kHz because `HakiosAudio` advertises that rate; a 44.1 kHz
  file is not invalid, but it adds a resampling step.

## Opening a photo crashes Safari

- The shipped photos are baseline JPEGs. Do not replace them with progressive
  JPEGs; open the gallery (`index.html`), not the raw `.jpg`.
- The gallery now opens a photo in an in-page overlay with the 700 px
  thumbnail; it does not navigate and does not decode 1400 px unless you ask
  for "full size". If even that fails, run `diag.html` and report which of the
  two decode tests fails.
- Keep the long side at 1400 px or less and use the 700 px thumbnails for the
  grid. Very large images stress the CPU decoder and the GPU path.

## Safari is slow

- The Wi-Fi ceiling is about **11.7 Mbit/s** on this port (the kernel's
  BCM4359 stack, not the LAN). Large pages and images are slow by nature.
- Use the thumbnails, not the full photos, for the gallery; the index already
  does.
- Do not load many `<audio>` elements with `preload="auto"`; the index uses
  `preload="none"`.

## The TWRP ZIP stops with a checksum error

The script writes nothing further and stays in TWRP. Rebuild the ZIP and verify
the source artifacts:

```sh
sha256sum -c SHA256SUMS   # for the root parts
```

A truncated download or a damaged SD card is the usual cause. Do not flash a
ZIP whose gzip CRC fails.

If the failure is `gzip: Unknown option t`, the ZIP was built with an old
`twrp/update-binary.in`; TWRP's gzip is toybox and has no `-t`. Rebuild with
the current builder. A `USERDATA readback mismatch` with a value that looks
like a wrapped 32-bit number means the same: the old script did 25 GiB
arithmetic in TWRP's 32-bit shell.

## The TWRP ZIP refuses because `/data` cannot be remounted read-only

The ZIP is on internal storage and TWRP could not remount `/data` read-only.
Copy `herolte-twrp.zip` to an **external SD card** or USB OTG and flash from
there. Do not force the flash with `/data` writable.

## "This ZIP is for herolte"

The phone reports a different `ro.product.device`. The installer only supports
the flat Exynos 8890 **SM-G930F** (`herolte`); G930FD, G935F and Snapdragon
models are different hardware and untested.

## The installer page does not open

The installer is verified working on 2026-12-09 (the page, `/apps` and the
icon requests are in `installer.log`). If it does not open now:

- type the scheme: `http://127.0.0.1:8081/`, not `127.0.0.1:8081`; without it
  Safari can turn the text into a search and never contacts the daemon;
- open `diag.html` and tap **Run**; the last line probes
  `127.0.0.1:8081/health`. `reached` means Safari can reach loopback, so the
  fault is the address or the page, not the daemon;
- if no web page loads at all, WebKit was probably SIGKILLed by jetsam
  (28 such exits on 2026-12-09). Restart through TWRP; Wi-Fi being up does not
  mean Safari is alive;
- check that the drop package included `hero-installer` and `hero-autorun`
  (the ZIP builder prints `installer: yes`);
- the daemon deliberately binds loopback only, so use the phone itself, never
  the PC.
- From TWRP, run `tools/herolte-collect-twrp.py` and read the ring for
  `hero-autorun:` / `hero-installer:` lines. Since 2026-12-09 the installer's
  stdout/stderr (including dyld errors) goes to `/dev/console` instead of
  `/dev/null`.
- Read `/private/var/herolte/installer.log`; the page `/log` shows it too.

## Wi-Fi does not join

The firmware and `network.txt` come from your own phone. On some firmwares the
blobs are under SYSTEM (`/vendor/etc/wifi/bcmdhd_sta.bin_c0`,
`nvram_net.txt_c0`) instead of VENDOR. The network name is on the first line of
`network.txt`, the WPA2 passphrase on the second; the passphrase is never
logged. Do not commit that file.

## Back to Android

Flash your saved `boot-stock.img` to BOOT and format Data in TWRP. This project
only writes USERDATA and BOOT.
