# Welcome to the SDRLogger+ Wiki

Welcome to the SDRLogger+ Wiki — your complete reference guide for installation, configuration, and getting the most out of your ham radio logging experience.

---

## What is SDRLogger+?

SDRLogger+ is a modern, web-based ham radio contact logger designed for operators using Software Defined Radios (SDRs) with TCI-capable software like Thetis. It runs locally on your Windows PC and presents a clean, responsive interface in your browser — no cloud account required, no monthly fees, just logging that works the way you do.

Built around real-time radio integration, SDRLogger+ automatically pulls your frequency, mode, and band from your SDR software as you operate. It connects to QRZ.com and HamQTH for callsign lookups, supports LoTW, Club Log, and QRZ logbook uploads, includes a built-in CW decoder and keyer with support for TCI, WinKeyer hardware keyers (K1EL WKmini/WK2/WK3/WKUSB), handles digital mode QSOs from WSJT-X and friends, and supports POTA activations with a dedicated, separate log database. **As of v1.05, SDRLogger+ also features full integration with the CSN Technologies S.A.T. satellite controller** — live AZ/EL tracking, Doppler-corrected frequencies, real-time QSO push, and one-click log fetch. The new **Awards Dashboard** tracks DXCC, WAS, WAZ, and WPX progress with worked status, filters, and band/mode breakdowns. The flrig integration provides bidirectional band and mode control — selecting a band or mode in SDRLogger+ pushes the change to your radio automatically. ITU Region awareness triggers a toast warning when your VFO strays outside the amateur allocation for your region. If you run into a problem, the built-in Debug & Diagnostics section can generate a one-click report with rig status, settings, and the last 200 log events to help diagnose the issue.

> **73 de N8SDR** — Built by hams, for hams.

---

## Quick Navigation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Download, install, first run, upgrade, uninstall, run from source |
| [Settings Guide](Settings-Guide) | Complete reference for every settings panel and option |
| [CW Keyer & Decoder](CW-Keyer-and-Decoder) | CW waterfall, decoder, sending, macros, WinKeyer setup, auto-log |
| [Digital Modes](Digital-Modes) | WSJT-X, JTDX, MSHV, VarAC, Log4OM integration |
| [DX Cluster](DX-Cluster) | Cluster setup, solar data, band conditions, spotting |
| [POTA Activation Mode](POTA-Activation-Mode) | Parks on the Air dedicated logging and ADIF export |
| [Satellite Mode](Satellite-Mode) | 🛰 CSN Technologies S.A.T. controller integration |
| [Awards](Awards) | 🏆 DXCC, WAS, WAZ, and WPX award tracking dashboard |
| [Rotator Control](Rotator-Control) | PstRotator and HamLib rotctld integration |
| [Troubleshooting](Troubleshooting) | Common issues and fixes for every subsystem |
| [Changelog](Changelog) | Version history and release highlights |

---

## System Requirements

| Requirement | Details |
|-------------|---------|
| **Operating System** | Windows 10 or Windows 11 (64-bit) |
| **Browser** | Any modern browser (Chrome, Firefox, Edge recommended) |
| **Disk Space** | ~50 MB for the application; log database grows with use |
| **Network** | Local network only — no internet required for core logging |
| **Python** | Not required for the installed (standalone) version |
| **SDR Software** | Thetis (for TCI integration) or any rigctld/flrig-supported rig |
| **WinKeyer** | Optional — K1EL WKmini, WK2, WK3, or WKUSB for hardware CW keying |

> **Note:** If you are running SDRLogger+ from source, Python 3.10+ is required. See the [Installation](Installation) page for details.

---

## Download

Get the latest release installer from:

**[https://github.com/N8SDR1/SDRLoggerPlus/releases/latest](https://github.com/N8SDR1/SDRLoggerPlus/releases/latest)**

---

## Community

Join the SDRLogger+ community on Fluxer for support, tips, and to connect with other operators:

**[https://fluxer.gg/7UNSp5nW](https://fluxer.gg/7UNSp5nW)**

---

> Built by hams, for hams — **73 de N8SDR**