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

**Hamlib** covers just about every modern radio (Icom, Yaesu, Kenwood, Elecraft, and more).
**Nothing to install:** SDRLoggerPlus carries its own copy of the Hamlib library and talks
to it directly — no separate Hamlib download, and no `rigctld` daemon to start. No
panadapter (that needs TCI).

### Start with "Popular Radios"

**Settings → Station → Hamlib** leads with a shortlist — pick the name printed on your front
panel and the speed, bits and PTT settings are filled in, leaving only the COM port to
choose:

> IC-7300 · IC-7610 · IC-9700 · IC-705 · IC-7100 · IC-7851 · FT-710 · FTDX10 · FTDX101 ·
> FT-991A · FT-891 · FTDX3000 · TS-590SG · TS-890S · TS-990S · TS-480 · K4 · K3 · KX3 · KX2

It also tells you the one setting **on the radio** that has to agree — Icom's CI-V USB baud
and echo-back, Yaesu's CAT RATE — which is what most "it won't connect" reports turn out to
be.

> 🧪 Those starting values come from each radio's documentation, not a bench. The app marks
> them as unconfirmed until an operator verifies them on the actual rig — if one works, or
> needed a change, please
> [tell us](https://github.com/N8SDR1/SDRLoggerPlus/issues) so we can mark it verified.

**This shortlist is a shortcut, not a compatibility list.** *Show all models* opens the full
searchable list, which comes from the Hamlib library itself — a radio missing from the
shortlist is not unsupported.

### Picking the right COM port

The port list names the device behind each port — *"COM3 — Silicon Labs CP210x USB to UART
Bridge"* — and sorts real USB hardware above virtual ports. Worth knowing: **many modern Icom
and Yaesu radios present two ports over a single USB cable**, and the wrong one behaves
exactly like a dead cable. If the first doesn't answer, try the other.

### Bluetooth and Wi-Fi radios (IC-705 and similar)

**Bluetooth 🧪 — our side works, the radio's side is unconfirmed.** Pair the radio in Windows
and its serial port appears in the list labelled *Bluetooth*, ready to pick like any USB port.
Whether the radio then **accepts** the connection is up to the radio.

> On our one test, an IC-705 paired cleanly and Windows created the outgoing serial port bound
> to the radio — but opening that port failed with *"the remote system is not available"*. That
> held at every baud rate, with the radio registered as a **data** device, with USB unplugged,
> on a registry verified free of duplicate COM registrations, and identically from a bare
> `SerialPort.Open()` with SDRLoggerPlus not running at all. So the radio is not accepting the
> serial connection; it is not a logger or Hamlib problem. We don't know *why* the radio
> declines it. If yours behaves differently, please
> [tell us](https://github.com/N8SDR1/SDRLoggerPlus/issues) — we'd like to mark this confirmed.

**Wi-Fi is different.** Icom's network control uses their own RS-BA1 protocol rather than CAT
over a serial link, so it isn't something SDRLoggerPlus drives directly. To work over Wi-Fi,
run **[wfview](https://wfview.org/)** — which does speak that protocol — and point
SDRLoggerPlus at its `rigctld` server (**Hamlib → NET rigctl**).

### A note on PTT

SDRLoggerPlus only ever **reads** PTT, to show whether you're transmitting — it never keys
your radio. So there's a single setting under **Advanced**: read it over CAT, or don't.
There's deliberately no DTR/RTS option; those gain nothing when nothing transmits, and
they're the lines many interfaces key from.

### Linux

Linux builds use your distribution's Hamlib rather than a bundled copy. If the model list
comes up empty, install it — `sudo apt install libhamlib4` (Debian/Ubuntu) or
`sudo dnf install hamlib` (Fedora) — or grab it from
**[hamlib.github.io](https://hamlib.github.io/)**. (Rotator control is the one feature that
wants Hamlib's command-line tools installed on every platform.)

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

> 🧪 **Still in testing.** Early testers confirmed a Flex being discovered, connected, and
> logging the correct frequency — but also hit a fault where the radio was **only detected on
> the first run** and never again afterwards. That was a startup race between the radio's
> announcement and the app's window opening, and it's **fixed in v2.9.0**. What still needs
> confirming is a Flex surviving a **close-and-reopen** cycle. If you have a 6000-series, please
> try it and [tell us](https://github.com/N8SDR1/SDRLoggerPlus/issues) whether it's discovered,
> connects, and tunes the right slice.

## Running alongside WSJT-X / JTDX / MSHV / VarAC

You do **not** need a COM-port splitter, and we'd steer you away from one: a splitter copies
bytes, but CAT is request-and-response, so two applications polling one radio end up reading
each other's replies. Two clean ways instead:

1. **Let the digital app own the radio** *(simplest, and best for FT8/FT4)* — give WSJT-X /
   JTDX / MSHV the CAT port and don't connect a rig in SDRLoggerPlus at all. It follows along
   over UDP, reading the dial frequency and mode from the decoder, and **double-clicking a
   decode** asks your decoder to call that station — so *it* does the tuning, on the port it
   already owns. Nothing shared, nothing to conflict.
2. **Give the port a single owner** *(when more than one app must command the rig)* — run
   **flrig** or Hamlib's **`rigctld`** as the one process holding the serial port, then point
   everything at it over the network: WSJT-X, JTDX, MSHV, VarAC **and** SDRLoggerPlus. Both are
   already supported here — pick **flrig**, or **Hamlib** with the *NET rigctl* model.

If your radio has **two CAT interfaces** (many do — USB plus a rear serial or LAN port),
that's a third option: give one to the digital app and the other to SDRLoggerPlus.

---

**See also:** [Quick Start](Quick-Start) · [The Lyra Combo Link](Lyra-Combo-Link) · [Feature Status](Feature-Status)
