# On-device IPA installer

The S7 port includes a small root daemon that installs `.ipa` files **from
Safari on the phone**, with no PC, no AltStore and no external tools.

> It is **not TrollStore**. There is no AMFI or CoreTrust bypass. The port
> boots with code-signing enforcement disabled (`cs_enforcement_disable=1`), so
> copying a bundle into `/Applications` is enough, exactly like the drop-zone
> install path. App Store IPAs are FairPlay-encrypted and cannot run.

## Use it

1. Boot iOS normally.
2. Open Safari and go to **<http://127.0.0.1:8081/>**.
3. Choose an `.ipa` and tap **Install IPA**.
4. The result appears on the page. A successful install says the app is in
   `/Applications` and registered.
5. If the icon is missing, the page tells you registration failed and the next
   clean boot will rebuild the LaunchServices database. Leave that boot alone;
   the icon appears on the last home-screen page or in the App Library.

`/apps` lists what this tool installed; `/log` shows the daemon log
(`/private/var/herolte/installer.log`).

## Accepted apps

- Plain **arm64** only. The Exynos 8890 has no pointer authentication, so
  arm64e-only binaries are refused.
- No **FairPlay** encryption (no App Store downloads).
- Exactly one `Payload/NAME.app` in the IPA.
- A valid `Info.plist` with `CFBundleIdentifier` and `CFBundleExecutable`.
- Open-source IPAs and your own Xcode/CI builds are the intended use.

The installer will not replace an application it did not install (it checks
for its `.herolte-app` marker), so it cannot overwrite Apple's system apps.

## How it works

`hero-autorun` is the drop zone's `autorun`: it starts `hero-installer` in the
background and then becomes `hero-run`. The daemon listens on
**127.0.0.1:8081 only**, so it is not exposed to the network.

On upload it parses the ZIP central directory and inflates entries with zlib,
because iOS has no `unzip` binary. It rejects absolute/`..` paths, encrypted
entries and archives over the limits, copies the bundle to
`/Applications/NAME.app`, and registers it with `LSRegisterURL` plus
`LSApplicationWorkspace -registerApplication:` as the `mobile` user. If both
fail it sets `lsdb3.gone`; the next boot rebuilds the database.

The source is in
[`installer/`](https://github.com/MeterCraft/ios-herolte/tree/herolte/installer).
It is built by the `mesa-ios` workflow and included in the TWRP ZIP's
drop package.

## Limits

- Upload limit 256 MiB; 1 GiB maximum extracted.
- No ZIP64 support inside the uploaded IPA (the TWRP ZIP itself is ZIP64, but
  ordinary IPA files are not).
- The daemon runs as root and is part of the drop package. If it cannot bind
  the port, the boot is unaffected; `hero-run` still runs.
- Installing an app that depends on a newer iOS, Metal or a missing framework
  can still fail at launch. The installer only checks what can be checked
  statically.
