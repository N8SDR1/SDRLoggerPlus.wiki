# Satellite Mode (S.A.T. Integration)

SDRLogger+ provides deep, real-time integration with the **CSN Technologies S.A.T. satellite controller** (firmware by K. Bush AC2MI). When running alongside the S.A.T., SDRLogger+ becomes a complete satellite logging environment with live tracking, Doppler-corrected frequencies, and seamless QSO push — all over your local network with zero additional hardware.

> **Introduced in:** v1.05

---

## What You Get

When in **SAT mode**, SDRLogger+ transforms its UI for satellite operating:

- A dedicated **Satellite Status panel** replaces the DX Cluster, showing live tracking telemetry, Doppler-corrected uplink/downlink frequencies, the active transponder, and a pass QSO log
- A **SAT-specific QSO entry form** with auto-populated satellite, frequency, and mode fields
- **Satellite-optimized log columns** (Callsign, Satellite, Grid, Date, Time, Mode, Up↑/Dn↓ Freq, RST, Remarks)
- A gold **S.A.T. badge** in the header that mirrors the live status (e.g. `S.A.T. SO-50` when actively tracking)

---

## How It Works

SDRLogger+ communicates with the S.A.T. controller over four complementary network channels — all standards-based, no reverse engineering:

| Channel | Protocol | Purpose |
|---------|----------|---------|
| **`/track` API** | HTTP GET (polled every 2s) | Live AZ/EL, Doppler frequencies, transponders, GPS, timing |
| **UDP 9932** | UDP broadcast | Event notifications: AOS, LOS, START TRACK, TRANSPONDER, QSO, STOP |
| **QSO LOG TYPE** | ADIF over UDP (port 1100) | Real-time QSO records pushed when you log on the S.A.T. |
| **`/adif` endpoint** | HTTP GET (on demand) | Bulk fetch of stored QSO log with duplicate detection |

---

## Setup

### 1. Configure SDRLogger+

Open **Settings → 🛰 Satellite** tab and enter:

| Field | Value |
|-------|-------|
| **Enable S.A.T. Integration** | ✅ checked |
| **S.A.T. IP Address** | Your S.A.T.'s IP (e.g. `192.168.200.194`) |
| **UDP Broadcast Port** | `9932` (default) |
| **QSO Log Port (ADIF)** | `1100` (default) |

Click **Save Settings**.

### 2. Configure the S.A.T.

On the S.A.T. web UI → **LOCATION** section, set:

| Field | Value |
|-------|-------|
| **QSO LOG TYPE** | `ACLog` (or N1MM, Log4OM, HRD — all send standard ADIF) |
| **QSO LOG IP** | Your PC's IP address |
| **QSO LOG PORT** | `1100` (must match SDRLogger+ "QSO Log Port") |

### 3. Open Windows Firewall

In an **Administrator** command prompt, run:

```cmd
netsh advfirewall firewall add rule name="SDRLogger+ SAT UDP" dir=in action=allow protocol=UDP localport=9932
netsh advfirewall firewall add rule name="SDRLogger+ SAT ADIF" dir=in action=allow protocol=UDP localport=1100
```

### 4. Switch to SAT Mode

Click the **🛰 SAT** button in the General / 🏕 POTA / 🛰 SAT toggle at the top of SDRLogger+. The Satellite Status panel will appear in place of the DX Cluster. Live data populates within seconds once the S.A.T. is tracking a bird.

---

## The Satellite Status Panel

Replaces the DX Cluster panel when in SAT mode. Refreshes every 2 seconds from the S.A.T.'s `/track` API.

### Satellite Section
- **Satellite name** and NORAD catalog number
- **Status:** IDLE / TRACKING / AOS — PASS ACTIVE / LOS
- **AZ / EL:** real-time azimuth and elevation (green when above horizon)
- **Max EL:** peak elevation for the current pass
- **Range:** distance to the satellite in kilometers
- **AOS Az / LOS Az:** azimuth at acquisition and loss of signal
- **Time to LOS:** live countdown (turns red under 60 seconds)
- **Elapsed:** time since AOS

### Transponder Section
- **Active transponder name** and mode
- **Uplink / Downlink** frequencies in MHz, Doppler-corrected from the S.A.T.
- **Full transponder list** showing every available transponder for the tracked satellite

### Pass QSO Log
- Real-time list of QSOs logged during the current pass (from any source — SDRLogger+ form or S.A.T. device)

### Connection Bar
- **S.A.T. Live** indicator with grid square, GPS sat count, and ADIF port
- **⬇ Fetch S.A.T. Log** button (see below)

---

## SAT QSO Entry Form

In SAT mode, the QSO entry form is streamlined for satellite operating. Fields marked with ★ are auto-populated from the S.A.T.'s live data:

| Field | Source |
|-------|--------|
| **Callsign** | Manual (with QRZ lookup) |
| **Name** | Manual |
| **Date / Time UTC** | ★ Auto |
| **Mode** | ★ Auto from S.A.T. downlink mode (label reads "auto from S.A.T.") |
| **🛰 Satellite** | ★ Auto from S.A.T. |
| **Grid Square** | Manual (contact's Maidenhead grid) |
| **Uplink Freq (MHz)** | ★ Auto, Doppler-corrected |
| **Downlink Freq (MHz)** | ★ Auto, Doppler-corrected |
| **Up Mode / Down Mode** | ★ Auto |
| **RST Sent / RST Rcvd** | Manual |
| **Remarks** | Manual |

Fields hidden in SAT mode (vs General mode): Band, Frequency, QTH, Contest/Event/Park.

---

## Real-Time QSO Push

When you log a QSO **on the S.A.T. device itself** (using its built-in LOG ENTRY screen), the S.A.T. broadcasts an ADIF record over UDP to SDRLogger+. The QSO appears in your log within ~2 seconds with a toast notification: **🛰 SAT QSO received from S.A.T.**

This works with any of the S.A.T.'s QSO LOG TYPE options (N1MM, DXKeeper, HRD, Log4OM, ACLog, MacLogger) — they all send standard ADIF over UDP.

---

## "⬇ Fetch S.A.T. Log" Button

The S.A.T. controller stores up to **100 QSO log entries** internally. The **⬇ Fetch S.A.T. Log** button (in the connection bar of the Satellite Status panel) pulls the entire stored log directly from the S.A.T. via its `/adif` endpoint.

Smart **duplicate detection** (callsign + date + time-to-the-minute) ensures no double entries — you can hit the button anytime without worry.

**Use this when:**
- SDRLogger+ wasn't running during a session and QSOs are sitting on the S.A.T.
- You want to verify nothing was missed after a pass
- Before clearing the S.A.T.'s internal log

---

## ADIF Export & LoTW

SAT QSOs are exported with full ADIF 3.1 satellite fields for LoTW, Club Log, eQSL, and other services:

- `PROP_MODE: SAT` — required for satellite DXCC credit
- `SAT_NAME` — satellite name (e.g. `SO-50`, `ISS`, `RS-44`)
- `FREQ` — uplink frequency
- `FREQ_RX` — downlink frequency (LoTW satellite credit)
- `BAND` / `BAND_RX` — derived from frequencies
- All standard QSO fields: CALL, GRIDSQUARE, MODE, RST_SENT, RST_RCVD, QSO_DATE, TIME_ON, COMMENT

---

## Troubleshooting

### No data appears in the Satellite Status panel
- Verify the S.A.T. IP address in **Settings → 🛰 Satellite** is reachable from your PC (try opening `http://<sat-ip>` in a browser)
- Confirm the S.A.T. is powered on and tracking a satellite
- Make sure the firewall rules above are in place

### QSOs logged on the S.A.T. don't appear in SDRLogger+
- Confirm **QSO LOG IP** on the S.A.T. matches your PC's IP
- Confirm **QSO LOG PORT** matches the SDRLogger+ "QSO Log Port" (default 1100)
- Add the firewall rule for port 1100 (see Setup step 3)
- Check the SDRLogger+ console window for `SAT-ADIF: Received` log entries
- As a fallback, click **⬇ Fetch S.A.T. Log** to pull QSOs manually

### The S.A.T. badge isn't showing
- The S.A.T. badge only appears in **SAT mode** (it stays hidden in General and POTA modes by design)
- Confirm "Enable S.A.T. Integration" is checked in Settings

---

## Credits

- **CSN Technologies S.A.T. controller** — hardware and firmware by K. Bush AC2MI ([csntechnologies.net](https://www.csntechnologies.net))
- **SDRLogger+ S.A.T. integration** — N8SDR

> **73 de N8SDR — see you on the birds!**