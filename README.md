<p align="center">
  <img src="main-ui.png" alt="Shelby Recovery Tool for Linux" width="820" />
</p>

<h1 align="center">Shelby Recovery Tool — Linux</h1>

<p align="center">
  MediaTek flashing and recovery utility for Linux x64.<br />
  Scatter and preloader handling, DA operations, partition read and write.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Linux%20x64-FCC624?style=flat-square" alt="Linux x64" />
  <img src="https://img.shields.io/badge/version-1.0.0_trial-orange?style=flat-square" alt="Version 1.0.0 trial" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#usage">Usage</a> &nbsp;·&nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

---

## Overview

Shelby Recovery Tool is a MediaTek-focused flashing and recovery application for
64-bit Linux desktops. It provides an SP Flash Tool-style workflow — scatter
firmware, Download Agent selection, preloader handling and partition operations
— together with ADB, Fastboot, GSI and Meta modes in a single window.

> This is a trial build. Expect rough edges, and report issues with the log
> output attached.

## Features

- MediaTek flash, read-back and erase through a Download Agent.
- Scatter file and preloader support, including preloader backup detection.
- Auth file support (`SvX.auth`) for protected chipsets.
- Partition-level read and write with size and status reporting.
- Automatic device detection in BROM and Preloader modes.
- Backend modes: Flashtool, ADB, Fastboot, GSI Flash and Meta.
- Built-in driver manager, theme selection and a live log console.

## Repository layout

| Path | Contents |
| --- | --- |
| `Shelby-Recovery-Tool-1.0.0-linux-x64/` | Application bundle: launcher, Electron runtime, locales and resources |
| `main-ui.png` | Interface screenshot |

## Setup

### Requirements

- A modern 64-bit Linux desktop distribution (x86-64).
- MediaTek USB drivers — see the in-app **Drivers** menu.
- A scatter file, preloader and DA that match the target chipset exactly.

### Installation

The application bundle is committed in this repository:

```bash
cd Shelby-Recovery-Tool-1.0.0-linux-x64
chmod +x shelby-recovery-tool
./shelby-recovery-tool
```

If Electron reports a sandbox error on a distribution without unprivileged user
namespaces, launch it with `--no-sandbox`.

The same bundle is published as
`Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz` on [Releases](../../releases).

## Usage

1. Load the scatter file and preloader under **Scatter & Preloader**.
2. Select the DA and auth files under **Connection**.
3. Choose an operation: flash, read back, erase or auth bypass.
4. Connect the device in BROM or Preloader mode; detection is automatic.
5. Monitor the **LOG** panel. `STOP` cancels the current wait or operation.

## Troubleshooting

Open an [issue](../../issues) with the log output from the in-app **LOG** panel,
the target chipset, the operation attempted, and the scatter, DA and auth files
in use.

## Credits

- Main developer: BeruCrypt00
- Co-developer: Shelby
- Linux testing: Dev_Null10 and leomarleomar

## Warning

Flashing or erasing partitions can brick a device when the scatter, preloader or
DA files do not match the chipset and model. Keep a copy of
`preloader_backup` and verify every file before writing.

## License

MIT — see [LICENSE](LICENSE).
