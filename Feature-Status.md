# Feature Status

Everything below is shipped and working in the current release, on **Windows, macOS, and
Linux**. The full operator's manual is built into the app under **About → Help**.

> **Legend:** ✅ working now

## Logging

- ✅ Dockable, drag-and-drop **panel layout** with saved named workspaces, plus a **View → Layouts** menu of five starter layouts (General, Contest, POTA, Satellite, Digital)
- ✅ Quick **Log Entry** with live callsign lookup + QTH / **Grid** auto-fill; General / **POTA** / **SAT** modes
- ✅ **DXCC entity glance** in Log Entry, under the lookup card. Bands by Phone, CW, and Digital. Green is confirmed, amber is worked, and an empty cell is still needed. A country never worked still shows empty cells. An ambiguous prefix shows nothing. A blue corner means this callsign was worked on that band and mode group. Cluster and decode colors are unchanged.
- ✅ **Super Check Partial + call history** in Log Entry — as you type, suggestions with **worked-before calls ranked first** (green dot + last-worked band/date) then a master list; picking one **prefills name / grid / QTH / county** from your last QSO (empty fields only). One-click **master-list update** from supercheckpartial.com (built-in seed until then)
- ✅ **Contest suite** — data-driven contest logging for the ARRL / CQ majors (CQ WW / WPX / 160 / RTTY, ARRL DX / Sweepstakes / 10 m / 160 m / RTTY Roundup / Field Day, **Winter Field Day**, NAQP, NA Sprint …): **Contest Entry** (rule-aware exchange, live dupe + score, serials, quick-edit / delete), standalone **Score** + **Multipliers** panels (with ARRL/RAC **section** worked/total), dupe/mult **Bandmap**, power-class + objective-bonus multipliers, clone-to-customise. **Scoring is exact across the catalog** — band-weighted, distance-based, NA-exception, and per-mode rules all included. 🧪 **Multi-operator networked logging — new in v2.11.0, early testing.** Share one live log across several stations (shared dupe/score, offline-tough, host serials + time sync, coordination panel with RF-collision warnings + chat, USB failover mirror). A **beta feature** — works and tested, but not yet proven at scale, so give it a practice run before a critical contest — see [Contesting](Contesting#multi-operator-networked-logging)
- ✅ Full searchable **logbook / history** with filtering. The summary line shows a **LoTW** contact count — individual QSOs with LoTW received (`LOTW_QSL_RCVD = Y`), not a DXCC or state total. Optional **Freq** column (MHz), off by default. See [Logbook](Logbook#log-history)
- ✅ **Logbook Health → Missing frequencies** — lists contacts saved with no frequency and lets you type each one in, checked against the logged band. Nothing is guessed
- ✅ **History On/Off** next to the Log Entry callsign — stops Log History from auto-filtering to the call you're working. It covers a typed call, a **WSJT-X / JTDX DX Call**, and a **DX cluster spot click**. Log Entry and the QRZ lookup still fill. See [Logbook](Logbook#history-onoff)
- ✅ **Edit QSO** confirmations — mark **LoTW / eQSL / QRZ / card received**, plus **card sent**, on the flags the log already stores. Card sent is the paper card that was mailed, not a confirmation received. See [Logbook](Logbook#edit-qso)
- ✅ **ADIF import & export**, plus an **ADIF file monitor** that auto-imports new QSOs from other programs (VarAC, MSHV, …) — Browse to the files or paste their paths
- ✅ **QRZ.com** profile lookups and callsign images, plus **logbook upload** — with an **opt-in auto-upload after logging** (Settings → QRZ), joining Club Log / HRDLog / eQSL which already upload each QSO live. The **QRZ Profile** panel has a **callsign box**: a call typed there is looked up and fills Log Entry; a call in Log Entry fills the profile. See [Logbook](Logbook#qrz-profile)
- ✅ **Microwave bands** in the log-entry band selector — **13cm / 9cm / 6cm / 3cm** (plus 1.25m / 33cm / 23cm), so **QO-100** and other microwave QSOs can be logged
- ✅ **cty.dat** (AD1C) fallback for country + approximate coordinates
- ✅ **ITU out-of-band** warnings; **Hot List** with text-to-speech alerts

## Radio & station control

- ✅ **TCI** (Lyra / Thetis / SunSDR) with **panadapter** and meters
- ✅ **Hamlib** universal CAT — **bundled, nothing to install**; **Popular Radios** quick-pick (IC-7300, IC-705, FT-710, TS-590SG, K4 …) fills in speed/bits/PTT and names the setting on the radio that has to match; serial ports show the **device behind each port** (and label **Bluetooth** rigs like the IC-705). Plus the **flrig** bridge
- ✅ **Native FlexRadio 6000** (SmartSDR) — auto-discovered on the LAN, connects alongside SmartSDR, follows the active slice, tune/mode/PTT/split, and reconnects automatically across restarts. Control-only/LAN-only (no SmartLink remote or panadapter/DAX streaming).
- ✅ Rig setup in **Settings → Station** (a **pre-add connection check** + **Edit** for saved rigs)
- ✅ Auto-reconnect + reconnect-last-radio-on-startup
- ✅ **Status-bar rig switcher** — bottom-right pill: left-click to switch/connect any configured rig, right-click (or "Add / manage radios") to open Station settings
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
- ✅ **DX Coach** — ranks live spots by your award needs (DXCC / zones / band slots) and by evidence: PSK Reporter / RBN heard *you* near the DX, then a receiver near you heard it, then one on your continent, then a forecast. Nothing hidden by default (optional **Hide unlikely paths**), band-class filters, and optional voice nudges

## Maps & visualization

- ✅ Interactive **2D map** and a **3D globe** with great-circle beam headings to the focused DX
- ✅ Globe overlays — spots + arcs, lightning, POTA parks, satellite tracks/footprints, day/night terminator, gray line, aurora, PSK-Reporter coverage, QRZ photos
- ✅ **"Heard Me" signal-path layers** (globe + 2D map) — PSK Reporter (digital) + RBN skimmer (CW/RTTY) arcs to every receiver that recently spotted you; band-follows-rig or All-bands, per-layer look-back windows, clickable RX reports (freq / mode / SNR / age)

## Awards & statistics

- ✅ **DXCC, WAS, WAZ, WPX, WAC, 5BWAS, 5BDXCC, VUCC, POTA, IOTA**
- ✅ Worked vs. confirmed, filterable by band / continent
- ✅ Propagation panel — HF band conditions as a 24-hour heatmap, calibrated with live **ionosonde** readings (GIRO via prop.kc2g.com); path MUF at ITU-R P.533 control points
- ✅ Solar panel + header indices — today's **SFI** and **sunspot number** from NOAA's daily reports, live **K-index**; HamQSL (N0NBH) as backup

## Digital modes — FT8 / FT4

- ✅ **[Digital Decodes](Digital-Modes)** panel — live FT8 / FT4 stream from **WSJT-X / JTDX / MSHV** over UDP, each decode coloured by need (new DXCC / band / zone / grid), with Needed-only + CQ-only filters, a **CQ type** box (POTA, SOTA, DX, 070, …) that also follows **Follow Digital Decodes** on the grid map, and **double-click-to-answer** (WSJT-X / JTDX)
- ✅ **Digital Decode Alerts** — geo-scoped rules (need × region × band/mode) that sound / speak / pop only for what you're chasing; quick-add presets; shared Voice
- ✅ **Match Alerts** decode filter — narrow the Digital Decodes list to just the decodes matching your enabled alert rules (region scope finally filters the list, not only the alerts)
- ✅ **Grid Tracker** map — worked (green) / needed (red) / live (cyan) Maidenhead grids, country outlines, pan-zoom, VUCC progress, **Follow Digital Decodes**
- ✅ **Live log-entry populate** — DX-Call change fills Log Entry, fires callbook lookup, and drops the station on the map; completed FT8 QSO auto-logs

## Digital & online services

- ✅ **WSJT-X / JTDX** auto-logging over UDP — **two independent sources** (run two decoders at once)
- ✅ **LoTW** (via TQSL), **Club Log**, **HRDLog**, **eQSL**, **QRZ Logbook** uploads. **Club Log → Test Credentials** shows the reason Club Log sent when a login is refused (and explains the application password, callsign, and application key when the reply is only a stock 403 page). The test uses the values in the form. See [Logbook](Logbook#club-log)
- ✅ **Confirmations ingest** — LoTW / eQSL / QRZ merge into your log with a QSL column (L / E / Q / C), one-click downloads, and background auto-sync
- ✅ **PSK Reporter** integration
- ✅ **Runs alongside your decoder without a COM-port splitter** — let WSJT-X / JTDX / MSHV own the radio and SDRLoggerPlus follows over UDP (double-click a decode and *your decoder* calls the station), or give the port a single owner via **flrig** / **rigctld** and point everything at it

## POTA & satellite

- ✅ **POTA** activation mode + self-spot; **POTA Activators** panel with cluster-style filters (Follow-rig, Band, Mode, Region, search)
- ✅ **S.A.T. Web panel** — your CSN controller's **own web interface docked inside SDRLoggerPlus**: next passes, pick a satellite to track, TLE + frequency-database updates, rotator and pass log. Real controller, real data, always current
- ✅ **Follow the controller (auto-activate)** — optional, off by default: SDRLoggerPlus arms itself when AOS falls inside your lead time (90 s default), then releases after LOS, taking the Log Entry into **SAT** mode and back to **General** with it. Manual **Activate** always overrides — switch off mid-pass and it stays off, re-arming for the next pass. Verified on a live AO-07 pass
- ✅ **Satellite** mode with **CSN S.A.T.** controller integration — auto-fills satellite, band, and up/downlink freq & mode; the S.A.T. panel shows the live pass (az/el, range, altitude, footprint, Doppler up/down, sub-point, signal) in **miles and km**, follows the live Doppler-corrected frequency but **logs the nominal** transponder frequency. **During a pass the controller owns the radio** — SDRLogger+ pauses its own rig control (badge + greyed Band/Mode) and auto-switches the Log Entry to SAT mode, back to General after

- ✅ **FFMA** (Fred Fish Memorial Award) — all 488 six-metre grids of the lower 48, confirmed by LoTW/QSL, as a grouped checklist with a "needed" filter

## QRV Board

- ✅ **Opt-in, off by default.** **Settings → QRV Board → Share that I am QRV** (the **QRV** panel has the same switch). The published call is the station callsign from **Settings → Station**.
- ✅ Heartbeats, QRT, and the roster go to `https://qrvsdr.cc/v1/` with `"app": "Logger"`, plus **band** and **mode**. A heartbeat is sent only while a radio is connected on a band the board accepts. Turning the switch off, disconnecting the radio, changing the callsign, or quitting sends **QRT**. The **QRV** panel lists who is on the board.
- Presence only. Exact frequency (Hz), TCI spots, operator notes, and QSO / ADIF upload stay on this computer.
- ✅ **Share QSO totals** (*v2.15.2*), a second switch, off by default and separate from presence. Posts a replacement snapshot to `https://qrvsdr.cc/v1/qso.php` with `"app": "Logger"` and the install key from a presence heartbeat: week (ISO, Monday 00:00 UTC), month, and year buckets of voice, CW, and digital. As of v2.15.4, every non-contest contact already in the log counts, including an ADIF monitor import, ADIF-over-UDP, and a manual ADIF import. A radio stamp is not required. Contest contacts stay out. As of v2.15.5, Share QSO totals also includes the newest counted contact’s call for the UTC week, month, and year. The board shows that as Last worked. One call per period. It fills from the log already there. The next counted contact replaces it. Contest contacts cannot become that call. Turning the switch off sends one snapshot of zeros and clears that call. No per-QSO or ADIF upload, and nothing new to upload to Hostinger.

## Station weather

- ✅ Severe-weather + high-wind alerts from **NWS**, plus **Ambient Weather** and **Ecowitt** personal stations
- ✅ Lightning proximity warnings (reads the freshest strikes)

## AI & productivity

- ✅ **AI talk points** — conversation starters from QRZ + QSO history
- ✅ Bring your own provider: **Ollama** (local, no key), **Google Gemini**, **Groq**, **OpenRouter** (free models marked ★), OpenAI, Anthropic, or Custom. The model list loads live from the provider, so it never goes stale
- ✅ **Contest suite** (see Logging) — rule-aware entry, scoring, multipliers, bandmap
- ✅ **Status-bar mute** for all spoken announcements
- ✅ **Rotator** control — `rotctld` and ARCO (GS-232A over TCP)

## Workspace, units & backup

- ✅ **Imperial / Metric master unit toggle** (distance, satellite, wind, temperature, lightning)
- ✅ Themes and up to **3 saved layout presets**
- ✅ **UI Scale** — whole-app zoom (View menu / Ctrl +/−/0, desktop) + per-panel scale stepper, down-only 70–100% for smaller / high-density displays
- ✅ **Scheduled backups** (daily / weekly / on-exit) + **Export / Import all settings**
- ✅ Built-in **auto-updater** — offers new releases and installs in place

---

**See also:** [Supported Radios](Supported-Radios) · [The Lyra Combo Link](Lyra-Combo-Link) · [Quick Start](Quick-Start)
