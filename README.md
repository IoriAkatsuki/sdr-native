# SDR Native

**One-click native-gamut SDR in GNOME Quick Settings, with automatic restoration.**

[![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE)
![GNOME Shell: 50 / 51](https://img.shields.io/badge/GNOME_Shell-50%20%2F%2051-4a86cf)

[简体中文](README.zh-CN.md) · [Releases](https://github.com/IoriAkatsuki/sdr-native/releases/latest) · [Issues](https://github.com/IoriAkatsuki/sdr-native/issues)

![Why SDR Native](assets/why-sdr-native.svg)

## Why This Extension Exists

In GNOME 50 / 51, Mutter already supports native-gamut SDR (`sdr-native`), which lets wide-gamut displays output in their native panel gamut while running SDR. However, GNOME Display Settings only exposes standard SDR (`default`) and HDR—there is no UI switch for `sdr-native`.

Even if you enable `sdr-native` manually via CLI or D-Bus, GNOME resets the output back to `default` whenever you log in, wake from sleep, hotplug a monitor, or turn off HDR in Settings.

**SDR Native** (extension name: **Force SDR Native**) closes that gap:

- Adds a native **SDR Native** toggle right in **GNOME Quick Settings** to switch all eligible SDR displays at once.
- Automatically restores `sdr-native` after login, wake, hotplug, or exiting HDR.
- Leaves displays currently running HDR untouched.

> **Note:** Native-gamut SDR uses your display's full native color gamut in SDR mode (distinct from HDR or ICC color calibration), so unmanaged sRGB content will appear more vivid on wide-gamut panels.

## Why a Dedicated Extension Instead of a One-Liner?

A quick `gdctl` script breaks easily in daily desktop use: it only runs once, spawns blocking subprocesses, can accidentally touch HDR outputs, or overwrite display settings. This repository provides a clean, event-driven solution built directly on Mutter's D-Bus API:

![How SDR Native Works](assets/architecture-workflow.svg)

- **Native async D-Bus**: Talks directly to `org.gnome.Mutter.DisplayConfig` via `Gio.DBusProxy`—no `gdctl` subprocesses and no Shell UI stalls.
- **Event-driven auto-restore**: Listens for `MonitorsChanged` (with 900ms debounce) so your preferred SDR mode survives hotplugs, suspend/resume, and HDR toggling.
- **Lossless & non-invasive**: Preserves mode IDs, VRR, scale, position, rotation, primary display, RGB range, underscanning, layout mode, and leased connectors. Uses temporary configuration only (`monitors.xml` stays untouched).
- **Smart per-output protection**: Skips HDR displays and guards against collapsed EDID RGB primaries before applying transforms.
- **Accurate live feedback**: The Quick Settings tile reflects real compositor state—active, partial activation, switching, HDR preserved, or EDID guard. *(Current tile subtitles are in Chinese.)*
- **Shared CLI & test suite**: Includes a standalone `apply-once.js` tool sharing the same controller and an isolated D-Bus regression test suite.

## Requirements

- **GNOME Shell / Mutter 50 or 51** on **Wayland**
- A display whose Mutter `supported-color-modes` includes `sdr-native`

## Installation

### Option 1: GitHub Releases (Recommended)

Download `force-sdr-native@oasis.github.io.shell-extension.zip` and `SHA256SUMS` from [GitHub Releases](https://github.com/IoriAkatsuki/sdr-native/releases/latest) into the same folder, then install:

```bash
sha256sum -c SHA256SUMS
gnome-extensions install --force ./force-sdr-native@oasis.github.io.shell-extension.zip
```

### Option 2: Build from Source

Requires `git` and `gnome-extensions`:

```bash
git clone https://github.com/IoriAkatsuki/sdr-native.git
cd sdr-native
gnome-extensions pack . \
  --extra-source=displayConfig.js \
  --extra-source=apply-once.js \
  --extra-source=README.md \
  --extra-source=README.zh-CN.md \
  --extra-source=LICENSE \
  --extra-source=COPYING.md \
  --out-dir=.
gnome-extensions install --force ./force-sdr-native@oasis.github.io.shell-extension.zip
```

### Enable

Log out and back in so GNOME Shell loads the installed (or updated) extension, then enable it:

```bash
gnome-extensions enable force-sdr-native@oasis.github.io
```

## Usage

- **Quick Settings**: Open GNOME Quick Settings and click **SDR Native** to toggle eligible SDR outputs between `sdr-native` and `default`.
- **Automatic restoration**: Active immediately once enabled. Turning the tile **off** returns eligible SDR outputs to `default` and pauses auto-restoration until the next login or re-enable.

### Standalone CLI

If you want to trigger the same controller from a terminal or shortcut in your graphical session:

```bash
gjs -m apply-once.js        # Apply sdr-native once
gjs -m apply-once.js --off  # Return eligible SDR outputs to default
```

*(If the extension is active, turn its tile off before running `--off` so auto-restoration does not re-enable `sdr-native`.)*

## Troubleshooting & Uninstall

Inspect extension status and logs:

```bash
gnome-extensions info force-sdr-native@oasis.github.io
journalctl -b _COMM=gnome-shell --grep=force-sdr-native
```

To uninstall, toggle **SDR Native** off first if you want displays returned to `default`, then run:

```bash
gnome-extensions disable force-sdr-native@oasis.github.io
gnome-extensions uninstall force-sdr-native@oasis.github.io
```

## Development & Testing

Pure GJS JavaScript—no npm packages or build step required.

- `extension.js` — Quick Settings UI and extension lifecycle
- `displayConfig.js` — Async Mutter DisplayConfig controller and EDID checks
- `apply-once.js` — Standalone CLI entry point sharing `displayConfig.js`
- `tests/` — Isolated backend, UI, and CLI regression tests

Run the test suite (requires `gjs`, `node`, `dbus-run-session`, and `timeout`):

```bash
sh tests/run.sh
```

Issues and pull requests are welcome. When reporting a bug, please include your GNOME Shell / Mutter version, GPU/monitor model, reproduction steps, and relevant `journalctl` output.

## License

[GPL-2.0-or-later](LICENSE) — see [COPYING.md](COPYING.md) for details.
