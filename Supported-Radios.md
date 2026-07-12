# Supported Radios

SDRLoggerPlus connects to your rig three ways, and **more than one can run at once**. It
reads frequency / band / mode live and (where the link supports it) tunes the radio back.

> **Legend:** ✅ supported today

## Connections

| Connection | Radios | Reads | Tunes | Panadapter |
|---|---|:---:|:---:|:---:|
| **TCI** | [Lyra](https://github.com/N8SDR1/Lyra-SDR-cpp), Thetis, SunSDR / ExpertSDR3 | ✅ | ✅ | ✅ |
| **Hamlib** | Icom · Yaesu · Kenwood · Elecraft · FlexRadio · … (anything `rigctld` speaks) | ✅ | ✅ | — |
| **flrig** | Whatever flrig supports (auto-detects data-mode names) | ✅ | ✅ | — |

## TCI — the richest link ✅

**TCI** (Transceiver Control Interface) works with **Lyra**, **Thetis**, and **SunSDR /
ExpertSDR3**. Beyond tuning and reading the rig, TCI also drives the **panadapter**
(spectrum + waterfall) and the **S-meter**, and it's the connection the
**[Lyra Combo Link](Lyra-Combo-Link)** rides. New to Lyra? See the
**[Lyra landing page ↗](https://n8sdr1.github.io/Lyra-SDR-cpp/)**.

Add a TCI rig from the **Rig** panel → enter host + port (Thetis / Lyra expose the TCI
server port under their own Setup → CAT/TCI). SDRLoggerPlus **checks the connection before
saving**, so a wrong port tells you immediately instead of leaving a rig that never connects
— and saved rigs have an **Edit** button to change the name, host, or port later.

## Hamlib — universal CAT ✅

**Hamlib** covers just about every modern radio (Icom, Yaesu, Kenwood, Elecraft, FlexRadio,
and more) over `rigctld`. Pick your model, set the serial/network connection, and
SDRLoggerPlus tunes and reads the rig. Hamlib is bundled with the desktop builds — no
separate install. No panadapter (that needs TCI).

## flrig — rig database bridge ✅

**flrig** connects over XML-RPC to flrig's own rig database and auto-detects data-mode
names. Tune + read; no panadapter.

---

**See also:** [Quick Start](Quick-Start) · [The Lyra Combo Link](Lyra-Combo-Link) · [Feature Status](Feature-Status)
