# The Lyra Combo Link ⭐

The headline feature — a deep two-way link between SDRLoggerPlus and
**[Lyra](https://github.com/N8SDR1/Lyra-SDR-cpp)**, our sibling SDR console. It rides the
**same TCI connection** you already use to see the panadapter and tune the radio, so there's
**no bridge app and nothing extra to install**. Turn it on and the logger and the radio start
working as one station.

> **Lyra** is a native C++/Qt SDR transceiver for the Hermes Lite 2 / 2+.
> 🌐 **[Lyra landing page](https://n8sdr1.github.io/Lyra-SDR-cpp/)** · 📦 **[Lyra on GitHub](https://github.com/N8SDR1/Lyra-SDR-cpp)** · ⬇️ **[Download Lyra](https://github.com/N8SDR1/Lyra-SDR-cpp/releases/latest)**

## Turn it on

Lyra is the master. In **Lyra → Settings → Network → TCI server**, enable **"SDRLogger+
Combo."** Connect SDRLoggerPlus to that TCI server (Rig panel → TCI — see
**[Supported Radios](Supported-Radios)**), and SDRLogger+ shows a read-only `● Lyra Combo`
badge in the Log Entry header while it's linked.

---

## What you get

### ⌨️ A hands-free CW workflow
Working CW in Lyra? Grab a callsign in **Lyra's CW decoder** and it lands straight in the
SDRLoggerPlus **Log Entry** and **fires the callbook lookup** — no re-typing what you just
copied. The first name the callbook resolves **flows back into Lyra's CW Console** as the
`{NAME}` macro token, so a macro like *"TNX `{NAME}` 73"* fills itself. And a Lyra CW macro
carrying the **`{LOG}`** tag **logs the whole QSO from Lyra** — send your 73 and log it in a
single keystroke, without ever leaving the paddle.

> **Benefit:** copy → log → personalized 73, all without touching the mouse or keyboard.

### 📇 Automatic pre-filling
The moment a call arrives (grabbed from CW, clicked from a spot, or typed), the callbook
lookup **pre-fills name, country, grid, and distance/bearing**, and the 2D map / 3D globe
focuses the station — so the entry is essentially complete before you say a word.

> **Benefit:** less typing, fewer busted calls, and full context on the op instantly.

### 📊 Auto RST — the received "S" fills itself
The **S** of your **RST-Rcvd** fills **automatically** from the shared signal meter over the
TCI link — **peak-held over the exchange** and **gated by Lyra's SNR** so band noise never
reads as signal. The `S-auto` toggle by the RST-Rcvd field shows **auto / manual** and
**re-arms for each new QSO**; type your own value any time and it latches to manual.

> **Benefit:** an honest, measured signal report with zero effort — and you can always
> override it.

### 📡 Spot & call sync
Click a **DX spot** or select a call in SDRLoggerPlus and **Lyra's His Call follows**; spots
can also be pushed onto Lyra's panadapter as **click-to-tune** markers. It works both
directions, so whichever app you're driving, the other keeps up.

> **Benefit:** chase spots from the logger and the radio is already pointed at them.

### 🔁 Band / mode / frequency stay in step
Change band, mode, or frequency on either side and the two stay synchronized over the shared
TCI link — the logger always knows exactly what the radio is doing (and logs the right
band/mode automatically).

### 🔌 Set-and-forget resilience
If Lyra restarts, the link **reconnects on its own** — no re-pairing, no fiddling.

---

## What it does *not* touch

Transmit power, TX audio, and radio protection stay **entirely in Lyra** — the Combo Link
only shares **logging data** (calls, names, spots, signal reports, band/mode). Your transmit
chain is never reached across the link.

## Requirements

- **Lyra** with the SDRLogger+ Combo option enabled (a recent Lyra release — grab it from the **[Lyra landing page](https://n8sdr1.github.io/Lyra-SDR-cpp/)**).
- SDRLoggerPlus connected to Lyra's **TCI server** (the normal TCI radio connection).

---

**See also:** [Supported Radios](Supported-Radios) · [Feature Status](Feature-Status) · [Lyra landing page ↗](https://n8sdr1.github.io/Lyra-SDR-cpp/)
