# Contesting — the contest suite

*Introduced in **v2.6.0 "Vega+"**.*

A rule-aware contest logger built into SDRLogger+, for the **ARRL and CQ majors** — no
separate contest program. Pick a contest and it drives the exchange, dupe checking,
serials, multipliers, and live scoring for you.

> **\* Single-station today — please read before a multi-op Field Day.** Contest and Field Day logging
> runs on **one computer with its own local log**. There is **no live shared/networked log across multiple
> operators yet** — see [Multi-operator networked logging](#multi-operator-networked-logging) below.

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

**Current release: single-station only.** SDRLogger+ runs on **one computer with its own local logbook**.
There is **no live shared or networked log across multiple operators yet** — you cannot point several
stations at one running log the way N1MM+ or N3FJP networking does.

**Running a multi-op Field Day today:** each operator logs on their **own machine**, and you **merge the
ADIF exports afterward** (File → Export ADIF on each, then import into one master log). Dupes across
stations are reconciled at merge time, not live.

**On the roadmap.** Live networked multi-op — several operators sharing one live log over a LAN or the
internet — is a planned, dedicated arc. When it arrives it will start with a **comfortable range on the
built-in database (roughly up to ~8 operators)** and a separate **SQL-backed server path for larger
stations** (the 15–20+ multi-op case). We'll publish the tested operator count with the feature — this
page will be updated the moment it ships, and this caveat removed only when it's real.

> **Why we're telling you up front:** so you can plan a big Field Day around what works *today* (log
> separate, merge after) instead of discovering the limit mid-event.

---

## See also

- [Feature Status](Feature-Status) · [Quick Start](Quick-Start)
- In-app: **About → Help → Contest Logging**.
