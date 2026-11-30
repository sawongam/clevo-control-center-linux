# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Every push to `master` with a new `VERSION`
is published as a [release](https://github.com/sawongam/clevo-control-center-linux/releases).

## [0.2.3] - 2026-12-01

### Security
- `ccenterd` only forwards the DCHU functions the apps and `ccenterctl` use. Any other
  firmware call over the socket is refused with `func not allowed`.
- `ccenterd` only accepts app-settings pages 0-15, and rejects buffers over 256 bytes.

### Changed
- The kernel module is loaded by udev on machines with the Clevo ACPI device (`CLV0001`)
  instead of on every boot through `modules-load.d`. It still works alongside tuxedo-drivers.
- The kernel module finds the device by its ACPI ID, with `\_SB.DCHU` as a fallback.
- `ccenterctl raw` always talks to the device directly and needs root.

### Fixed
- `ccenterd --socket` with a bare file name no longer crashes at start.

## [0.2.2] - 2026-11-17

### Fixed
- Sliders with snap-to-tick now set `TickFrequency`, so they snap to the right steps.
- Fan Speed Setting: the fan mode button panel width and margins.

## [0.2.1] - 2026-11-16

### Added
- `ccenterctl` uses the `ccenterd` socket when the service is running, so it works without
  `sudo` and its fan and performance changes are re-applied at boot.
- One instance per app: opening an app that is already running brings its window forward.
  `CCENTER_MULTI_INSTANCE=1` allows several copies.

### Changed
- Tiling window managers (Hyprland, Sway, i3) float the app windows instead of tiling them.
- The start-up spinner window is off by default. `CCENTER_SPLASH=1` brings it back.
- New application icon.

### Fixed
- GPU Overclocking: long CPU names no longer get clipped in the system monitor.

## [0.2.0] - 2026-11-15

### Changed
- CI actions moved to their Node 24 releases.
- The Arch package version follows `VERSION`.

### Fixed
- `ccenterctl` suggests `modprobe ccenter_dchu` when the device is missing.

## [0.1.0] - 2026-11-15

First release.

### Added
- `ccenter_dchu` kernel module (DKMS) exposing the Clevo DCHU ACPI interface as `/dev/ccenter_dchu`.
- `ccenterctl` command line tool: fan and temperature readings, fan modes, performance modes,
  custom fan curves, keyboard backlight and raw calls.
- `ccenterd` service: lets the apps run without root, stores their settings, and re-applies
  the fan mode, performance mode and fan curve at boot. Overclock writes are locked.
- Avalonia ports of the Control Center 3.0 apps: the launcher, Fan Speed Setting, LED Keyboard,
  Energy Save, Battery Utility, CPU Overclocking, GPU Overclocking, Flexikey and the Fn key OSD.
- A simulator so the apps run and render without the hardware.
- Arch, Debian and tarball packages, installed as one program under `/opt/ccenter`.
- CI that builds everything and renders every app, and a release for each new version.

[0.2.3]: https://github.com/sawongam/clevo-control-center-linux/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/sawongam/clevo-control-center-linux/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/sawongam/clevo-control-center-linux/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/sawongam/clevo-control-center-linux/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/sawongam/clevo-control-center-linux/releases/tag/v0.1.0
