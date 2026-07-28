# Contesting — the contest suite

*Introduced in **v2.6.0 "Vega+"**.*

A rule-aware contest logger built into SDRLogger+, for the **ARRL and CQ majors** — no
separate contest program. Pick a contest and it drives the exchange, dupe checking,
serials, multipliers, and live scoring for you.

> 🧪 **Multi-operator networked logging is new in v2.11.0 — and in early testing.** You can now share one
> live log across several stations; see [Multi-operator networked logging](#multi-operator-networked-logging)
> below. It's a **beta feature** — works and tested, but not yet proven at scale, so don't rely on it for a
> critical contest without a practice run. Single-station logging is unchanged.

---

## Contests included

CQ WW DX · CQ WPX · CQ 160 · CQ WW RTTY · CQ WW VHF · ARRL DX · ARRL Sweepstakes ·
ARRL 10 Meter · ARRL 160 Meter · ARRL RTTY Roundup · ARRL Field Day · Winter Field Day ·
ARRL VHF · ARRL International Digital · NAQP (CW / SSB / RTTY) · NA Sprint · Stew Perry ·
10‑10 · Rookie Roundup · Kids Day · HPM — and more.

Built-in definitions are **read-only** — **clone** one to tweak a ruleset, or author your
own (user contests live under `%APPDATA%\SDRLoggerPlus\contests\`).

---

## Panels

- **Contest Entry** — the focused entry window. Shows the right exchange fields for the
  contest *and* for each worked station (e.g. a W/VE station sends a state while a DX
  station sends a serial), with **live dupe** flagging, a **running score**, automatic
  **serial numbers**, and quick **edit / delete** of a logged QSO that stays in sync with
  your main logbook. Open it from the **Contest** tab in Log Entry.
- **Contest Score** — a standalone running-score readout (QSOs, points, multipliers, rate).
- **Multipliers** — the needed-multiplier universe: what you've worked and what's still open, with a *worked / total* count for fixed universes (CQ zones, states/provinces, ARRL/RAC sections).
- **Bandmap** — cluster spots coloured by **dupe** / **new-multiplier** for the running contest.

A one-click **Contest** starter layout (View → Layouts) drops all of these into place.

---

## How it works

- **Per-contest & per-station exchange** — the fields change with the contest and with who
  you're working (state vs serial, section, grid, zone, name, precedence/check, power…).
- **Operating role — either side of the contest.** W/VE vs DX (or in-state vs out-of-state
  for state QSO parties), detected automatically from your station country/callsign and
  overridable per session with the **Operating as** toggle. A **DX operator** is asked for and
  sends the DX-side exchange — power, CQ zone, or a serial — not a state, and captures the
  correct field from the W/VE stations they work.
- **Per-session operating callsign** — run a contest under a **club, portable, or
  special-event call** and those QSOs are logged and exported under *that* call, kept out of
  your personal logbook and personal LoTW/QRZ uploads.
- **Live dupe + score** — every QSO is checked against the running log and scored as you go.
- **Power class** sets the final-score multiplier where the rules use one (Field Day QRP ×5,
  Winter Field Day QRP ×4 / Low ×2, Stew Perry, …); Winter Field Day also has a
  **bonus-points** box for its self-declared objectives.
- **Resume guard** — reopening mid-contest offers to resume the session rather than start over.
- **Export** — write a **Cabrillo** log for submission.

---

## Getting started

1. Open **Contest Entry** (the **Contest** tab in Log Entry, or the **Contest** layout under
   View → Layouts).
2. Choose your **contest**, **operating role**, and **power class**.
3. Log QSOs — dupes, serials, multipliers and score update live.
4. **Export Cabrillo** when the contest ends.

---

## Scoring accuracy

Exchanges, dupe rules, serials, multipliers **and live scoring** are correct across the
catalog. As of **v2.7.0** the scoring engine expresses every rule the built-in contests
need, including:

- **Band-weighted** points — CQ WPX low bands (×2), CQ WW / ARRL VHF per-band values.
- **Distance-based** points — Stew Perry and ARRL International Digital (1 + 1 per 500 km),
  with Stew Perry's own-power multiplier.
- **North-America exception** — CQ WW / WPX NA↔NA scoring.
- **Per-mode multipliers** — ARRL 10 m counts a multiplier once per mode (phone and CW).
- **North-America-party multipliers** — **NAQP** and **NA Sprint** count US states +
  VE provinces + North-American countries only; a non-NA (European/Asian) contact scores
  points, not a multiplier (fixed in v2.10.0).
- **ARRL 160 m** any-DX = 5, **10-10** member points, and **Winter Field Day** (power
  multiplier, one mult per mode per band, and self-declared objective bonuses).

The [tracking issue](https://github.com/N8SDR1/SDRLoggerPlus/issues/23) for these gaps is
now closed. Built-in section rosters (ARRL/RAC) drive the Multipliers panel's *worked /
total* display; the roster is verified against the current ARRL Contest Multipliers List
and should be re-checked each season, as ARRL revises it.

---

## Multi-operator networked logging

> 🧪 **Early testing / beta — new in v2.11.0 "Deneb".** This works and is covered by tests, but it has
> **not yet been proven at scale on real multi-station hardware.** **Don't rely on it for a critical
> contest yet** — try it on a practice run first, and please report anything that breaks on
> [GitHub Issues](https://github.com/N8SDR1/SDRLoggerPlus/issues) or the Discord. Single-station logging
> is completely unaffected.

Share **one live log across several stations** — each computer runs its own app and its own radio, and
they all log into, and dupe-check against, **one shared log**. It's the N1MM/N3FJP model, minus their two
weak spots: no shared files/permissions (it's an authenticated HTTP API) and real per-device auth.

### How to set it up
1. Pick one machine (a laptop, a spare PC, or a NAS) to be the **host**. In **Settings → Server**, choose
   **Host this log**, add a device token for each other station, and turn on **Share this log on my
   network**. It shows the address clients dial (e.g. `http://192.168.1.50:5050`).
2. On each other station, **Settings → Server → Connect to a host** — paste the host address + that
   station's token, **Test**, and save. Restart.
3. Everyone now logs into one shared log, live.

### What you get
- **Live shared log + dupe-check + score** across all stations.
- **Outage-tough** — a host or Wi-Fi blip never loses a QSO (queued + re-sent), and dupe-check keeps
  working offline from a local cache.
- **Host-allocated serials** (one atomic sequence — CQ WPX / Sweepstakes; Field Day uses no serial).
- **Time sync** — the host is the time authority, so all stations agree even with no internet.
- **Coordination panel** (the *Multi-op* panel) — a who's-on-what board with **RF-collision warnings**
  ("⚠ Watch out — N9BC is also on 20m USB") and **operator chat**.
- **Live ADIF evacuation mirror** to a USB drive (Settings → Backup) — the pull-and-go failover copy.

### Operating over the internet (WAN)

On a single LAN this works out of the box. To share a log **between sites over the internet**, do **not**
port-forward the host to the open internet — the link is plain HTTP and the device token would be the only
thing guarding it. Instead, put every station on a **private mesh VPN**:

1. Install **[Tailscale](https://tailscale.com/)** (or **[ZeroTier](https://www.zerotier.com/)**) on the
   host and every client — free for personal use, a couple of minutes to set up.
2. On the host, note its VPN address (e.g. Tailscale's `100.x.y.z`).
3. On each client, use that VPN address in **Settings → Server → Connect to a host**, exactly as you would
   a LAN address.

This needs **no port-forwarding**, works through home routers/CGNAT, and the traffic is **encrypted**
end-to-end. If you must expose a public port instead, put it behind an HTTPS tunnel (Cloudflare Tunnel,
ngrok) — never bare.

### Scale, honestly
Comfortable for a **small/medium group on the built-in database (roughly up to ~8 operators)** — enough
for most Field Day sites. We haven't yet load-tested the ceiling on real hardware; a **SQL-backed server
path for larger stations (15–20+)** is the next step. Until we publish a tested number, treat larger
groups as unproven. For a big event you're unsure about, the fallback still works: each op logs locally
and you merge the ADIF afterward.

---

## See also

- [Feature Status](Feature-Status) · [Quick Start](Quick-Start)
- In-app: **About → Help → Contest Logging**.
