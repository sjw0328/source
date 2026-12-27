<img src="https://raw.githubusercontent.com/sjw0328/source/main/docs/banner.svg" width="100%" alt="OMEGA X. Windows responsiveness tool.">

<div align="center">

**A Windows responsiveness tool.**

By [Juwon Seo](https://github.com/sjw0328) · [User guide](docs/USER_GUIDE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Korean](https://github.com/sjw0328/source/blob/main/README.ko.md)

[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-111111?style=flat-square)](https://github.com/sjw0328/source#requirements)
[![Python](https://img.shields.io/badge/Python-3.10%2B-111111?style=flat-square)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-111111?style=flat-square)](https://github.com/sjw0328/source/blob/main/LICENSE)
[![OpenSSF Baseline](https://www.bestpractices.dev/projects/15412/baseline)](https://www.bestpractices.dev/projects/15412)
[![Profile](https://img.shields.io/badge/Profile-pinnn.me-111111?style=flat-square)](https://pinnn.me/@seodes105)

</div>

OMEGA X gives CPU and disk priority to the app you are using and eases off background apps (EcoQoS power saving, lower memory priority). Most changes are designed to be reverted when you turn the feature off or exit the app (see "Cautions" for the exceptions).

- The numbers on screen are measured on your PC. Neither their accuracy nor a performance gain is guaranteed.
- The developer does not run a server that collects data. The app connects to GitHub to check for and download updates; the information sent to GitHub in that process (IP address, a User-Agent with the app version, etc.) is subject to GitHub's policies.

## Boost modes

<table>
<tr>
<th width="250" align="left">Mode</th>
<th width="500" align="left">What it does</th>
<th width="250" align="left">Administrator rights</th>
</tr>
<tr><td><b>Safe boost</b></td><td>Puts the current app first, saves CPU and power on unused apps, light cleanup when memory is low</td><td>Not needed</td></tr>
<tr><td><b>Max boost</b></td><td>All of the above, plus adjustments for the type of app in use, disk and audio priority, high performance power plan</td><td>Recommended</td></tr>
</table>

## Requirements

- Windows 10 1607 or later (some features such as EcoQoS need Windows 11 22H2 or later)
- Python 3.10 or later
- Some features such as max boost need administrator rights (requested through UAC only when needed)

## Run

```
pip install -r requirements.txt
python dsafg.py
```

`version.txt` must be in the same folder as `dsafg.py`. If it is missing or malformed, the app does not start, by design.

How to use each feature: [docs/USER_GUIDE.md](docs/USER_GUIDE.md)

<details>
<summary><b>Build (PyInstaller)</b></summary>
<br>

```
pip install pyinstaller
pyinstaller --onefile --windowed --name OMEGA_X --add-data "version.txt;." dsafg.py
```

Without `--add-data "version.txt;."` the built EXE does not start. Check the build with:

```
dist\OMEGA_X.exe --selftest=result.txt;<version from version.txt>
```

The build is fine if the first line of `result.txt` is `OK`.

</details>

## Cautions

- This program changes Windows settings and processes. Back up important data before using it.
- After a crash, a forced exit or a power loss, some changes may remain. The app tries to revert them on the next start, but this is not guaranteed.
- Changes that are not reverted: turning off GameDVR (game recording), and actions you run yourself: deleting temporary files, emptying the recycle bin, removing startup programs, ending processes.
- The anti-cheat of some online games may treat priority changes as abnormal behavior.
- The app is not code signed, so SmartScreen may show a warning.

## Disclaimer

This software is provided "AS IS", without any express or implied warranty, including merchantability, fitness for a particular purpose and freedom from defects. All risk and responsibility arising from its use lies with the user. To the maximum extent permitted by applicable law, the copyright holder is not liable for any direct, indirect, incidental or consequential damages (including data loss, system failure and account sanctions) arising from the use of or inability to use this software. See sections 15 and 16 of the GPL for details.

## Bug reports and contributions

- Bugs and suggestions: GitHub Issues (attach your Windows version and `%APPDATA%\OMEGA_X\error.log`)
- Security vulnerabilities: [SECURITY.md](SECURITY.md)
- How to contribute: [CONTRIBUTING.md](CONTRIBUTING.md)

## License

Copyright (C) 2026 Seo Juwon / OMEGA SYSTEMS

[GNU General Public License v3.0 or later](LICENSE) (SPDX: `GPL-3.0-or-later`).
You are free to use, modify and redistribute it, including commercially. When you distribute it, you must provide it under the same GPL terms together with the complete source code.

Third-party libraries and their licenses: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

Contact: https://pinnn.me/@seodes105
