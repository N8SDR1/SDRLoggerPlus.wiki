# Settings Guide

This page covers every section and option in the SDRLogger+ Settings panel. Open Settings from the main navigation bar at the top of the interface.

> **Tip:** After making changes in any section, click **Save Settings** to apply them. Most settings take effect immediately; the Web Server port requires a full restart.

---

## My Station

Your station identification — these fields auto-fill into every logged QSO so you never have to type them.

| Field | Description |
|-------|-------------|
| **Callsign** | Your amateur radio callsign (e.g. `N8SDR`). Used in all log entries, CW macros, and uploads. |
| **Name** | Your operator name (e.g. `Mike`). Used in CW macros (`{MYNAME}`) and display. |
| **Grid Square** | Your 4- or 6-character Maidenhead locator (e.g. `EM79rj`). Drives distance/bearing math, the station marker on every map, RBN proximity alerts, and the propagation forecast's TX endpoint. |
| **Distance Map Style** *(v1.08+)* | Tile basemap for the General/POTA distance map. Three options — see below. |
| **ITU Region** | Your ITU region: **1** (Europe/Africa/Middle East), **2** (Americas), or **3** (Asia/Pacific). Default is Region 2. |

### Distance Map Style *(v1.08+)*

Pick the basemap rendered behind your QTH marker, DX markers, and great-circle path lines on the General and POTA distance map. All three styles are free, no-API-key, EPSG:3857 (Web Mercator) — swapping is purely cosmetic and never affects distance, bearing, or marker positioning math.

| Style | Look | Best for |
|-------|------|----------|
| **Voyager** *(default)* | Bright, color borders, clear country / state / city labels | Everyday logging — quick visual ID of where DX is |
| **Positron** | Very light, minimalist, near-grayscale | Bright monitor / daylight operating, maximum readability |
| **Dark Matter** | Dark theme with brightness/contrast boost (matches the SAT map) | Night ops, dark-room shacks, visual consistency across modes |

The picker is a hot-swap — choose a style, click **Save**, and the tile layer is replaced in place. No reload, no marker re-init.

The SAT map keeps its dedicated Dark Matter tiles regardless of this setting; the yellow footprint and satellite diamond pop best against a dark backdrop.

### ITU Region

The ITU Region setting drives the out-of-band VFO warning system. When your VFO moves outside the amateur radio allocation for your region and band, SDRLogger+ displays a brief toast notification. This helps catch accidental QSYs into non-amateur spectrum.

| Region | Coverage |
|--------|----------|
| **1** | Europe, Africa, Middle East, former Soviet states |
| **2** | North America, South America, Caribbean (default) |
| **3** | Asia, Pacific, Australasia |

> **Note:** The warning is informational only — SDRLogger+ will not prevent you from logging or operating. It is simply a heads-up if the VFO is outside the typical amateur allocation for your region.

> **Tip:** SDRLogger+ includes full support for the WARC bands (60m, 30m, 17m, 12m) in the band selector. WARC band allocations vary by ITU region and national authority — the ITU Region setting ensures out-of-band warnings are evaluated against the correct regional edges.

---

## TCI Connection

Connects SDRLogger+ to your SDR software via the TCI (Transceiver Control Interface) protocol. Thetis is the most commonly used TCI host.

| Field | Default | Description |
|-------|---------|-------------|
| **Enable TCI** | On | Check to activate TCI polling. Uncheck to disable TCI entirely — the TCI LIVE badge will be hidden when disabled. |
| **Host** | `127.0.0.1` | IP address of the TCI server. Use `127.0.0.1` if Thetis runs on the same machine. |
| **Port** | `50001` | TCI port as configured in Thetis. |

- The **TCI LIVE** badge in the header turns **green** when connected, **red** when disconnected, and is **hidden** when TCI is disabled.
- After changing host/port, click **Save Settings** to trigger a reconnect — no restart needed.

> **Tip:** In Thetis, verify TCI is enabled under *Setup → General → TCI*. The default TCI port in Thetis is 50001.

---

## flrig

flrig is an open-source rig control daemon that supports a wide range of transceivers via XML-RPC. SDRLogger+ can use flrig for frequency and mode follow, DX spot tuning, and band/mode control — with bidirectional updates.

| Field | Default | Description |
|-------|---------|-------------|
| **Enable flrig** | Off | Check to activate flrig polling and control. |
| **Host** | `127.0.0.1` | IP address where flrig is running. |
| **Port** | `12345` | flrig XML-RPC port (default in flrig is 12345). |
| **Digital Mode Name** | *(blank)* | The mode name flrig sends to the radio for FT8/FT4/JS8/WSPR/PSK31 spots. See below. |
| **RTTY Mode Name** | *(blank)* | The mode name flrig sends to the radio for RTTY spots. See below. |

### Bidirectional Control

When flrig is enabled, the **Band** and **Mode** selectors in the SDRLogger+ logging form push changes to your radio:

- Selecting a **band** QSYs the VFO to the band centre frequency via flrig.
- Selecting a **mode** sends the corresponding mode change to the radio via flrig.

This is in addition to the existing behavior where SDRLogger+ reads the current frequency and mode from flrig.

### Digital Mode Name

When SDRLogger+ tunes a DX cluster spot for a digital mode (FT8, FT4, JS8, WSPR, PSK31), it sends the configured **Digital Mode Name** to the radio via flrig. This tells the radio to switch to the correct digital mode automatically.

| Radio | Setting |
|-------|---------|
| Icom (IC-9100, IC-7300, IC-7610, etc.) | `USB-D` |
| Kenwood, Yaesu | `DATA-U` |

Leave blank if your radio does not have a separate data/digital mode, or if you prefer to set the mode manually.

### RTTY Mode Name

Controls the mode name sent to the radio when tuning RTTY spots.

- **Leave blank** to send native `RTTY` (hardware FSK). This is correct for most rigs with built-in RTTY keying.
- Set to `USB-D` (or your radio's equivalent) if you are using software AFSK via fldigi or a similar application.

> **Note:** The Digital Mode Name override applies **only** to audio-passthrough digital modes (FT8, FT4, JS8, WSPR, PSK31). RTTY always uses the RTTY Mode Name field and is never overridden by the Digital Mode Name setting.

> **Note:** flrig does not support CW keying. The `send_morse` XML-RPC method does not exist in flrig. If you need to send CW without TCI, use the WinKeyer interface (see below).

---

## HamLib / rigctld

An alternative (or supplement) to TCI for radio control, using the HamLib rigctld daemon.

| Field | Default | Description |
|-------|---------|-------------|
| **Host** | `127.0.0.1` | IP address where rigctld is running. |
| **Port** | `4532` | rigctld default port. |
| **Enable HamLib** | Off | Check to activate HamLib polling. |

- HamLib supports virtually any radio that HamLib knows about — [see the full rig list](https://hamlib.github.io/).
- HamLib can run **alongside TCI** (e.g., TCI for frequency/mode, HamLib for PTT) or as the sole radio interface.
- Start rigctld before enabling this setting:
  ```
  rigctld -m <model_number> -r <device_port>
  ```

---

## WinKeyer

WinKeyer provides hardware CW keying via the K1EL WinKeyer protocol (WKmini, WK2, WK3, WKUSB). When configured, SDRLogger+ sends CW directly to the keyer over a serial COM port, bypassing the need for TCI or HamLib keying.

| Field | Default | Description |
|-------|---------|-------------|
| **Enable WinKeyer** | Off | Check to activate WinKeyer CW keying. |
| **COM Port** | *(auto-scan)* | Select the COM port your WinKeyer is connected to. The dropdown is populated by scanning available serial ports on your system. |

### Test Button

Click **Test** to open a connection to the WinKeyer and query its firmware version. The firmware version string is displayed next to the button. A successful response confirms the COM port and keyer are working correctly.

### Keying Priority

SDRLogger+ uses the following priority order when sending CW:

1. **TCI** — keying via Thetis TCI `cw_msg_send` command (requires TCI connection)
2. **WinKeyer** — hardware keying via K1EL WinKeyer serial protocol
3. **HamLib** — keying via rigctld `\send_morse` command

The first available and enabled method in this order is used automatically.

> **Tip:** WinKeyer is the recommended CW keying method when TCI is not available. It provides reliable hardware timing independent of software latency, and works with any radio that has a key input jack.

> **Note:** flrig does **not** support CW keying. If you are using flrig as your rig control interface, configure WinKeyer for CW.

---

## QRZ.com

Callsign lookups and logbook upload via QRZ XML.

| Field | Description |
|-------|-------------|
| **Username** | Your QRZ.com username. |
| **Password** | Your QRZ.com password. |
| **Logbook API Key** | Found in your QRZ account under *Logbook → Settings → API Key*. |
| **Auto-upload QSOs** | When enabled (ON by default), QSOs are pushed to your QRZ logbook automatically on save. |
| **QRZ Button Behavior** *(v1.06.1+)* | Radio choice controlling what happens when you click the **QRZ** button on the QSO entry panel: *Show callsign info popup* (default, in-app modal with name/QTH/grid/zone) or *Open the callsign's QRZ.com page in a new browser tab*. Both modes still auto-fill Name & QTH from QRZ/HamQTH. |

> **Important:** Callsign lookups and logbook upload require an active [**QRZ XML Data subscription**](https://shop.qrz.com/collections/subscriptions). A free QRZ account will not work for lookups.

---

## HamQTH

A free alternative to QRZ for callsign lookups.

| Field | Description |
|-------|-------------|
| **Username** | Your HamQTH username. |
| **Password** | Your HamQTH password. |

- HamQTH is used as a **fallback** when QRZ is not configured, or when a callsign is not found in the QRZ database.
- HamQTH registration and lookups are free.

---

## ARRL Logbook of the World (LoTW)

Upload QSOs to ARRL's Logbook of the World using the TQSL command-line interface.

| Field | Description |
|-------|-------------|
| **TQSL Path** | Full path to your `tqsl.exe` (e.g. `C:\Program Files (x86)\TQSL\tqsl.exe`). |
| **Station Location** | The Station Location name in TQSL — must match **exactly** (case-sensitive). |
| **Enable LoTW** | Check to enable LoTW uploads. |

### How LoTW Upload Works

1. SDRLogger+ writes a temporary ADIF file containing the QSO(s) to upload.
2. It calls the TQSL CLI with the `-x` (no GUI) flag and your configured Station Location.
3. TQSL signs and uploads the ADIF to LoTW.
4. The temporary ADIF file is deleted after upload.

> **Note:** The `-x` flag requires **TQSL version 2.5 or newer**. Make sure your TQSL is up to date.

> **Note:** Your Station Location name in TQSL must match the value in SDRLogger+ Settings exactly — a space or capitalization difference will cause upload failures.

---

## Club Log

Real-time QSO upload to Club Log.

| Field | Description |
|-------|-------------|
| **Email** | The email address associated with your Club Log account. |
| **Application Password** | A separate password for API access — set in your Club Log account settings. This is **not** your regular login password. |
| **Callsign** | The callsign to upload under. Leave blank to use your station callsign. |
| **Upload Designator** | A single letter (default `B`) added to uploaded records to prevent duplicate uploads on future sessions. |
| **Enable Club Log** | Check to enable real-time uploads. |

> **Warning:** Club Log enforces IP-level blocking if too many `403 Forbidden` errors are received. If your credentials are incorrect, fix them in Settings immediately. Repeated failed uploads can result in your IP being temporarily blocked by Club Log's firewall until the credentials are corrected.

---

## Digital Mode Integration

Receives QSOs automatically from external digital mode software.

| Field | Default | Description |
|-------|---------|-------------|
| **UDP Port** | `2237` | Port SDRLogger+ listens on for UDP datagrams (WSJT-X format). |
| **TCP Port** | *(configured)* | Port for TCP-based ADIF streams (VarAC, Log4OM). |
| **Enable Digital UDP** | Off | Check to enable UDP QSO reception. |
| **Enable Digital TCP** | Off | Check to enable TCP QSO reception. |

**Compatible Applications:**

| App | Protocol |
|-----|----------|
| WSJT-X | UDP (binary) |
| JTDX | UDP (binary) |
| MSHV | UDP (binary) |
| VarAC | TCP (ADIF) |
| Log4OM | UDP or TCP (ADIF) |

See the [Digital Modes](Digital-Modes) page for per-app setup instructions.

---

## 🛰 Satellite (S.A.T. Controller)

Configures the integration with the **CSN Technologies S.A.T. satellite controller**. Located in its own dedicated **🛰 Satellite** tab in the Settings panel (separate from the POTA & Display tab).

| Field | Default | Description |
|-------|---------|-------------|
| **Enable S.A.T. Integration** | Off | Master toggle. When checked, SDRLogger+ polls the S.A.T.'s `/track` API and listens on the UDP ports below. |
| **S.A.T. IP Address** | (blank) | The IP address of your S.A.T. controller on your local network (e.g. `192.168.200.194`). |
| **UDP Broadcast Port** | `9932` | The port SDRLogger+ listens on for the S.A.T.'s event broadcasts (BOOT, START TRACK, AOS, LOS, TRANSPONDER, QSO, STOP). |
| **QSO Log Port (ADIF)** | `1100` | The port SDRLogger+ listens on for ADIF QSO records pushed by the S.A.T.'s **QSO LOG TYPE** feature. |

### Setup Walkthrough
1. Find your S.A.T.'s IP from its web UI (or check your router's DHCP table) and enter it above
2. On the S.A.T., go to **LOCATION** and set:
   - **QSO LOG TYPE:** **N1MM** ⭐ recommended (fastest QSO push). ACLog and Log4OM also work but are noticeably slower.
   - **QSO LOG IP:** Your PC's IP address
   - **QSO LOG PORT:** `1100` (must match the value above)
3. Open Windows Firewall for both UDP ports — see the [Satellite Mode](Satellite-Mode) wiki page for the exact `netsh` commands
4. Switch to **🛰 SAT** mode using the **📓 General / 🏕 POTA / 🛰 SAT** toggle in the QSO panel header

For full details on the SAT QSO entry form, the live tracking panel, real-time QSO push, the **⬇ Fetch S.A.T. Log** button, the **🧹 Dedupe** button, and the satellite map panel (Blue Marble + live ground track), see the [Satellite Mode](Satellite-Mode) wiki page.

> **Tip (v1.06.1+):** The mode toggle in the QSO panel header has been enlarged and the General button now carries a 📓 notepad icon for visual parity with 🏕 POTA and 🛰 SAT. Dock panel arrangements are also now saved **per-mode** — General, POTA, and SAT each remember their own layout independently.

> **Note (v1.06+):** SDRLogger+ only listens to and polls the S.A.T. while you are in 🛰 SAT mode. Switching to General or POTA stops all SAT traffic and frees the UDP ports. Ideal if you leave your S.A.T. powered on continuously.

> **Tip:** A gold **S.A.T.** badge appears in the header bar (next to TCI/FLRIG/HAMLIB) when in SAT mode and the S.A.T. is connected. The badge text updates with the active satellite name (e.g. `S.A.T. SO-50`).

---

## 🏆 Awards Dashboard

The Awards Dashboard is accessed from the main UI (or by navigating to `/awards`). It does not require any settings configuration — it builds its data automatically from your QSO log using the same DXCC entity, CQ Zone, and prefix lookups used throughout SDRLogger+.

Four trackers are included:
- **DXCC** — 340 entities worldwide
- **WAS** — Worked All States (USA)
- **WAZ** — Worked All Zones (CQ, 1–40)
- **WPX** — Worked All Prefixes

For a complete walkthrough of the dashboard, filter and sort options, and what counts toward each award, see the [Awards](Awards) wiki page.

---

## 📡 Propagation Forecast *(v1.08+)*

Settings for the in-app **📡 VOACAP** propagation-forecast popup (opened from the chip next to the Entity info in the QSO entry panel). Everything here is client-side only — changing values has **no effect** on TCI, S.A.T., DX cluster, solar data polling, or any other running routine.

| Setting | Description |
|---|---|
| **Show 📡 VOACAP chip in QSO entry panel** | Master toggle for the inline chip. Default **on**. Chip is always hidden in 🛰 SAT mode regardless of this setting (HF propagation doesn't apply to LOS satellite passes). |
| **TX Power (W)** | Average transmit power in watts. Default `100`. Used to compute EIRP (`30 + 10·log(P) + G_tx`). |
| **TX Antenna Gain (dBi)** | Your transmit antenna gain. Default `5`. Rough references: dipole ≈ +2, vertical ≈ 0, 3-el yagi ≈ +8, hex beam ≈ +6. |
| **RX Antenna Gain (dBi)** | Assumed gain at the far station. Default `5`. |
| **Noise Environment** | CCIR Recommendation P.372 atmospheric / man-made noise model by environment. Options: *Quiet rural · Rural · Residential (default) · Industrial · City / high QRM*. Frequency-scaled automatically per P.372-13 and computed in 2.5 kHz SSB-equivalent bandwidth. |
| **Include sporadic E boost** | Applies a summer-hemisphere random enhancement on 24 / 28 / 50 MHz for short paths (400–2300 km). Deterministic per UTC hour so the 24-hour chart doesn't flicker. Default **on**. |
| **Use long path** | Flips distance to 40,075 − d and places the midpoint at the antipode for solar illumination. Default **off** (short path). |

> The forecast popup opens at 1560 × 1120 and self-labels its predictions as SDRLogger+'s own simplified estimate. For authoritative predictions using the full ITS Fortran engine, the popup's big CTA button links out to [voacap.com/hf/](https://www.voacap.com/hf/) with your path pre-loaded.

---

## Rotator Control

Control your antenna rotator from within SDRLogger+.

| Field | Default | Description |
|-------|---------|-------------|
| **Enable Rotator** | Off | Check to activate rotator control. |
| **Host** | `127.0.0.1` | IP address of the rotator controller software. |
| **Port** | *(configured)* | UDP/TCP port (PstRotator default is usually 12000). |
| **Protocol** | `PstRotator` | Choose between `PstRotator` (UDP) or `HamLib` (rotctld). |
| **Auto-track** | Off | Automatically rotate antenna when clicking DX cluster spots. |

See the [Rotator Control](Rotator-Control) page for full setup instructions.

---

## Web Server

Controls how the SDRLogger+ web interface is served.

| Field | Default | Description |
|-------|---------|-------------|
| **Port** | `5000` | The TCP port the web server listens on. |
| **Host** | `127.0.0.1` | Bind address. Use `0.0.0.0` to allow access from other devices on your LAN. |

> **Important:** Changes to the Web Server port or host require a **full restart** of SDRLogger+ to take effect.

- Set Host to `0.0.0.0` to access SDRLogger+ from a tablet or other device on your local network.
- Set Host to `127.0.0.1` for local-only access (more secure if you don't need remote access).

---

## Backup Path

| Field | Description |
|-------|-------------|
| **Backup Path** | The folder where ADIF exports are saved by default when using the Export function. |

Set this to a convenient folder such as `C:\Users\YourName\Documents\HamLogs` or a network share.

---

## Debug & Diagnostics

Provides tools for troubleshooting and reporting issues.

| Control | Description |
|---------|-------------|
| **Download Debug Report** | Generates and downloads a plain-text `.txt` file containing current rig status, sanitized settings (passwords are redacted), and the last 200 entries from the internal diagnostic log. |

### What the Debug Report Contains

- Current TCI, flrig, HamLib, and WinKeyer connection status
- Sanitized copy of your settings (all passwords and API keys are replaced with `***`)
- Last 200 entries from the in-memory rolling log, including:
  - Rig control operations (frequency polls, mode changes, spot tunes)
  - Connection errors and reconnect attempts
  - JavaScript errors captured from the browser UI

### When to Use It

- Before reporting a bug on GitHub or Discord, download a debug report and attach it to your issue.
- When diagnosing intermittent rig control problems, reproduce the issue then immediately download the report — the rolling log captures the relevant events.

> **Note:** The debug log is held in memory only and is cleared when SDRLogger+ restarts. If you experience an issue, download the report before restarting the application.