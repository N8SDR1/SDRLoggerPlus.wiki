# CW Keyer and Decoder

SDRLogger+ includes a full-featured CW (Morse code) page with a live audio decoder, waterfall display, keyboard keyer, macro system, and contest serial number tracking — all integrated with your radio and log.

---

## Accessing the CW Page

Click the **CW** button in the main header navigation bar to open the CW page. It opens in the same browser tab, with the waterfall and controls filling the screen.

---

## Audio Source Selection

Before the decoder can work, you need to tell SDRLogger+ where to get its audio.

| Source | Description |
|--------|-------------|
| **TCI Audio** | Receives the demodulated audio stream directly from Thetis over TCI. Recommended — no microphone needed, and the audio is clean and pre-filtered. |
| **Microphone** | Uses your selected system microphone input. Useful if TCI audio is not available. |

Select your audio source from the dropdown at the top of the CW page, then confirm the waterfall becomes active.

> **Tip:** TCI Audio is strongly recommended over microphone input. It provides a cleaner signal, eliminates room noise, and keeps everything digital end-to-end.

---

## Waterfall Display

The waterfall is the central visual element of the CW page.

- **X axis** — Frequency (Hz), showing the audio passband of your receiver.
- **Y axis** — Time, with the most recent audio at the bottom and older audio scrolling up.
- **Brightness** — Signal strength. Stronger signals appear brighter/whiter; weak signals are dim.

Watch for bright vertical lines — those are CW signals. The decoder automatically tracks the strongest signal within the selected tone range.

---

## Tone Hz, AFC, Snap, and Exact

### Tone Hz Slider
Sets the center frequency (in Hz) where the decoder listens within the audio passband. Drag the slider or click on the waterfall to set it.

### AFC — Auto Frequency Control
When **AFC** is enabled, the decoder automatically tracks small frequency drift in the received signal. This is especially useful for operators who are slightly off frequency.

### Snap Button
Clicking **Snap** moves the tone cursor to the nearest signal peak detected in the waterfall. Handy for quickly locking onto a signal you can see.

### Exact Button
**Exact** locks the decoder precisely to the current tone frequency with no drift compensation. Use this when you want to monitor a specific frequency with no automatic adjustment.

---

## Squelch and Threshold Controls

| Control | Description |
|---------|-------------|
| **Squelch** | Sets the minimum signal level required to activate the decoder. Raise it to suppress noise; lower it for weak signal work. |
| **Threshold** | Fine-tunes the on/off detection sensitivity for individual dits and dahs. |

> **Tip:** Start with squelch low, then raise it slowly until background noise stops triggering false decodes. The sweet spot varies by band conditions.

---

## Sending CW

SDRLogger+ can key your radio via TCI (if Thetis supports TCI keying) or through your configured interface.

### Keyboard Input
Type in the **Send** text box and press **Enter** (or click Send) to transmit. The text is converted to Morse and sent in real time.

### Speed (WPM) Control
Use the **WPM** slider to set your sending speed in words per minute. Common contest speeds are 25–35 WPM; rag-chewing is typically 15–20 WPM.

### Sidetone
Enable sidetone to hear your sent CW in your headphones. The sidetone tone matches the decoder's Tone Hz setting for a consistent pitch.

> **Note:** Break-in (QSK) and semi break-in behavior is configured in **Thetis**, not in SDRLogger+. Configure your preferred break-in delay in the Thetis CW settings.

---

## Macro Messages

Macros let you send pre-programmed messages with a single click — essential for contest operating and quick exchanges.

### Supported Variables

| Variable | Replaced With |
|----------|---------------|
| `{MYCALL}` | Your callsign (from Settings → My Station) |
| `{MYNAME}` | Your name (from Settings → My Station) |
| `{HISCALL}` | The callsign currently in the QSO logging form |
| `{NR}` | The current contest serial number |

### Example Macros

```
CQ CQ DE {MYCALL} {MYCALL} K
{HISCALL} DE {MYCALL} UR 5NN {NR} {NR} TU
TU {HISCALL} 73 DE {MYCALL} SK
```

Macros are configured on the CW page and saved with your settings.

---

## Auto-Log 73

When **Auto-Log 73** is enabled, SDRLogger+ automatically fires the **Save QSO** action whenever `73` is detected in the outgoing CW stream. This means as soon as you send your sign-off, the QSO is logged without any extra clicks.

> **Tip:** Auto-Log 73 is a major time-saver during contests and pile-ups. Combined with `{NR}` auto-increment and macros, you can log a complete QSO with zero manual data entry.

---

## Contest Serial Number Tracker

The **NR** (serial number) counter tracks your current contest QSO number.

- Displayed prominently on the CW page.
- Automatically increments each time a QSO is saved.
- Resets when you start a new log session or manually reset it.
- Used in macros via the `{NR}` variable.

---

## Tips for Best Decoding Results

- **Use TCI Audio** — The cleanest possible source gives the decoder the best chance.
- **Tune carefully** — Center the signal on the waterfall before enabling AFC.
- **Adjust squelch** — Too low = noise-triggered false decodes. Too high = missed characters.
- **Speed matching** — The decoder auto-detects speed, but it works best when the sender's speed is fairly consistent.
- **Narrow filter** — Use a narrow CW filter in Thetis (250–500 Hz) to reduce interference from adjacent signals.
- **Watch for AFC drift** — If AFC is chasing noise, disable it and use Snap to lock manually.
- **Waterfall brightness** — If the waterfall looks washed out or too dark, check your audio levels in Thetis.
