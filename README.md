# Guitar processor: ready-to-use files

Ready-to-use programs for a guitar processor built on Teensy 4.1 and ESP32. The source code
is private.

| Folder | What it is | File |
|---|---|---|
| `teensy/` | audio board firmware (Teensy 4.1) | `teensy41-nam-ctl.hex` |
| `esp/` | control board firmware (ESP32) | `esp-ctl.bin` |
| `pc-app/` | Windows application | `pc-app.exe` |

Each version has its own folder, for example `pc-app/1.0.0/pc-app.exe`. A published file never
changes: a different build gets a different version. The parts are versioned independently.

## Which version is the latest

See [`latest.json`](latest.json). For each part it gives the version, the path to the file
(`file`), its size, SHA-256, date and changes (`notes`). `min_pc_app` is the oldest `pc-app`
version that can control this firmware. If `latest.json` is missing, nothing has been released yet.

To download a file, open it here and click "Download raw file", or use this address:

```text
https://raw.githubusercontent.com/valiknet18/guitar-firmware-releases/main/<file>
```

To check a download in PowerShell, compare the result with `sha256`:

```powershell
(Get-FileHash -Algorithm SHA256 .\pc-app.exe).Hash.ToLower()
```

`pc-app.exe` is not digitally signed, so Windows may show a warning.

## Licenses

Third-party code and its licenses: [`THIRD-PARTY.txt`](THIRD-PARTY.txt) and the
[`LICENSES/`](LICENSES/) folder.
