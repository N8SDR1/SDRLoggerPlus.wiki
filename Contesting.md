# Contesting — the contest suite

*Introduced in **v2.6.0 "Vega+"**.*

A rule-aware contest logger built into SDRLogger+, for the **ARRL and CQ majors** — no
separate contest program. Pick a contest and it drives the exchange, dupe checking,
serials, multipliers, and live scoring for you.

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
- **Multipliers** — the needed-multiplier universe: what you've worked and what's still open.
- **Bandmap** — cluster spots coloured by **dupe** / **new-multiplier** for the running contest.

A one-click **Contest** starter layout (View → Layouts) drops all of these into place.

---

## How it works

- **Per-contest & per-station exchange** — the fields change with the contest and with who
  you're working (state vs serial, section, grid, zone, name, precedence/check, power…).
- **Operating role** — W/VE vs DX, or in-state vs out-of-state for state QSO parties;
  overridable per session.
- **Live dupe + score** — every QSO is checked against the running log and scored as you go.
- **Power class** sets the final-score multiplier where the rules use one (e.g. Field Day QRP ×5).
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

Exchanges, dupe rules, serials, and **multipliers** are correct across the catalog, and QSO
points are exact for the well-known contests. A few contests use **band-weighted** points
(CQ WPX low bands, VHF) or **distance-based** points (Stew Perry, ARRL Digital) that the
current scoring model doesn't fully express yet — tracked as a
[known-gaps issue](https://github.com/N8SDR1/SDRLoggerPlus/issues/23). Logging and exports
are unaffected; it's only the *live score* for those specific contests that's approximate.

---

## See also

- [Feature Status](Feature-Status) · [Quick Start](Quick-Start)
- In-app: **About → Help → Contest Logging**.
