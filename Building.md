# Building

Everything is built from the repository; Apple's binaries are supplied by you
from your own IPSW and phone.

## Kernel (XNU)

Run the `xnu` GitHub Actions workflow with `MACHINE_CONFIG=HEROLTE` (the
default), or build on macOS with the same recipe. Download the
`xnu-kernel-macos-15-intel` artifact (`kernel.development.herolte`).

## iOS root image

**Linux, no macOS and no private repository** — follow
[docs/herolte-linux-howto.md](https://github.com/MeterCraft/ios-herolte/blob/herolte/docs/herolte-linux-howto.md).
It covers Fedora, Debian/Ubuntu, Arch and openSUSE, upstream `apfs-fuse`, the
607-byte boot line and the HFSX image.

**macOS / CI** — push the branch to a **private** repository and run the
`ios-root` workflow. It publishes `root.img.gz.part00..03`, `d22ap.adt` and
`SHA256SUMS`. The workflow refuses to run in a public repository.

The root is a 20 GiB HFSX volume with a journal. The first boot rebuilds the
LaunchServices database, which is why it takes minutes.

## GPU, audio and helpers

Run the `mesa-ios` workflow (it triggers on `gpu/` changes). The artifact
contains Mesa Panfrost, the EAGL bridge, the SpringBoard/app helpers, the audio
plug-in, `hero-run` and the EAGL test. Put it in `work/artifacts/mesa/`.

`lib/libheroeagl.dylib` in the drop package is the artifact's
**`libhakiosgl.dylib`**: with `herogl=1` the kernel injects it into backboardd
under that name.

## On-device IPA installer

Run the `mesa-ios` workflow. It builds `hero-installer` and
`hero-autorun` with the iPhoneOS SDK, ad-hoc signs them with
`gpu/eagl/test/hero-run.entitlements`, and uploads them as an artifact. Put the
two files in `work/artifacts/installer/`.

The installer needs Foundation/CoreServices and the entitlements; a plain
Linux cross-compile is not enough. The C sources are self-contained and read
the ZIP format themselves.

## Drop package

`tools/build-drop.py` builds the 128 MiB drop package without adb:

```sh
python3 tools/build-drop.py \
  --mesa ../work/artifacts/mesa \
  --installer ../work/artifacts/installer \
  --out ../work/drop.bin
```

It includes the GPU dylibs, audio plug-in, optional Wi-Fi files and settings,
the media pack and the installer. `tools/herolte-drop.py` writes the same
format to the phone over adb when you do not use the ZIP.

## One-flash TWRP ZIP

`tools/build-twrp-zip.py` is documented on the
[Installation](Installation) page. It:

- runs `build-drop.py`,
- decompresses and hashes the 20 GiB root to cross-check the parts,
- fills `twrp/update-binary.in` (sizes and SHA-256 of root, BOOT and drop),
- writes a ZIP64 archive with the root parts, BOOT, drop and the scripts,
- reopens the archive and verifies every payload member.

Exit status 0 means every input and every written member passed. The builder
is committed; the ZIP is not (it contains Apple-derived code).

## Media pack

```sh
# 48 kHz, +faststart, MP3 fallback, PCM WAV tone
ffmpeg -i in.ogg -ar 48000 -ac 2 -c:a aac -profile:a aac_low -b:a 128k \
  -movflags +faststart out.m4a
ffmpeg -i in.ogg -ar 48000 -ac 2 -c:a libmp3lame -b:a 128k out.mp3

# baseline JPEG, at most 1400 px, stripped
magick in.jpg -auto-orient -strip -colorspace sRGB -resize '1400x1400>' \
  -sampling-factor 4:2:0 -interlace none -quality 82 out.jpg
magick in.jpg -auto-orient -strip -resize '700x700>' -interlace none \
  -quality 80 thumbs/out.jpg
```

Check with `ffprobe` (`aac,48000,2`) and ImageMagick
(`identify -format '%[interlace]'`, which must be `None`).

## Repository conventions

- Keep Apple-derived files, firmware, network credentials and logs out of git.
- Keep kernel patch numbers stable; append new patches.
- Record device evidence in `HEROLTE_PROGRESS.md`; keep build success, flash
  success and runtime behaviour as separate claims.
- The engineering contract is
  [`AGENTS.md`](https://github.com/MeterCraft/ios-herolte/blob/herolte/AGENTS.md).
