# Changelog

SDRLogger+ version history. Each version is tagged and released on GitHub with a detailed changelog entry.

---

## Full Changelog

The complete, detailed changelog is maintained in two places:

- **In the repository:** [`CHANGELOG.txt`](https://github.com/N8SDR1/SDRLoggerPlus/blob/main/CHANGELOG.txt) in the repository root.
- **Inside the app:** Navigate to `/changelog` in your running SDRLogger+ instance (e.g., `http://127.0.0.1:5000/changelog`) to view the changelog directly in the browser.

The in-app changelog always reflects the version you have installed.

---

## Version History Summary

| Version | Highlights |
|---------|------------|
| **v1.08** | 🗺 **Map Upgrade Release** — new Distance Map style picker (Settings → Station & Rig → Voyager / Positron / Dark Matter); hot-swaps in place; never affects distance/bearing math. 🛰 **SAT map accuracy pass** — switched to Web Mercator + CartoDB Dark Matter for pixel-perfect station-marker alignment (no more ND drift); footprint now prefers controller's own value (matches S.A.T. MAP panel) with 5°-elevation geodesic-polygon fallback; satellite-name label refreshes when bird changes; station marker always honors typed grid (S.A.T. GPS only as last resort); marker tooltip shows source + lat/lon for verification. 🛰 RBN band-opening alerts now respect live Settings checkboxes immediately on save (WebSocket handlers detached before close to kill the async-close race). All v1.07 propagation-forecast features roll forward unchanged. |
| **v1.07** | 📡 **Propagation Forecast** — new in-app HF propagation predictor. 📡 VOACAP chip in the QSO entry panel opens a dedicated forecast popup for the current callsign (grid auto-resolved via QRZ/HamQTH). Per-path band-by-band reliability + estimated SNR in dB, plus a 24-hour UTC chart. Full link-budget math: EIRP from your TX power + antenna gain, CCIR Rec P.372 noise model by environment (quiet → city), per-hop free-space + ionospheric loss, K-index geomagnetic penalty, auroral absorption on polar paths, summer sporadic-E boost, optional long-path mode. New **📡 Propagation** Settings tab (TX power, TX/RX antenna gain, noise env, Es enable, long-path, chip on/off). Self-labeled as SDRLogger+'s own simplified estimate with prominent CTA link to voacap.com; large readable popup with ← Return to SDRLogger+ button that re-focuses the main window (no new tab). All math runs client-side — no impact on TCI / SAT / cluster / solar polling. All v1.06.1 features (sat map, per-mode layouts, panadapter coloring) roll forward unchanged. |
| **v1.06.1** | 🛰 **Satellite Map Panel** (SAT mode) — full-globe Blue Marble map with live sub-point, yellow footprint coverage circle, beam line, and ~3-orbit SGP4 ground track from Celestrak TLEs; auto-swaps in for the Distance Map on entering SAT mode; 🧭 **Per-mode dock layouts** — General / POTA / SAT each remember their own panel arrangement independently; 🎨 **Panadapter Spot Coloring** — category-based colors for spots pushed to Thetis (Needed Entity / New Band / New Mode / Standard / Hot List), all five user-configurable via color pickers; canonical uppercase cache key fixes stale-color misfires; 🎨 Mode toggle made more legible (bigger font/padding, 📓 General icon added for parity with 🏕 POTA / 🛰 SAT); Rotator Control panel auto-hides in SAT mode; removed redundant "SDR Logbook" header label |
| **v1.06** *(pre-release)* | ⚡ **SAT Performance & Polish + UI fixes** — Mode-gated SAT listeners (UDP ports only opened in 🛰 SAT mode); /adif background poller bypasses firmware UDP delay (<3s QSO arrival); smart 5-minute window dedup prevents multi-path duplicates; new 🧹 Dedupe button for legacy cleanup; in-memory dedup index eliminates 5-7s lag on large databases; launcher fix so SAT listener threads correctly start in installed builds; recommended QSO LOG TYPE updated to N1MM (fastest); 🔧 **Spothole "All sources" save fix** (no more silent revert to "DX Cluster only"); 🆕 **QRZ Button Behavior toggle** (popup vs new browser tab); band activity heatmap now refreshes every 60s |
| **v1.05** | 🛰 **The Satellite + Awards Update** — Full CSN Technologies S.A.T. controller integration (live AZ/EL, Doppler-corrected freqs, real-time QSO push via ADIF-over-UDP, one-click /adif log fetch with duplicate detection, dedicated SAT mode + UI, gold S.A.T. badge); 🏆 **Awards Dashboard** (DXCC, WAS, WAZ, WPX trackers with band/mode breakdown); System tab cleanup (cleaner update notifier, settings export to backup folder) |
| **v1.04 Beta** | 🚀 Performance & Stability — QSO save uploads moved to background thread (eliminates 35s UI freeze); reduced HTTP timeouts; lightning source toggles properly disable on save; lightning status clears immediately on settings change; dock panel heights persist across restarts; CW window position/size persists across opens |
| **v1.03** | ⚡ Lightning Detection (Blitzortung + NOAA/NWS + Ambient Weather, 3-tier colour-coded banner, disclaimer + acceptance gate, 90s polling); Browse buttons for file/directory settings fields; ADIF import confirmation dialog; MSHV field stripping (whitelist-only parsing); Help icon → ?; POTA spot sorting fix; stroke callsign map/distance fix |
| **v1.02** | DXCC Entity Lookup (cty.dat — entity, continent, CQ/ITU zone below callsign); Worked-Before indicators (green = new entity, cyan = new band/mode); DX Cluster & POTA spot colour-coding; ADIF File Monitor (2 slots, byte-offset tracking for VarAC/MSHV); Tabbed Settings (5 tabs); Tabbed Help Guide (6 tabs); P2P field fix |
| **v1.01** | **First full release!** POTA Spots (live pota.app feed, DX return button, smart P2P fill); Delete Database; Contest/Event/Park rename; CW Snap/Exact always-lit toggle; TX input auto-clear; column resize fix; wider default columns; updated credits |
| **v0.53 Beta** | (Rolled into v1.01) |
| **v0.52 Beta** | Major CW decoder overhaul (lookback edge buffer, reduced MF smearing, noise floor holdoff, peak re-snap, wider space classifier, faster bootstrap, sample-based timing, Morse table fixes); update notification pre-release fix; PayPal link fix |
| **v0.51 Beta** | CW decoder threshold range to 90%; proportional hysteresis; PayPal donation link fix |
| **v0.50 Beta** | RBN Band-Opening Alerts (6m/2m/70cm/10m with distance-based detection via skimmer grids, voice announce, per-band cooldown); Update notification (checks GitHub on startup, clickable banner badge); QSO Log search adds Remarks & Contest/Event; QSO Log Prev/Next pagination with dynamic page sizing; Panel vertical resize for QSO Log, DX Cluster, Distance Map; DX Cluster scrolling; 70cm band mapping |
| **v0.49 Beta** | Installer fixed (launcher.py entry point restored); CW decoder: DSP Filter + Noise Blanker toggles for conventional rigs, Farnsworth spacing support, AFC multi-signal rejection, QSB/fading recovery; Club Log credential test switched to getlotwstate.php |
| **v0.47 Beta** | K1EL WinKeyer hardware CW keyer — full implementation with settings UI, auto-detect COM ports, amber badge, PINCFG/Mode Register/PTT/WPM protocol commands, auto-reconnect manager thread; dedicated WinKeyer setup guide + settings reference in help; JSON poller error guards |
| **v0.46 Beta** | Club Log credential handling overhauled — passwords no longer pass through URL encoding; correct `application/x-www-form-urlencoded` format; nginx vs PHP 403 distinguished in debug log |
| **v0.45 Beta** | OmniRig removed; WinKeyer protocol fixes (8N2, correct mode register, init sequence); Club Log simplified (no API key, Upload Designator added); HamLib IC-9100 model corrected to 3068; QRZ subscription link updated; CW audio buffer fix; WinKeyer settings expanded |
| **v0.44 Beta** | TCI band change QSY from QSO panel; digital spots (FT8/FT4/JS8/DATA/VarAC) → DIGU on Thetis; WinKeyer CW keyer; flrig bidirectional band/mode control; flrig Digital/RTTY Mode Name fields; ITU Region selector; WARC bands; TCI enable/disable toggle; Debug & Diagnostics |
| **v0.43 Beta** | Club Log real-time upload; ARRL LoTW TQSL CLI upload; eQSL.cc upload; rotator polling improvements |
| **v0.42 Beta** | ARRL LoTW upload via TQSL CLI (`-x` flag, no GUI required); Station Location name configuration |
| **v0.41 Beta** | Major layout redesign — dual control columns, larger fonts throughout, Snap button repositioned on CW page, general UI polish |
| **v0.40 Beta** | CW waterfall layout improvements; AFC and tone controls refinement; waterfall performance optimizations |
| *(earlier versions)* | See [`CHANGELOG.txt`](https://github.com/N8SDR1/SDRLoggerPlus/blob/main/CHANGELOG.txt) for full history |

> **Tip:** Always check the [releases page](https://github.com/N8SDR1/SDRLoggerPlus/releases/latest) and the in-app `/changelog` after updating to see exactly what changed in the new version.

---

## Reporting Issues

Found a bug or have a feature request?

- Open an issue on [GitHub](https://github.com/N8SDR1/SDRLoggerPlus/issues)
- Or join the [Discord community](https://fluxer.gg/7UNSp5nW) and post in the support channel

Please include your SDRLogger+ version, Windows version, and a description of the steps to reproduce the issue.
