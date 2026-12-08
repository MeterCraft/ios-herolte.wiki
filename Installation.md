# Installation

Two paths exist: **manual** (the long-standing guide) and the **one-flash
TWRP ZIP** built from your own artifacts. Both end in the same system.

> **This erases USERDATA and replaces BOOT.** Save your stock BOOT first; it
> is your way back to Android. Do not touch EFS, RECOVERY or the bootloader.

## What you need

- A flat **SM-G930F** with an unlocked bootloader and **TWRP**.
- A Linux PC (the full local build) or macOS/Xcode and a **private** GitHub
  repository (the CI build).
- Apple's **iPhone X iOS 16.7.16 IPSW**, downloaded by you from Apple.
- Your own phone's Wi-Fi firmware from the VENDOR/SYSTEM partition.
- The `mesa-ios` and `mesa-ios` workflow artifacts.

Nothing of Apple's, Samsung's or Broadcom's is committed to the repository.

## Build the pieces

1. **Kernel** — run the `xnu` workflow (`MACHINE_CONFIG=HEROLTE`) or build on a
   Mac; download `kernel.development.herolte`.
2. **iOS root** — build the 20 GiB HFSX image from your IPSW. On Linux follow
   [docs/herolte-linux-howto.md](https://github.com/MeterCraft/ios-herolte/blob/herolte/docs/herolte-linux-howto.md);
   on macOS use a **private** repository and the `ios-root` workflow. You get
   `root.img.gz.part00..03` and `d22ap.adt`.
3. **GPU/audio userland** — run the `mesa-ios` workflow; download the
   `mesa-ios` artifact (`hero-run`, dylibs, `HakiosAudio`, ...).
4. **Installer** — run the `mesa-ios` workflow; download
   `hero-installer` and `hero-autorun`.
5. **BOOT image** — keep your own phone's Samsung header, ramdisk and DTBs:

   ```sh
   adb shell dd if=/dev/block/sda5 of=/tmp/boot-stock.img
   adb pull /tmp/boot-stock.img
   # build payload.bin with tools/mkpayload.py, the ADT with
   # tools/mkadt_herolte.py, then:
   python3 tools/herolte-pack-boot.py pack boot-stock.img \
     shim/herolte/out/xnu_boot.Image xnu-boot.img \
     --append payload.bin --partition-size 41943040
   ```

   The exact boot line and payload steps are in
   [docs/herolte-howto.md](https://github.com/MeterCraft/ios-herolte/blob/herolte/docs/herolte-howto.md).

## One-flash TWRP ZIP (recommended)

Put the artifacts under `work/` and run the builder:

```sh
python3 tools/build-twrp-zip.py \
  --root-parts ../work/root.img.gz.part00 ../work/root.img.gz.part01 \
               ../work/root.img.gz.part02 ../work/root.img.gz.part03 \
  --boot ../work/xnu-boot.img \
  --mesa ../work/artifacts/mesa \
  --installer ../work/artifacts/installer \
  --out ../work/herolte-twrp.zip
```

The builder checks the gzip stream, fills the phone-side script, writes a
ZIP64 archive and reads every payload member back. It **refuses to finish**
without the installer unless you pass `--allow-missing-installer` for a test.
It is **not** included in the ZIP and the ZIP is not committed.

Copy `herolte-twrp.zip` to an **external SD card** (cleanest) or to internal
storage, and flash it in TWRP. On the phone the script:

1. checks for the Exynos 8890 S7 and the expected partitions,
2. makes `/data` read-only if the ZIP is on internal storage (or unmounts it),
3. verifies the gzip CRC before writing anything,
4. writes the root image to USERDATA,
5. writes and verifies BOOT,
6. writes and verifies the 128 MiB drop zone at the end of USERDATA,
7. reboots into iOS.

Each write is read back and compared with SHA-256. On any mismatch it stops and
leaves the phone in TWRP.

## First boot

The first boot takes several minutes for our test it took about 7–8 minutes, though it can vary because `hero-run` rebuilds the
LaunchServices database. **Leave the phone alone.** A reboot during the rebuild
restarts it. Wi-Fi joins the network from `network.txt` about a minute after
the home screen.

Check Settings → General → About: it should say iPhone X, iOS 16.7.16,
32 GB. The Home button works; gestures are disabled because UIKit shows a red
status bar at this screen size.

## After installation

- Open Safari at `http://127.0.0.1:8081/` for the on-device IPA installer.
- Test the speaker and display with the [media pack](Test-Media).
- Pull the kernel log from TWRP with `tools/herolte-log-pull.py` if anything
  looks wrong.

## Back to Android

Flash your saved `boot-stock.img` back to BOOT and format Data in TWRP. No
other partition was changed by this project.
