<div align="center">

<img src="https://n8sdr1.github.io/SDRLoggerPlus/logo.png" width="120" alt="SDRLoggerPlus logo">

# SDRLoggerPlus

**Modern, cross-platform amateur radio logging — a fast .NET backend behind a React UI of drag-and-drop, dockable panels. Logbook, DX cluster, 3D globe & maps, award progress, rig & rotator control, panadapter, and AI talk points, all updating in real time.**

[![Platform](https://img.shields.io/badge/platform-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-0078D6)](Installation)
[![Latest release](https://img.shields.io/github/v/release/N8SDR1/SDRLoggerPlus?label=latest&color=2f81f7)](https://github.com/N8SDR1/SDRLoggerPlus/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/N8SDR1/SDRLoggerPlus/total?color=success)](https://github.com/N8SDR1/SDRLoggerPlus/releases)
![Built with](https://img.shields.io/badge/.NET%2010-React%20%C2%B7%20Electron-512BD4)
![License](https://img.shields.io/badge/license-MIT-blue)

<a href="https://n8sdr1.github.io/SDRLoggerPlus/"><img src="https://n8sdr1.github.io/SDRLoggerPlus/app-hero.jpg" width="920" alt="SDRLoggerPlus running live — logbook, DX cluster, 3D globe, panadapter, meters and QRZ profile"></a>

<sub>SDRLoggerPlus running live — logbook, DX cluster, 3D globe, panadapter, meters and QRZ profile. **[See the full tour →](https://n8sdr1.github.io/SDRLoggerPlus/)**</sub>

</div>

> ### ⬇️ [**Download the latest release →**](https://github.com/N8SDR1/SDRLoggerPlus/releases/latest)
> Windows **NSIS installer**, macOS **DMG**, or Linux **AppImage** — grab the one for your OS, run it, then set your callsign under **Settings → Station**.

**New here? Start with one of these:**
🚀 **[Quick Start](Quick-Start)**  ·  💾 **[Installation](Installation)**  ·  💻 **[PC Requirements](PC-Requirements)**  ·  📻 **[Supported Radios](Supported-Radios)**  ·  ✅ **[Feature Status](Feature-Status)**

---

## What SDRLoggerPlus is

A modern desktop amateur-radio **logger** for **Windows, macOS, and Linux**. It pairs a
fast .NET 10 backend with a React UI of drag-and-drop, dockable panels, so you can lay out
exactly the station dashboard you want — logbook, DX cluster, maps, award progress, rig and
rotator control, and more — all updating in real time. Its headline trick is the **Lyra
Combo Link**: a deep two-way tie-in with the
[Lyra SDR console](https://github.com/N8SDR1/Lyra-SDR-cpp) over the same TCI connection you
already use.

## Runs on

| OS | Status |
|---|---|
| **Windows 10 / 11 (64-bit)** | ✅ Supported |
| **macOS (Apple Silicon)** | ✅ Supported |
| **Linux (AppImage)** | ✅ Supported |

## Radio support at a glance

| Connection | What it does |
|---|---|
| **TCI** — Lyra / Thetis / SunSDR | Tune + read, and drives the **panadapter** + S-meter. The richest link, and what the Lyra Combo rides. |
| **Hamlib** (Icom / Yaesu / Kenwood / …) | Universal CAT, **bundled — nothing to install**. Pick your radio by the name on its front panel and the settings are filled in. Tune + read; no panadapter. |
| **flrig** | XML-RPC bridge to flrig's rig database. Tune + read; no panadapter. |
| **FlexRadio** | Native FlexRadio 6000-series (SmartSDR), **auto-discovered** on the LAN — connects alongside SmartSDR, follows the active slice, and reconnects automatically. Tune / mode / PTT / split (control-only, LAN-only). |

More than one can run at once. Full detail on **[Supported Radios](Supported-Radios)**.

## At a glance — what it does

✅ Dockable **logbook** with live callsign lookup, a DXCC band and mode glance in Log Entry, ADIF import/export + file monitor ·
✅ Real-time **DX cluster** (up to 4), RBN band-openings, SpotHole, Hot List with voice ·
✅ Interactive **2D map** and **3D globe** with beam headings · ✅ **Panadapter** + meters
(TCI) · ✅ Awards for **DXCC, WAS, WAZ, WPX, WAC, 5-band, VUCC, POTA, IOTA** ·
✅ **FT8 / FT4** decode monitoring, **Digital Decode Alerts** + **Grid Tracker** ·
✅ **WSJT-X / JTDX** auto-log (two sources), **LoTW / Club Log / HRDLog / PSK Reporter** ·
✅ **Contest suite** — rule-aware ARRL / CQ contest logging with live dupe/score ·
✅ **POTA** + **satellite** modes · ✅ **weather alerts** · ✅ **AI talk points** (free /
local providers) · ✅ **QRV Board** (opt-in presence and QSO totals, with Last worked, each off until you turn it on) ·
✅ the **Lyra Combo Link**.

See the full checklist on **[Feature Status](Feature-Status)**.

## ⭐ The Lyra Combo Link

The headline feature — a deep two-way link with **[Lyra](https://github.com/N8SDR1/Lyra-SDR-cpp)**
(our sibling SDR console) that rides the *same TCI connection* you already use. No bridge app,
no extra setup. Grab a call in Lyra's CW decoder and it lands in the Log Entry + fires the
callbook lookup; the resolved name flows back to Lyra's CW macros; a `{LOG}` macro logs the QSO
from Lyra; band / mode / frequency / spots stay in sync; and the **S** of your RST-Rcvd fills
automatically from the shared signal meter.

Turn it on in Lyra: **Settings → Network → TCI server → "SDRLogger+ Combo"**. SDRLogger+ shows
a `● Lyra Combo` badge while linked.

**[Full details on the Lyra Combo Link →](Lyra-Combo-Link)**  ·  Lyra: 🌐 [landing page](https://n8sdr1.github.io/Lyra-SDR-cpp/) · 📦 [GitHub](https://github.com/N8SDR1/Lyra-SDR-cpp)

## 📶 FT8 / FT4 — decodes, alerts & grid tracking

*New in **v2.3.0 "Vega+"**.* Native digital-mode tools that read the live decode stream
from **WSJT-X / JTDX / MSHV** — no JTAlert or GridTracker alongside. The **Digital Decodes**
panel colours every decode by what it would give you (new DXCC / band / zone / grid) with
Needed-only, CQ-only, and **CQ type** filters (POTA, SOTA, DX, 070), and **double-click answers a CQ**. **Digital Decode Alerts**
sound / speak / pop only for geo-scoped award needs (*"needed grids, North America, 20m"*).
The **Grid Tracker** map fills in worked (green), needed (red), and live (cyan) grids as you
operate. Your DX Call flows straight into the Log Entry, callbook lookup, and map.

**[Full details on Digital Modes →](Digital-Modes)**

## 🛰️ Satellites — hands-free passes

*New in **v2.9.0 "Altair"**.* With a **CSN Technologies S.A.T.** controller, the Log Entry
auto-fills satellite, band and up/downlink frequency & mode, and writes the ADIF fields LoTW
needs — following the live Doppler-corrected frequency on screen while **logging the nominal**
one. The **S.A.T. Web** panel docks your controller's *own* web interface inside the app: next
passes, pick a satellite to track, TLE and frequency-database updates, rotator and pass log.

Turn on **Follow the controller** and it runs itself: SDRLoggerPlus arms as AOS comes inside
your lead time, switches the Log Entry to **SAT**, hands rig control to the controller for the
pass, then releases everything after LOS. Clicking **Activate** yourself always wins.

## 🏆 Contesting — the contest suite

*New in **v2.6.0 "Vega+"**.* A rule-aware contest logger built in, for the **ARRL and CQ
majors** (CQ WW / WPX / 160 / RTTY, ARRL DX / Sweepstakes / 10 m / 160 m / RTTY Roundup /
Field Day, NAQP, NA Sprint and more). Pick a contest and it drives the **exchange fields**
(per contest *and* per worked station), **live dupe** flagging, **serials**, **multipliers**
and a **running score** — with **Contest Entry**, **Score**, **Multipliers** and **Bandmap**
panels, plus a one-click **Contest** starter layout. Built-ins are read-only; clone one to
customise. Export **Cabrillo** when you're done.

> 🧪 **Multi-operator networked logging — new in v2.11.0, early testing.** Share one live log across
> several stations (shared dupe/score, offline-tough, coordination panel, USB failover copy). A **beta
> feature** — works and tested, but not yet proven at scale, so shake it out on a practice run before a
> critical contest. See [Contesting → Multi-operator networked logging](Contesting#multi-operator-networked-logging).

**[Full details on Contesting →](Contesting)**

## QRV Board — who is on the air

*New in **v2.15.1 "Deneb"**.* Optional, and **off until you turn it on**.

**Settings → QRV Board → Share that I am QRV** publishes the station callsign already stored under **Settings → Station**. While it is on, Logger sends a heartbeat to `https://qrvsdr.cc/v1/` with `"app": "Logger"`, your callsign, band, and mode. The **QRV** panel (**Add Panel → QRV**) has the same switch and lists who else is on the board.

A heartbeat goes out only when a radio is connected and the dial is on a band the board accepts. Turning the switch off, disconnecting the radio, changing the callsign, or quitting sends QRT.

This sends presence only. Exact frequency (Hz), TCI spots, operator notes, and the log (QSO / ADIF) stay on this computer. See **About → Help → QRV Board** in the app.

**Share QSO totals** (*v2.15.2*) is a second switch on that same page, also off until you turn it on, and separate from presence. While it is on, Logger posts a replacement snapshot to `https://qrvsdr.cc/v1/qso.php` with `"app": "Logger"` and the install key from a presence heartbeat. The snapshot is the ISO week (Monday 00:00 UTC), the month, and the year, each split into voice, CW, and digital. As of v2.15.4, every non-contest contact already in the log counts, including an ADIF monitor import, ADIF-over-UDP, and a manual ADIF import. A radio stamp is not required. Contest contacts stay out. As of v2.15.5, Share QSO totals also includes the newest counted contact’s call for the UTC week, month, and year. The board shows that as Last worked. One call per period. It fills from the log already there. The next counted contact replaces it. Contest contacts cannot become that call. Turning the switch off sends one snapshot of zeros and clears that call. It does not upload individual QSOs or ADIF, and there is nothing new to upload to Hostinger.

## AI talk points — free & local options

Focus a callsign and SDRLoggerPlus can generate friendly conversation starters from their QRZ
profile and your past QSOs. You're not locked to a paid key: **Ollama** (runs locally, no key),
**Google Gemini**, **Groq** and **OpenRouter** (free tiers), plus OpenAI, Anthropic, or a custom
endpoint. Pick a provider under **Settings → Chat AI** and choose a model from the list, which
loads live from the provider. See **About → Help → AI Talk Points** in-app for the Ollama
walkthrough.

---

## Documentation

- 🚀 **[Quick Start](Quick-Start)** — installed to your first logged QSO in a few minutes.
- 💾 **[Installation](Installation)** — Windows / macOS / Linux, step by step.
- 💻 **[PC Requirements](PC-Requirements)** — CPU / GPU / resolution for the best experience.
- 📻 **[Supported Radios](Supported-Radios)** — TCI, Hamlib, flrig, FlexRadio.
- 📶 **[Digital Modes — FT8 / FT4](Digital-Modes)** — decodes, CQ modifiers, alerts & grid tracking.
- 📒 **[Logbook](Logbook)** — Log History, the History switch, QRZ Profile, Edit QSO, Club Log token setup.
- 🏆 **[Contesting](Contesting)** — the rule-aware contest suite.
- ✅ **[Feature Status](Feature-Status)** — the full feature checklist.
- 📖 **In-app Help Guide** — the full manual is built into the app: **About → Help**.
- ❓ **[Troubleshooting](Troubleshooting)**

## Links

- **[Releases](https://github.com/N8SDR1/SDRLoggerPlus/releases)** — installers + release notes
- 💬 **[Discord](https://discord.gg/r3Cuj5NA9p)** — community help & support chat
- **[Report a bug / request a feature](https://github.com/N8SDR1/SDRLoggerPlus/issues)**
- **[README](https://github.com/N8SDR1/SDRLoggerPlus/blob/v2-alpha/README.md)** — features + build from source
- **[Landing page](https://n8sdr1.github.io/SDRLoggerPlus/)** · **[Changelog](Changelog)**
- **License:** MIT

---

*SDRLoggerPlus is built by Rick Langford (N8SDR) and Brent Crier (N9BC). It continues the SDRLogger+ project and builds on Log4YM by Brian Keating (EI6LF). 73.*
