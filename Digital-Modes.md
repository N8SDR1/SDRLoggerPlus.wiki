# Digital Modes Integration

SDRLogger+ can receive completed QSOs automatically from popular digital mode applications — no manual entry required. When your digital mode app logs a QSO, SDRLogger+ captures it and adds it to your log instantly.

---

## Overview

SDRLogger+ acts as a **listener**: it opens a UDP or TCP port and waits for QSO data from your digital mode software. When a QSO is completed in the external app, it sends the contact data to SDRLogger+ which then:

1. Receives the QSO data packet.
2. Parses the callsign, frequency, mode, RST, and other fields.
3. Adds the QSO to your SDRLogger+ log automatically.
4. Optionally triggers uploads to QRZ, LoTW, Club Log, etc.

---

## Supported Applications

| Application | Protocol | Notes |
|-------------|----------|-------|
| **WSJT-X** | UDP binary | The most common FT8/FT4/JT65 app |
| **JTDX** | UDP binary | Alternative to WSJT-X, same protocol |
| **MSHV** | UDP binary | Multi-mode digital, compatible with WSJT-X UDP format |
| **VarAC** | TCP (ADIF) | Winlink-compatible VARA HF chat/QSO app |
| **Log4OM** | UDP or TCP (ADIF) | Full-featured logging bridge |

---

## SDRLogger+ Settings

Before configuring your digital apps, enable the appropriate listeners in SDRLogger+ Settings:

1. Open **Settings** from the navigation bar.
2. Scroll to **Digital Mode Integration**.
3. Set the **UDP Port** to `2237` (default — matches WSJT-X default).
4. Set the **TCP Port** if using VarAC or Log4OM over TCP.
5. Check **Enable Digital UDP** and/or **Enable Digital TCP** as needed.
6. Click **Save Settings**.

> **Tip:** The UDP port `2237` matches WSJT-X's default. If you already have something else on that port, choose any unused port above 1024 and update both SDRLogger+ and your digital app to match.

---

## WSJT-X Setup

WSJT-X is the most popular FT8/FT4 application and the simplest to integrate.

1. Open WSJT-X → **File → Settings → Reporting** tab.
2. Under **UDP Server**, set:
   - **UDP Server (hostname or IP):** `127.0.0.1`
   - **UDP Server port number:** `2237` (or whatever you set in SDRLogger+)
3. Check **"Accept UDP requests"** — this allows SDRLogger+ to also query WSJT-X if needed.
4. Leave **"Notify on accepted UDP requests"** checked for confirmation popups (optional).
5. Click **OK**.

From this point on, every QSO you log in WSJT-X will automatically appear in SDRLogger+.

---

## JTDX Setup

JTDX uses the same UDP reporting format as WSJT-X. The setup is identical:

1. Open JTDX → **File → Settings → Reporting** tab.
2. Set **UDP Server** to `127.0.0.1` and port to `2237`.
3. Enable **"Accept UDP requests"**.
4. Click **OK**.

---

## MSHV Setup

MSHV (Multi-mode Slow HF) also supports the WSJT-X UDP protocol:

1. Open MSHV → **Setup** (gear icon or menu).
2. Find the **UDP logging** or **Network** section.
3. Set the UDP address to `127.0.0.1` and port to `2237`.
4. Enable UDP logging/reporting.
5. Save settings.

> **Note:** MSHV menu layout varies by version. Look for "UDP Server", "Log server", or "Network" in the settings.

---

## VarAC Setup

VarAC is a VARA HF digital chat application. It logs QSOs via TCP ADIF stream.

1. In SDRLogger+ Settings, note your **TCP Port** and ensure **Enable Digital TCP** is checked.
2. Open VarAC → **Settings → Log Integration** (or similar).
3. Set the **Log Server IP** to `127.0.0.1` (or your SDRLogger+ machine IP if running on a different PC).
4. Set the **Log Server Port** to your configured TCP port.
5. Enable TCP logging.
6. Save and restart VarAC if required.

---

## Log4OM Setup

Log4OM can bridge digital mode QSOs to SDRLogger+ over either UDP or TCP ADIF.

1. In Log4OM → **Settings → Interfaces**.
2. Configure the ADIF UDP or TCP output to point to `127.0.0.1` and your configured SDRLogger+ port.
3. Enable the output.
4. In SDRLogger+ Settings, make sure the matching port and protocol are enabled.

---

## How It Works (End to End)

```
[WSJT-X / JTDX / MSHV]
        |
   UDP packet (binary)
        |
        v
[SDRLogger+ UDP Listener :2237]
        |
   Parse callsign, freq, mode, RST
        |
        v
[QSO added to SDRLogger+ log]
        |
        v
[Optional: auto-upload to QRZ / LoTW / Club Log]
```

---

## Troubleshooting

### QSOs not appearing from WSJT-X
- Confirm the UDP port in WSJT-X matches the port in SDRLogger+ Settings.
- Make sure **"Accept UDP requests"** is checked in WSJT-X.
- Check Windows Firewall is not blocking UDP on the configured port. Add an exception for SDRLogger+ if needed.
- Verify SDRLogger+ is running (check system tray) before starting WSJT-X.

### Firewall blocking UDP
- Open Windows Defender Firewall → **Allow an app through firewall**.
- Add SDRLogger+ (or `python.exe` if running from source) to the allowed list for private networks.
- Alternatively, add a specific inbound rule for your UDP port.

### Wrong port
- Double-check both apps show the same port number. A single digit typo is the most common cause.

### Duplicate QSOs
- If you're logging manually in SDRLogger+ AND your digital app is also pushing QSOs, you'll get duplicates.
- Best practice: let the digital app handle logging automatically and don't manually save the same QSO.
- SDRLogger+ does not currently auto-deduplicate incoming digital QSOs.

### App not sending QSOs
- Some apps only send QSOs when you click the **Log QSO** button in the app — automatic sending is not always the default. Check your app's logging preferences.
