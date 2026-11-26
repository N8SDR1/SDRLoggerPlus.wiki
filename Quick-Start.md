# Quick Start

From download to your first logged QSO in a few minutes.

## 1. Install

Grab the latest build for your OS from the **[Releases page](https://github.com/N8SDR1/SDRLoggerPlus/releases/latest)** and run it:

- **Windows** — `SDRLoggerPlus-X.Y.Z-win-x64.exe` (NSIS installer)
- **macOS** — `SDRLoggerPlus-X.Y.Z-mac-arm64.dmg`
- **Linux** — `SDRLoggerPlus-X.Y.Z-linux-x86_64.AppImage` (mark executable, then run)

Full detail on the **[Installation](Installation)** page.

## 2. Set your station

Open **Settings** (⚙ in the header) → **Station** and enter your **callsign**, name, and grid.
Callbook lookups need your call. While you're there, add a callbook under
**Settings → Web Logbooks → QRZ** (or HamQTH) so lookups auto-fill name / country / grid.

## 3. Connect a radio (optional)

From **Settings → Station**, pick a connection — see **[Supported Radios](Supported-Radios)**:

- **TCI** (Lyra / Thetis / SunSDR) — also lights up the **panadapter** and S-meter. Adding a TCI rig runs a quick connection check first, so a wrong port tells you right away.
- **Hamlib** — universal CAT for Icom / Yaesu / Kenwood / …, **bundled, nothing to install**. Choose your radio from **Popular Radios** by the name on its front panel and the speed, bits and PTT are filled in — then pick the port, which is labelled with the device behind it. It also tells you the one setting *on the radio* that has to match.
- **flrig** — bridge to flrig's rig database.
- **FlexRadio** 🧪 — 6000-series (SmartSDR), auto-discovered on your LAN; connects alongside SmartSDR.

With a radio connected, frequency / band / mode track automatically as you tune. While the **Following** badge in Log Entry is on, every contact is logged at the rig's current frequency.

## 4. Log a QSO

In the **Log Entry** panel, type a callsign — the callbook lookup fills in name, country,
grid, and distance/bearing, and the 2D map / 3D globe focuses the station. Fill RST, add any
notes, and hit **Log QSO**. Your contact drops into **Log History** and counts toward every
award tracker. The summary line includes a **LoTW** count — individual contacts LoTW has
confirmed, not a DXCC total.

**History On/Off.** As you type, Log History filters to that call. The same happens for a
WSJT-X / JTDX DX Call and a cluster-spot click. The switch next to the callsign turns that
filter off; the lookup still fills. You can also type a call in the **QRZ Profile** panel —
it looks the station up and fills Log Entry with the same call.

**Edit QSO** (open a row) can mark LoTW, eQSL, QRZ, and card received, plus card sent.

**Super Check Partial + call history.** As you type, a suggestion dropdown offers matching
calls — **calls you've worked before sort to the top** with a green dot and a *last-worked
band · date* hint, followed by a master list of active stations. Arrow into the list and
**Tab/Enter** to pick one (plain **Enter still logs the QSO** if you haven't arrowed in);
picking a call **prefills name, grid, QTH and county from the last time you worked them** —
empty fields only, so a rover's new grid/QTH always wins. Keep the master list current with
**Settings → Station → Callsign Suggestions → Update master list** (downloads the latest
~50k-call MASTER.SCP from supercheckpartial.com); a built-in seed works until you do.

Pick your **log mode** with the General / **POTA** / **SAT** tabs at the top of Log Entry
(remembered across sessions).

## 5. Arrange your workspace

Every panel **docks and drags** — grab a title bar to move, split, or tab panels however you
like, and it's remembered across sessions. Save named layouts under
**Settings → Appearance → Layout Presets**.

---

## Next steps

- 📻 **[Supported Radios](Supported-Radios)** — TCI / Hamlib / flrig detail
- ⭐ **[The Lyra Combo Link](Lyra-Combo-Link)** — the deep two-way tie-in with Lyra
- ✅ **[Feature Status](Feature-Status)** — everything the app does
- 📖 **In-app Help** — the full manual lives in **About → Help**

**See also:** [Installation](Installation) · [Troubleshooting](Troubleshooting)
