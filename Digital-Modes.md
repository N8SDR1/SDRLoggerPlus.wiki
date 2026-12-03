# Digital Modes — FT8 / FT4

*Introduced in **v2.3.0 "Vega+"**.*

SDRLoggerPlus reads the live decode stream from your FT8 / FT4 software and turns it
into a logging cockpit — **decode monitoring, smart alerting, and grid tracking, all
built in.** If you've used JTAlert and GridTracker alongside WSJT-X, this replaces both,
inside the same app that logs the QSO.

It works with **WSJT-X, JTDX, and MSHV** over UDP. The same **Decoder Link (UDP)** that
auto-logs your FT8 contacts also feeds these panels — set it up once.

---

## Setup — Decoder Link (UDP)

**Settings → Decoder Link (UDP).** Point your decoder's UDP server at SDRLoggerPlus:

- **WSJT-X / JTDX:** *Settings → Reporting → UDP Server* = `127.0.0.1`, **port 2237**.
  Tick **"Accept UDP requests"** if you want double-click-to-answer (below).
- **MSHV:** enable the WSJT-X-compatible UDP broadcast to the same host/port. MSHV
  broadcasts decodes but does **not** accept inbound requests, so double-click-to-answer
  is WSJT-X / JTDX only.

You can run **two independent sources** at once (e.g. WSJT-X on one band, JTDX on another).

**Decoder Link and ADIF Monitor together.** Some programs, such as STD, send each
contact over UDP *and* write it to a log file. You can have the Decoder Link and the
**ADIF Monitor** watching that file at the same time. As of v2.15.13 every input checks
your log first, and a contact with the same callsign, band and UTC minute is only logged
once, whichever input reports it first. Mode isn't compared, because programs spell it
differently (FT8, MFSK, DATA). Doubles logged before v2.15.13 can be removed with
**Logbook Health → Find duplicates**.

---

## 📶 Digital Decodes panel

The live FT8 / FT4 decode stream, right inside SDRLogger+. Every decode is **coloured by
what it would give you**, checked against your log in real time:

- **new DXCC entity**, **new band-slot**, **new CQ zone**, or **new grid**

Filter the flood down to what matters:

- **Needed only** — hide anything you've already worked on this band.
- **CQ only** — show only stations calling CQ (someone you can actually answer).
- **CQ type** — the words between **CQ** and the callsign. A decode of
  `CQ POTA W1AW` or `CQ DX` keeps that text (POTA, SOTA, DX, 070, and combinations
  such as `DX POTA`). The row shows it beside the call (`CQ POTA`, `CQ DX`, …).
  Type in the **CQ type** box to keep only CQs whose modifier contains that text.
  A blank box shows every decode; typing `CQ` matches every CQ and hides ordinary
  exchanges.
- **Match Alerts** — show only decodes that match your enabled [Digital Decode
  Alert](#-digital-decode-alerts) rules, so a *"needed grids, North America"* rule
  narrows the **list** too, not just the alerts. (Disabled until you have a rule.)

**Double-click a decode** and SDRLoggerPlus tells your decoder to answer that CQ — the
reply is sent straight back over UDP (WSJT-X / JTDX with *Accept UDP requests* on). Your
DX Call, the callbook lookup, and the map all update as the QSO comes together.

The **CQ type** filter also applies on the [Grid Tracker](#-grid-tracker) while
**Follow Digital Decodes** is on, so the map follows the same POTA / DX / 070 slice
as the list.

---

## 🔔 Digital Decode Alerts

**Settings → Digital Decode Alerts.** Rules that **sound, speak, or pop only for what
you're chasing** — so you can leave FT8 running in the background and get pulled in only
when it's worth it.

Each rule is three filters ANDed together:

1. **Need** — new DXCC / new band / new zone / new grid (or "any decode").
2. **Region** — continent, DXCC entity, US call area, callsign prefix, or grid field.
3. **Band / mode** — narrow to a slot, or leave open.

So *"needed grids, North America only, 20m"* is a single rule. Add as many as you like,
each with its own sound / speech / popup. **Quick-add presets** cover the common ones.
Spoken alerts use the app's shared announcement **Voice** (Settings → Voice) — same voice
as band openings and the DX Coach.

---

## 🗺️ Grid Tracker

A Maidenhead **grid map** that fills in as you work the world — your VUCC / grid-chasing
progress at a glance, and a live view of who's on the air right now.

| On the map | Meaning |
|---|---|
| **Green grid** | Worked. Brighter green once **confirmed**. |
| **Red grid** | **Needed** (never worked, current band). |
| **Cyan ring** | A station is **decoding right now** from that grid. |
| **Pulsing grid** | Needed **and** live — chase it now. |

Country outlines, pan and zoom, hover read-out, and a **VUCC progress** count. Turn on
**Follow Digital Decodes (FDD)** to lock the map to your active decoding session — band
and filters follow the decode stream, including **CQ only** and the **CQ type** box,
so the map always reflects what you're hearing. The status line names the slice
(`following 20m · CQ · POTA · needed`).

### Chart or Map view

A **Chart / Map** toggle at the top of the panel switches how the grids are drawn:

- **Chart** (default) — the high-contrast equirectangular grid chart described above.
- **Map** — the same worked/confirmed grids painted on a **real slippy basemap** (Dark,
  OpenStreetMap, Satellite or Terrain), with pan and zoom. Grid designators label the
  squares as you zoom in, the live-decode colours carry over (and the tooltip names the
  **callsign** heard in each grid), **Fit-to-worked** zooms to everything you've worked,
  and **Chase** outlines the *unworked* grids in view so you can hunt them on the map.

Your Chart/Map choice and basemap are remembered between sessions. The same **worked-grid
overlay** is also available as a toggle on the main **2D Map** panel.

---

## 🎯 Live log-entry populate

When your decoder's **DX Call** changes — you start calling a station, or someone answers
your CQ — SDRLoggerPlus:

1. Fills the **Log Entry** with the call,
2. Fires the **callbook lookup** (QRZ Profile panel), and
3. Drops the station on the **map**.

When the FT8 QSO completes, it **auto-logs to Log History** like any other contact — no
retyping, no ADIF round-trip.

---

## See also

- [Feature Status](Feature-Status) · [Supported Radios](Supported-Radios) · [Quick Start](Quick-Start)
- In-app: **About → Help → Digital Decodes & Grid** for the illustrated walkthrough.
