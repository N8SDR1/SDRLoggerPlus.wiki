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
- The azimuth-only **Rotator Control** dock panel is **auto-hidden** (v1.06.1+) — satellite tracking uses the S.A.T.'s own AZ/EL rotator, so the logger's azimuth panel is not applicable. It reappears automatically when you switch back to General or POTA mode.

---

## When SDRLogger+ Talks to the S.A.T.

SDRLogger+ **only listens to and polls the S.A.T. while you are in 🛰 SAT mode** (v1.06+). Switching to General or POTA stops all SAT traffic and frees the UDP ports. This is ideal for operators who leave the S.A.T. powered on continuously but only want SDRLogger+ to interact with it during active satellite sessions.

| Mode | SAT Listeners | S.A.T. Badge |
|------|---------------|--------------|
| General | ❌ All listeners stopped, ports 1100 + 9932 free | Hidden |
| 🏕 POTA | ❌ All listeners stopped, ports 1100 + 9932 free | Hidden |
| 🛰 SAT | ✅ UDP, ADIF, /track poll, /adif poll all active | Visible — gold when connected, red when offline |

The gold **S.A.T.** badge in the header bar is your confirmation that SDRLogger+ is actively talking to the S.A.T. If you're in SAT mode and the badge stays red ("S.A.T. OFFLINE"), check your S.A.T. IP address and that the device is powered on / reachable.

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
| **QSO LOG TYPE** | **N1MM** ⭐ recommended (fastest QSO push). ACLog and Log4OM also work but are noticeably slower. |
| **QSO LOG IP** | Your PC's IP address |
| **QSO LOG PORT** | `1100` (must match SDRLogger+ "QSO Log Port") |

> **Tip:** N1MM format produces the quickest end-to-end response — typically <3 seconds from pressing ADD ENTRY on the S.A.T. to the QSO appearing in SDRLogger+. ACLog can take 5+ seconds; Log4OM is in between.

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

## 🛰 Satellite Map Panel *(v1.06.1+)*

When you switch into SAT mode, the **Distance Map** panel is automatically hidden and replaced by a dedicated **🛰 Satellite Map** panel in the same slot. Flip back to General or POTA and the Distance Map returns — no manual panel juggling required.

The satellite map is a full-globe plate carrée (equirectangular) projection rendered on NASA's Blue Marble Next Generation imagery. It updates every 2 seconds from the same `/track` data feeding the status panel, so there's no additional network traffic to the S.A.T.

### What's on the map

| Element | Description |
|---------|-------------|
| **Blue Marble imagery** | Free NASA EOSDIS GIBS tiles (EPSG:4326). Natural earth colouring, no API key required. |
| **Yellow diamond** | The actively-tracked satellite's sub-point. Matches the visual style used on the CSN S.A.T. controller's own display. |
| **Yellow footprint circle** | The satellite's coverage radius, computed from altitude using the 0° geometric-horizon formula (`r = R · acos(R / (R + h))`) so the drawn circle matches the CSN S.A.T. controller's own MAP panel. Typical radii: ISS (~420 km) ≈ 2,300 km; SO-50 (~610 km) ≈ 2,680 km; RS-44 (~1,200 km) ≈ 3,580 km. |
| **Cyan ground track** | Approximately three forward orbits plus ~90 min of trailing track, propagated client-side via SGP4 from the latest Celestrak TLE. Antimeridian crossings are split cleanly (no lines racing across the Pacific). Timestamp labels at both ends show UTC. |
| **Cyan station dot** | Your QTH, either from your saved grid square or (if GPS-locked) the S.A.T.'s live GPS position. |
| **Yellow beam line** | A dashed line from your station to the satellite sub-point — a quick visual "which way is it?" for directional antenna work. |
| **Equator + graticule** | A faint white lat/lon grid at 30° increments, with a cyan equator and prime meridian, keeps the projection legible without dominating the imagery. |

### Ground track details *(Tier 2)*

- TLEs are fetched from Celestrak's `amateur.txt` feed via `/api/sat/tle?sat=<name>` and cached server-side for **6 hours** — you won't hammer their servers when switching satellites.
- Name matching is fuzzy: `ISS` resolves to `ISS (ZARYA)`, `RS-44` to `RS-44 & BREEZE-KM R/B`, and so on. If a satellite isn't in `amateur.txt` the track quietly skips; the sub-point, footprint, and beam line still render.
- Orbital propagation uses [satellite.js](https://github.com/shashwatak/satellite-js) (SGP4) entirely in the browser — no server-side TLE math.
- The track automatically refreshes whenever the tracked satellite changes, and every ~2 minutes regardless, so the path stays current as the orbit advances.

### Panel positioning

The Satellite Map is a regular dock panel — you can drag it to any column, collapse it, or resize it just like every other panel. **Per-mode dock layouts** *(v1.06.1+)* mean the position you choose in SAT mode is remembered independently from your General and POTA layouts. Move the sat map to the wide middle column for a pass, flip to General, and your General arrangement snaps back unchanged.

> **Tip:** If the map ever loads grey after a mode switch, Leaflet is waiting for its container to settle — the app fires `invalidateSize()` automatically ~200ms after any layout change. If you see it, it'll self-correct within a second.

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

Smart **duplicate detection** (callsign + date + sat name within a ±5 minute window) ensures no double entries — you can hit the button anytime without worry.

**Use this when:**
- SDRLogger+ wasn't running during a session and QSOs are sitting on the S.A.T.
- You want to verify nothing was missed after a pass
- Before clearing the S.A.T.'s internal log

---

## "🧹 Dedupe" Button

The orange **🧹 Dedupe** button (next to ⬇ Fetch in the connection bar) cleans up duplicate SAT QSOs already in your log. It scans all QSOs with `prop_mode=SAT` and removes copies where the callsign, date, and satellite name match within a ±5-minute window.

The **earliest copy is kept** — that one usually has the most complete data (band, frequency, transponder) from the original UDP push. You'll be asked to confirm before any rows are deleted.

> **Note:** In normal use (v1.06+), you should never need this button — the dedup logic prevents duplicates from being inserted in the first place. It exists for cleaning up legacy duplicates from older versions or unusual edge cases.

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