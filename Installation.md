# Installation

SDRLoggerPlus ships as a desktop app for **Windows, macOS, and Linux**. Everything is
bundled — the .NET backend and Hamlib are packaged inside the installer, so there's nothing
else to set up.

## Download

Grab the latest build for your OS from the **[Releases page](https://github.com/N8SDR1/SDRLoggerPlus/releases/latest)**:

| OS | File |
|---|---|
| **Windows 10 / 11 (64-bit)** | `SDRLoggerPlus-X.Y.Z-win-x64.exe` |
| **macOS (Apple Silicon)** | `SDRLoggerPlus-X.Y.Z-mac-arm64.dmg` |
| **Linux** | `SDRLoggerPlus-X.Y.Z-linux-x86_64.AppImage` |

## Windows

1. Run **`SDRLoggerPlus-X.Y.Z-win-x64.exe`**.
2. If SmartScreen warns about an unrecognized app, click **More info → Run anyway** (the build isn't code-signed yet).
3. Launch **SDRLoggerPlus** from the Start menu.

## macOS

1. Open the **`.dmg`** and drag **SDRLoggerPlus** to Applications.
2. First launch: right-click the app → **Open** (the build isn't notarized yet), then confirm.

## Linux

1. Make the AppImage executable: `chmod +x SDRLoggerPlus-X.Y.Z-linux-x86_64.AppImage`
2. Run it: `./SDRLoggerPlus-X.Y.Z-linux-x86_64.AppImage`

## First run

1. Open **Settings** (⚙) → **Station** and set your **callsign**, name, and grid.
2. Add a callbook under **Settings → Web Logbooks → QRZ** (or HamQTH) for auto-fill.
3. Connect a radio from the **Rig** panel — see **[Supported Radios](Supported-Radios)**.

Then follow the **[Quick Start](Quick-Start)** to log your first QSO.

## Updates

SDRLoggerPlus has a **built-in auto-updater** — it checks on startup and offers new releases,
installing in place. You can also check manually from the app menu, or just download the
latest installer from the Releases page any time.

## Run from source

Developers can build and run from source — see the
**[README](https://github.com/N8SDR1/SDRLoggerPlus/blob/v2-alpha/README.md)** for the .NET 10
+ Node toolchain and the dev/build commands.

---

**See also:** [Quick Start](Quick-Start) · [Supported Radios](Supported-Radios) · [Troubleshooting](Troubleshooting)
