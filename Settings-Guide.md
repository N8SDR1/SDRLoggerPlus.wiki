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

---

## TCI Connection

Connects SDRLogger+ to your SDR software via the TCI (Transceiver Control Interface) protocol. Thetis is the most commonly used TCI host.

| Field | Default | Description |
|-------|---------|-------------|
| **Host** | `127.0.0.1` | IP address of the TCI server. Use `127.0.0.1` if Thetis runs on the same machine. |
| **Port** | `50001` | TCI port as configured in Thetis. |

- The **TCI LIVE** badge in the header turns **green** when connected and **red** when disconnected.
- After changing host/port, click **Save Settings** to trigger a reconnect — no restart needed.

> **Tip:** In Thetis, verify TCI is enabled under *Setup → General → TCI*. The default TCI port in Thetis is 50001.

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

## QRZ.com

Callsign lookups and logbook upload via QRZ XML.

| Field | Description |
|-------|-------------|
| **Username** | Your QRZ.com username. |
| **Password** | Your QRZ.com password. |
| **Logbook API Key** | Found in your QRZ account under *Logbook → Settings → API Key*. |
| **Auto-upload QSOs** | When enabled (ON by default), QSOs are pushed to your QRZ logbook automatically on save. |

> **Important:** Callsign lookups and logbook upload require an active **QRZ XML Data subscription** ($35.95/year as of 2025). A free QRZ account will not work for lookups.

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
| **API Key** | Your Club Log API key (found in your Club Log account settings). |
| **Email** | The email address associated with your Club Log account. |
| **Password** | Your Club Log account password. |
| **Callsign** | Your callsign as registered on Club Log. |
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
