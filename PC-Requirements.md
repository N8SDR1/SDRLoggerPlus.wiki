# PC Requirements

SDRLoggerPlus is a cross-platform desktop app (a .NET 10 backend behind a Chromium/React
front end). It's **not demanding** — it runs comfortably on modest, even fairly old,
hardware, and **integrated graphics are fine**. The one part that leans on the GPU is the
**3D globe** (hardware-accelerated WebGL); everything else is light.

> **Operating system:** Windows 10 / 11 (64-bit) · macOS (Apple Silicon) · Linux (AppImage,
> modern 64-bit distro). See **[Installation](Installation)**.

## The three tiers

| Component | 🟢 Minimum | 🔵 Recommended | 🟣 Best experience |
|---|---|---|---|
| **Operating system** | Windows 10 64-bit · macOS 12+ (Apple Silicon) · a recent 64-bit Linux | Windows 11 / macOS 13+ / current Linux | Windows 11 / latest macOS / current Linux |
| **CPU** | Any dual-core from ~2014 on (Intel Haswell, AMD Ryzen, Apple M1) | Quad-core — Intel 8th-gen+ / Ryzen 3000+ / Apple M1+ | 6-core+ — Intel 12th-gen / Ryzen 5000+ / Apple M2+ |
| **Memory** | 4 GB | 8 GB | 16 GB+ |
| **Storage** | ~500 MB free (SSD recommended) | SSD | NVMe SSD |
| **Display** | 1366 × 768 | **1920 × 1080** (Full HD) | 1440p / 4K, or dual-monitor |
| **Network** | Internet for callbook / cluster / spots / maps / weather | Broadband | Broadband |

## Graphics / video — for the 3D globe

The **3D globe** renders with **WebGL 2** and is hardware-accelerated on essentially any GPU
made in the last decade — including integrated. It runs fine on the Minimum tier at 1080p.
A slightly stronger GPU (or Apple Silicon) is what keeps the globe **buttery smooth at
1440p / 4K with every overlay on at once** (spots + arcs, lightning, satellites, day/night
terminator, gray line, aurora, PSK-Reporter coverage). The **panadapter** (TCI) draws on a
2D canvas and is light on any machine.

| GPU tier | 🟢 Minimum | 🔵 Recommended | 🟣 Best experience |
|---|---|---|---|
| **Capability** | Any **WebGL 2** GPU (integrated OK) | Modern integrated or entry dedicated | Dedicated GPU (or Apple Silicon) |
| **NVIDIA** | GeForce GT 700-series+ | GTX 1050 / 1650+ | RTX 20 / 30 / 40-series |
| **AMD** | Radeon HD 7000 (GCN)+ / integrated | RX 500 / Vega / RDNA | RX 6000 / 7000 (RDNA 2/3) |
| **Intel** | HD Graphics 4000+ / UHD | Iris Xe / Arc | Arc A-series |
| **Apple** | Any Apple Silicon (M1) | M1 / M2 | M2 Pro / M3+ |

*If the 3D globe ever stutters on older integrated graphics, it's just that one panel — you
can undock or close it and the rest of the dashboard is unaffected.*

## Resolution & screen — the biggest quality-of-life factor

SDRLoggerPlus is a **dockable, multi-panel** dashboard — the more screen you have, the more
you can see at once. **1920 × 1080 is the sweet spot** for a comfortable layout (logbook +
cluster + map + rig, etc.). At **1440p or 4K**, or across **two monitors**, you can keep the
logbook, DX cluster, 3D globe, panadapter, meters, and QRZ profile all visible together —
which is where the app really shines. Save arrangements as **layout presets**
(Settings → Appearance) and switch between, say, a casual-logging layout and a DX-pileup one.

## What the higher tiers actually buy you

The app runs great on the Recommended spec. The extra CPU/GPU/screen in **Best experience**
isn't about *whether* it runs — it's about running *everything at once* smoothly: a busy DX
cluster, the live panadapter + waterfall, and the 3D globe with all overlays lit up, spread
across a big or multi-monitor desktop.

---

**See also:** [Installation](Installation) · [Supported Radios](Supported-Radios) · [Feature Status](Feature-Status)
