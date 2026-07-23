# Supported Radios

SDRLoggerPlus connects to your rig four ways, and **more than one can run at once**. It
reads frequency / band / mode live and (where the link supports it) tunes the radio back.

> **Legend:** ✅ supported today · 🧪 in testing (new, not yet hardware-verified)

## Connections

| Connection | Radios | Reads | Tunes | Panadapter |
|---|---|:---:|:---:|:---:|
| **TCI** | [Lyra](https://github.com/N8SDR1/Lyra-SDR-cpp), Thetis, SunSDR / ExpertSDR3 | ✅ | ✅ | ✅ |
| **Hamlib** | Icom · Yaesu · Kenwood · Elecraft · … (anything `rigctld` speaks) | ✅ | ✅ | — |
| **flrig** | Whatever flrig supports (auto-detects data-mode names) | ✅ | ✅ | — |
| **FlexRadio** 🧪 | FlexRadio 6000-series (SmartSDR), auto-discovered on the LAN | ✅ | ✅ | — |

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

## FlexRadio — native SmartSDR 🧪

**Native support for FlexRadio 6000-series** radios (SmartSDR). Flex radios are
**auto-discovered** on your LAN — there's no host or port to enter. Open
**Settings → Station → Radio Type → FlexRadio**; any powered-on 6000-series radio
appears in the list, click to connect. SDRLoggerPlus connects to the radio's control
API **alongside SmartSDR** (or Aether) — the API is multi-client, so you don't have to
close anything — follows the active slice, and tunes frequency / mode.

> 🧪 **In testing.** Native FlexRadio support is new and has **not yet been verified on
> hardware**. If you have a Flex 6000, please try it and
> [open an issue](https://github.com/N8SDR1/SDRLoggerPlus/issues) with what you see —
> especially whether the radio is discovered, connects, and tunes the right slice.

---

**See also:** [Quick Start](Quick-Start) · [The Lyra Combo Link](Lyra-Combo-Link) · [Feature Status](Feature-Status)
