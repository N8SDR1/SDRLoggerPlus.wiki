# Awards Dashboard

The **Awards Dashboard** is a complete award-tracking system built into SDRLogger+. It analyses your QSO log to show progress against four major operating awards, all powered by the same DXCC entity / CQ zone / prefix lookups used elsewhere in the application.

> **Introduced in:** v1.05

---

## Opening the Dashboard

From the main interface, navigate to **`/awards`** in your browser, or click the trophy icon in the navigation bar. The dashboard opens in its own page with four tabs across the top:

- 🌍 **DXCC** — Entities worked
- 🇺🇸 **WAS** — Worked All States
- 🌐 **WAZ** — Worked All Zones (CQ)
- 📞 **WPX** — Worked All Prefixes

Each tab is independent — switching between them is instant, and your selected filter and sort options are preserved.

---

## Color Coding

All four trackers use the same colour-coded card system:

| Card State | Color | Meaning |
|------------|-------|---------|
| **Completed** | 🟡 Gold border + gold text | All bands worked (or fully completed for that award) |
| **Worked** | 🔵 Cyan border + cyan tint | At least one QSO logged for this entity/state/zone/prefix |
| **Not Worked** | Dim grey | Never worked |

---

## DXCC Tracker

Tracks all **340 DXCC entities** worldwide. Each entity card shows:

- Entity name and prefix
- Continent (AF, AN, AS, EU, NA, OC, SA)
- Bands worked (badges showing 160m through 70cm)
- Mode breakdown

### Filters
- **Continent** filter — show only entities from a specific continent
- **Status filter** — Worked, Not Worked, Completed, or All

### Sort
- By entity name (A→Z)
- By worked count (most worked first)
- By continent

### How It Works
DXCC entities are resolved using the bundled **cty.dat** database (from country-files.com). Every QSO callsign is parsed and the entity is identified — this happens at log-time and is cached in `_worked_entities` for instant dashboard lookups.

---

## WAS Tracker (Worked All States)

Tracks all **50 US states** for the ARRL Worked All States award. Displays both a US map view and a card grid.

### Filters
- **Band** — show progress for a specific band only (or All)
- **Mode** — show progress for a specific mode only (or All)

### What Counts
A QSO with a US station counts toward WAS only if the **STATE** field is populated in the QSO record. SDRLogger+ pulls the STATE field from:

- Manual entry in the QSO form
- QRZ.com lookup (auto-fills state when available)
- ADIF imports (STATE or CNTY fields)

> **Tip:** If your WAS tracker shows fewer states than expected, you can re-import your ADIF with "Replace Duplicates" to populate state fields from your existing QSOs.

---

## WAZ Tracker (Worked All Zones)

Tracks all **40 CQ Zones** for the CQ Worked All Zones award. Each zone card shows:

- Zone number (1–40)
- Zone description (e.g. Zone 5: Eastern North America)
- Countries within the zone
- Worked status

### Filters
- **Status filter** — Worked, Not Worked, or All

### How It Works
CQ Zones are derived from the cty.dat lookup at log-time and cached in `_worked_zones` for fast dashboard queries.

---

## WPX Tracker (Worked All Prefixes)

Tracks unique callsign **prefixes** worked using the **CQ WPX prefix extraction algorithm**. A prefix is the part of the callsign before the last numeric digit (with handling for portable indicators, special prefixes, etc.).

Examples:
- `K1ABC` → prefix `K1`
- `N8SDR` → prefix `N8`
- `VK3ANT` → prefix `VK3`
- `W1ABC/4` → prefix `W4` (portable indicator changes the prefix)
- `KH6/W1ABC` → prefix `KH6` (DX-side prefix)

### Filters & Sort
- Sort by prefix (alphabetical)
- Sort by date worked (newest first)
- Sort by worked count

### How It Works
Each QSO callsign is parsed by `_extract_prefix()` in `main.py` at log-time, and the prefix is cached in `_worked_prefixes`. The dashboard reads from this cache for instant rendering — no recompute needed when switching bands or filters.

---

## Performance

All four trackers are powered by **server-side worked caches** that are built once at application startup (`_rebuild_worked_cache()`) and incrementally updated as new QSOs are logged. This means:

- Opening the Awards Dashboard is **instant**, even with thousands of QSOs
- Filtering and sorting happens **in the browser** with no server round-trips
- New QSOs appear in the dashboard the next time you reload it

---

## API Endpoints

For developers or third-party integrations, the dashboard data is available via JSON endpoints:

| Endpoint | Returns |
|----------|---------|
| `GET /api/awards/dxcc` | All 340 DXCC entities with worked status, bands, modes |
| `GET /api/awards/was` | All 50 US states with worked status by band/mode |
| `GET /api/awards/waz` | All 40 CQ Zones with worked status |
| `GET /api/awards/wpx` | All unique prefixes worked, sorted |

Each endpoint returns a JSON object suitable for direct rendering in the UI.

---

## What's Counted

All four trackers count QSOs from your **General log database** (`hamlog.db`). POTA contacts (in `pota.db`) and SAT contacts (in `hamlog.db` with `prop_mode='SAT'`) are also counted toward DXCC, WAS, WAZ, and WPX awards — they're just regular QSOs as far as the awards are concerned.

> **73 de N8SDR — chase those entities!**