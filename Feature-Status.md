# Feature Status

Everything below is shipped and working in the current release, on **Windows, macOS, and
Linux**. The full operator's manual is built into the app under **About → Help**.

> **Legend:** ✅ working now

## Logging

- ✅ Dockable, drag-and-drop **panel layout** with saved named workspaces
- ✅ Quick **Log Entry** with live callsign lookup; General / **POTA** / **SAT** modes
- ✅ Full searchable **logbook / history** with filtering
- ✅ **ADIF import & export**, plus an **ADIF file monitor** that auto-imports new QSOs from other programs (VarAC, MSHV, …) — Browse to the files or paste their paths
- ✅ **QRZ.com** profile lookups and callsign images
- ✅ **cty.dat** (AD1C) fallback for country + approximate coordinates
- ✅ **ITU out-of-band** warnings; **Hot List** with text-to-speech alerts

## Radio & station control

- ✅ **TCI** (Lyra / Thetis / SunSDR) with **panadapter** and meters
- ✅ **Hamlib** universal CAT (bundled) and **flrig** bridge
- ✅ TCI rig setup with a **pre-add connection check** and **Edit** for saved rigs
- ✅ Auto-reconnect + reconnect-last-radio-on-startup
- ✅ **[Lyra Combo Link](Lyra-Combo-Link)** — deep two-way integration with Lyra over TCI

## Panadapter & meters (TCI)

- ✅ Live **spectrum + waterfall** from a TCI radio's IQ stream
- ✅ Mouse-wheel tune by STEP, Ctrl/Shift+wheel zoom, click-to-tune
- ✅ **Spectrum height (SPC)** + **line-colour** controls; waterfall intensity / floor / ceiling / palette behind a colour gear
- ✅ Analog or round **S-meter** with mode + frequency readout and calibration

## DX spots & alerts

- ✅ Real-time **DX cluster** (telnet) — up to four, with per-cluster call / password / auto-reconnect
- ✅ **SpotHole** REST aggregator; **RBN** band-opening alerts with voice
- ✅ Spot **filters** — age, capacity, band/mode, Track-Rig, status colours (new DXCC / new band / worked)
- ✅ Click a spot to tune + prefill the log; push spots to a TCI panadapter as click-to-tune markers
- ✅ **DXpeditions** panel (NG3K) and the **Hot List** watchlist with hot-spot highlighting + voice

## Maps & visualization

- ✅ Interactive **2D map** and a **3D globe** with great-circle beam headings to the focused DX
- ✅ Globe overlays — spots + arcs, lightning, POTA parks, satellite tracks/footprints, day/night terminator, gray line, aurora, PSK-Reporter coverage, QRZ photos

## Awards & statistics

- ✅ **DXCC, WAS, WAZ, WPX, WAC, 5BWAS, 5BDXCC, VUCC, POTA, IOTA**
- ✅ Worked vs. confirmed, filterable by band / continent
- ✅ Propagation panel — HF band conditions as a 24-hour heatmap

## Digital & online services

- ✅ **WSJT-X / JTDX** auto-logging over UDP — **two independent sources** (run two decoders at once)
- ✅ **LoTW** (via TQSL), **Club Log**, **HRDLog**, **eQSL**, **QRZ Logbook** uploads
- ✅ **PSK Reporter** integration

## POTA & satellite

- ✅ **POTA** activation mode + self-spot; **POTA Activators** panel with cluster-style filters (Follow-rig, Band, Mode, Region, search)
- ✅ **Satellite** mode with **CSN S.A.T.** controller integration and satellite tracking

## Station weather

- ✅ Severe-weather + high-wind alerts from **NWS**, plus **Ambient Weather** and **Ecowitt** personal stations
- ✅ Lightning proximity warnings (reads the freshest strikes)

## AI & productivity

- ✅ **AI talk points** — conversation starters from QRZ + QSO history
- ✅ Bring-your-own provider via a Base-URL field: **Ollama** (local, no key), **Groq**, **OpenRouter**, OpenAI, Anthropic, or Custom
- ✅ **Contest** logging panel
- ✅ **Rotator** control — `rotctld` and ARCO (GS-232A over TCP)

## Workspace, units & backup

- ✅ **Imperial / Metric master unit toggle** (distance, satellite, wind, temperature, lightning)
- ✅ Themes, compact mode, and up to **3 saved layout presets**
- ✅ **Scheduled backups** (daily / weekly / on-exit) + **Export / Import all settings**
- ✅ Built-in **auto-updater** — offers new releases and installs in place

---

**See also:** [Supported Radios](Supported-Radios) · [The Lyra Combo Link](Lyra-Combo-Link) · [Quick Start](Quick-Start)
