<p align="center">
  <img src="main-ui.png" alt="Shelby Recovery Tool for Linux: device information, connection, scatter and preloader, log and partition table" width="860" />
</p>

<h1 align="center">Shelby Recovery Tool — Linux</h1>

<p align="center">
  MediaTek flashing and recovery utility for Linux x64.<br />
  Scatter and preloader handling, Download Agent operations, partition read and write.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Linux%20x64-FCC624?style=flat-square" alt="Linux x64" />
  <img src="https://img.shields.io/badge/version-1.0.0%20trial-orange?style=flat-square" alt="Version 1.0.0 trial" />
  <img src="https://img.shields.io/badge/runtime-Electron-47848F?style=flat-square" alt="Electron" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#download">Download</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#troubleshooting">Troubleshooting</a> &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

---

## Overview

Shelby Recovery Tool is a MediaTek-focused flashing and recovery application for
64-bit Linux desktops. It provides an SP Flash Tool-style workflow — scatter
firmware, Download Agent selection, preloader handling and partition operations —
together with ADB, Fastboot, GSI and Meta modes in a single window.

> **Trial build.** This is the first public Linux build. Expect rough edges, and
> report issues with the log output attached.

## Features

- MediaTek flash, read-back and erase through a Download Agent.
- Scatter file and preloader support, including preloader backup detection.
- Auth file support (`SvX.auth`) for protected chipsets.
- Partition-level read and write with size and status reporting.
- Automatic device detection in BROM and Preloader modes.
- Backend modes: Flashtool, ADB, Fastboot, GSI Flash and Meta.
- Built-in driver manager, theme selection and a live log console.
- Partition table with size, region, status and per-row selection.

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz`](https://github.com/Shelby746/shelby-recovery-tool-linux-version/releases/download/v1.0.0-trial/Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz) | 80.3 MB | `1526bf661988feed0293a7600123a517cb24e9ef5ccc0f4989e379ee41edd84f` |

The same bundle is also committed in this repository.

### Verify a download

```bash
sha256sum Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz
```

## Setup

### Requirements

- A modern 64-bit Linux desktop distribution (x86-64).
- MediaTek USB drivers — see the in-app **Drivers** menu.
- A scatter file, preloader and DA that match the target chipset exactly.
- A USB data cable.

### Install from the release

```bash
tar -xf Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz
cd Shelby-Recovery-Tool-1.0.0-linux-x64
chmod +x shelby-recovery-tool
./shelby-recovery-tool
```

If Electron reports a sandbox error on a distribution without unprivileged user
namespaces, launch it with `--no-sandbox`.

### Run from a clone

The launcher in the committed bundle is stored with Git LFS. Fetch it before the
first run:

```bash
git clone https://github.com/Shelby746/shelby-recovery-tool-linux-version.git
cd shelby-recovery-tool-linux-version
git lfs install
git lfs pull
cd Shelby-Recovery-Tool-1.0.0-linux-x64
chmod +x shelby-recovery-tool
./shelby-recovery-tool
```

The release tarball ships the bundle directly, so the LFS step only applies to a
clone.

## Usage

1. Load the scatter file and preloader under **Scatter & Preloader**.
2. Select the DA and auth files under **Connection**.
3. Choose an operation: flash, read back, erase or auth bypass.
4. Connect the device in BROM or Preloader mode; detection is automatic.
5. Monitor the **LOG** panel. `STOP` cancels the current wait or operation.

The status bar reports the current stage, the selected port and elapsed time. The
partition table marks each row as included or excluded before a write.

## Repository layout

| Path | Contents |
| --- | --- |
| `Shelby-Recovery-Tool-1.0.0-linux-x64/` | Application bundle: launcher, Electron runtime, `app.asar`, locales, bundled `adb`, `fastboot` and `antumbra` |
| `main-ui.png` | Interface screenshot used above |
| `CONTRIBUTING.md` | Contribution notes |
| `bug_report.md` | Bug report template |
| `LICENSE` | MIT license |

The repository publishes the application bundle. It does not contain the
unpacked application source.

## Troubleshooting

### The app exits with a sandbox error

Some distributions disable unprivileged user namespaces. Launch with:

```bash
./shelby-recovery-tool --no-sandbox
```

### The phone is not detected

- Confirm the USB data cable and port.
- Install the MediaTek USB driver for the distribution, or use the in-app
  **Drivers** menu where available.
- Connect the target in BROM or Preloader mode after the app is waiting.
- A phone in normal Android mode appears only in the ADB and Fastboot modes, not
  in the MediaTek flash flow.

### The DA or auth file is rejected

The DA, auth file, scatter and preloader must match the chipset. `SvX.auth` files
are chipset-specific. The device's own error text appears in the **LOG** panel.

### Permission denied on the USB device

Add a udev rule for the MediaTek vendor ID (`0e8d`), or run the tool with the
permissions recommended by the distribution's MediaTek driver package. Avoid
running the whole desktop session as root.

## FAQ

<details>
<summary>Is this the same tool as the Windows build?</summary>

It is the same MediaTek flash workflow packaged for Linux. The Windows desktop
build is <a href="https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source">Shelby Recovery Tool 2.2</a>.
</details>

<details>
<summary>Does it need an installer?</summary>

No. The release is a `.tar.xz` bundle. Extract it and run the launcher.
</details>

<details>
<summary>Why is Git LFS involved?</summary>

The launcher binary in the committed bundle exceeds the normal Git object limit
and is stored through Git LFS (177.7 MB). A clone without `git lfs pull` leaves a
pointer file behind.
</details>

<details>
<summary>Is the source published?</summary>

This repository publishes the application bundle and its documentation. The
unpacked application source is not part of this repository.
</details>

<details>
<summary>Can I use it on ARM or a 32-bit system?</summary>

No. The bundle targets x86-64 Linux only.
</details>

## Credits

- Main developer: BeruCrypt00
- Co-developer: Shelby
- Linux testing: Dev_Null10 and leomarleomar

## Warning

Flashing or erasing partitions can brick a device when the scatter, preloader or
DA files do not match the chipset and model. Keep a copy of
`preloader_backup` and verify every file before writing. Do not disconnect USB
during a flash.

## Related builds

| Build | Platform | Where |
| --- | --- | --- |
| Shelby Recovery Tool 2.2 | Windows x64 | [Python and PySide6 desktop application](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source) |
| Shelby Recovery Tool 2.0 | Android | [Trial APK](https://github.com/Shelby746/shelby-recovery-tool-android) |
| Shelby Recovery ADB Tool 1.9 | Android | [Source and signed APKs](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code) |
| SHELBY VIBECODER 02 | Windows x64 | [Desktop agent console](https://github.com/Shelby746/Shelby-VibeCode-21) |

## License

MIT — see [LICENSE](LICENSE).
