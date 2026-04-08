# DX Cluster & Propagation

SDRLogger+ includes a live DX Cluster feed and a real-time propagation data panel — essential tools for working DX, chasing new entities, and knowing when the bands are open.

---

## What is a DX Cluster?

A DX Cluster is a worldwide network of servers where amateur radio operators post **"spots"** — real-time reports of stations they've heard or worked on a given frequency. When a DXpedition is active on 21.025 MHz, within seconds spots start appearing from operators around the world, including the frequency, signal quality, and the spotter's callsign.

For newer hams: the DX Cluster is essentially a crowdsourced, real-time band activity feed. It's one of the most powerful tools for finding rare DX, knowing which bands are open, and finding a new DXCC entity before the pileup gets too thick.

---

## Telnet Server Setup

SDRLogger+ connects to a DX Cluster via Telnet. Configure this in Settings:

1. Open **Settings** from the navigation bar.
2. Scroll to the **DX Cluster** section.
3. Enter the **Server address** and **Port** for your chosen cluster.
4. Enter your **Callsign** — most clusters require a callsign to log in.
5. Click **Save Settings**. SDRLogger+ will connect and begin receiving spots.

> **Tip:** Choose a cluster geographically close to you for the freshest spots from your part of the world. European operators may prefer EU-based clusters; North American operators should choose NA clusters.

---

## Popular Cluster Servers

| Server | Port | Region | Notes |
|--------|------|--------|-------|
| `dxc.kg5nd.com` | `7373` | North America | Popular, reliable NA cluster |
| `cluster.dx.to` | `8000` | International | Large aggregated feed |
| `dx.ve7cc.net` | `23` | North America | VE7CC DX Spider node |
| `dxc.nc7j.com` | `7373` | North America | Western US |
| `gb7mbc.spoo.org` | `7373` | Europe | UK-based cluster |
| `db0sue.de` | `8000` | Europe | German DX Spider node |
| `dxc.ai9t.com` | `23` | North America | Illinois-based node |

> **Note:** Cluster availability can change. If a server stops responding, try another from the list above or search for a current list at [dxcluster.info](http://www.dxcluster.info/).

---

## How Spots Appear in SDRLogger+

Incoming DX spots are displayed in the cluster panel with the following information:

| Field | Description |
|-------|-------------|
| **Callsign** | The DX station being spotted |
| **Frequency** | The frequency in kHz |
| **Spotter** | The callsign of the operator who posted the spot |
| **Comment** | Free-text from the spotter (signal report, mode, etc.) |
| **Time** | UTC time of the spot |

### Clicking a Spot

Clicking any spot in the cluster list automatically:
1. **Pre-fills the logging form** with the spotted callsign, frequency, and mode.
2. **Tunes your radio** to the spotted frequency and mode (via TCI → flrig → HamLib → OmniRig, whichever is active).
3. Triggers a **QRZ/HamQTH lookup** for the spotted callsign.

For TCI/Thetis users, digital modes are automatically translated to the correct Thetis modulation: FT8, FT4, JS8, DATA, WSPR, VarAC, PSK31, and DIGI all map to **DIGU** (Digital Upper); RTTY-R maps to **DIGL**. USB, LSB, CW, AM, and FM pass through unchanged.

This makes chasing a spot a single click away — click, listen, work 'em, save.

---

## Solar Propagation Data Panel

SDRLogger+ displays live solar and geomagnetic data sourced from NOAA/SWPC. This panel updates periodically and gives you a quick read on current HF propagation conditions.

### Key Indicators

| Index | What It Measures | What You Want |
|-------|-----------------|---------------|
| **SFI** (Solar Flux Index) | Solar radiation intensity at 10.7 cm wavelength. Higher SFI = more ionization of the F2 layer = better HF propagation, especially on the higher bands. | Higher is better (90+ is decent; 150+ is great) |
| **A-Index** | 24-hour average geomagnetic activity. A daily stability measure. | Lower is better (under 10 = stable; over 30 = disturbed) |
| **K-Index** | Real-time geomagnetic disturbance, updated every 3 hours. The most immediate indicator. | Lower is better (0–1 = quiet; 4+ = disturbed; 5+ = storm) |

### Color Coding

SDRLogger+ color-codes these indices for a quick visual status:

| Color | Meaning |
|-------|---------|
| 🟢 **Green** | Good conditions — bands likely open |
| 🟡 **Yellow** | Fair conditions — some degradation possible |
| 🔴 **Red** | Poor conditions — geomagnetic disturbance, bands may be disturbed or closed |

> **Note:** The K-Index is the most time-sensitive indicator. A K-Index of 3 or 4 can shut down polar paths while leaving equatorial paths open. Watch it closely during auroral periods.

---

## Live Band Condition Heatmap

The band condition heatmap provides a visual overview of which amateur bands are likely open from your location at the current time of day, based on solar data and propagation modeling.

- Bands are listed (e.g., 160m through 10m).
- Each band shows a color indicating expected propagation quality.
- Conditions update as solar data refreshes.

> **Tip:** Use the heatmap as a starting point, not a guarantee. Actual conditions vary by path, your antenna, and local noise levels. The cluster spots themselves are often the best real-world indicator of what's actually open.

---

## Tips for DX Chasing with SDRLogger+

- **Filter by band** — If you're only on 20m, filter the cluster to 20m spots to reduce clutter.
- **Watch for new entities** — DXCC prefix lookup is built in. Spots from rare prefixes stand out.
- **Click fast** — Popular DX stations can be on the air for minutes. Click the spot, tune, and get in the pileup.
- **Check SFI before operating** — If SFI is below 70 and K-Index is above 3, don't expect 10m to be open. Head to 40m or 80m instead.
- **Solar flux peaks around solar maximum** — We're in Solar Cycle 25, which peaked around 2025. Enjoy the conditions while they last!
- **Use the comment field** — Spotters often note the mode (`FT8`, `CW`, `SSB`) and signal quality (`599`, `loud`). Read the comments before calling.

