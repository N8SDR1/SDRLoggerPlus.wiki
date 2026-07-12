# The Lyra Combo Link ⭐

The headline feature — a deep two-way link with **[Lyra](https://github.com/N8SDR1/Lyra-SDR-cpp)**,
our sibling SDR console, that rides the **same TCI connection** you already use. No bridge
app, no extra setup.

## Turn it on

Lyra is the master. In **Lyra → Settings → Network → TCI server**, enable **"SDRLogger+
Combo"**. Connect SDRLoggerPlus to that TCI server (Rig panel → TCI), and SDRLogger+ shows a
read-only `● Lyra Combo` badge in the Log Entry header while linked.

## What it does

- **Grab → Log Entry.** Grab a callsign in Lyra's CW decoder and it populates the Log Entry here + fires the callbook lookup.
- **Name back to Lyra.** The first name the callbook resolves flows back into Lyra's CW Console `{NAME}` macro token — so "TNX `{NAME}` 73" fills itself.
- **`{LOG}` logs the QSO.** A Lyra CW macro carrying the `{LOG}` tag auto-logs the current QSO here — send your 73 and log it in one keystroke.
- **Call push.** Click a spot or select a call here and Lyra's His Call follows.
- **Band / mode / frequency sync.** The two stay in step over the shared TCI link.
- **Auto received-S.** The **S** of your RST-Rcvd fills automatically from the shared signal meter — peak-held over the exchange, gated by Lyra's SNR so noise never reads as signal. The `S-auto` toggle by the RST-Rcvd field shows auto / manual and re-arms each new QSO; typing your own value latches it to manual.
- **Survives restarts.** If Lyra restarts, the link reconnects on its own.

> Transmit power, audio, and protection stay entirely in Lyra — the combo only shares logging data.

## Requirements

- **Lyra** with the SDRLogger+ Combo option enabled (a recent Lyra release).
- SDRLoggerPlus connected to Lyra's **TCI server** (this is the normal TCI radio connection — see **[Supported Radios](Supported-Radios)**).

---

**See also:** [Supported Radios](Supported-Radios) · [Feature Status](Feature-Status) · [Lyra on GitHub](https://github.com/N8SDR1/Lyra-SDR-cpp)
