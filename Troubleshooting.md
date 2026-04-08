# Troubleshooting

This page covers the most common issues operators encounter with SDRLogger+ and how to fix them. If you don't find your answer here, join the community on [Discord](https://fluxer.gg/7UNSp5nW) for help.

---

## Browser / UI

### Browser doesn't open on launch

SDRLogger+ starts a local web server and normally opens your default browser automatically. If it doesn't:

1. Wait 10–15 seconds for the server to fully start.
2. Manually navigate to `http://127.0.0.1:5000` in your browser.
3. Confirm the SDRLogger+ icon is visible in the Windows system tray (bottom-right). If it is, the server is running.
4. If the tray icon is not present, the app may have failed to start — check the next section.

---

### Page looks wrong after an update

After updating SDRLogger+, your browser may be serving a cached version of old CSS or JavaScript.

**Fix:** Press **Ctrl + Shift + R** (hard refresh / cache bypass) on the SDRLogger+ tab. This forces the browser to reload all assets fresh.

If the problem persists, try clearing your browser cache entirely: **Settings → Privacy → Clear browsing data → Cached images and files**.

---

### Can't access SDRLogger+ from another device on the network

By default, SDRLogger+ only listens on `127.0.0.1` (local machine only).

**Fix:**
1. Open **Settings** → **Web Server**.
2. Change **Host** from `127.0.0.1` to `0.0.0.0`.
3. Click **Save Settings** and **restart SDRLogger+**.
4. On the remote device, navigate to `http://<your-PC-IP>:5000`.
5. If still blocked, check **Windows Defender Firewall** — add an inbound rule allowing TCP on port 5000 for private networks.

> **Security note:** Setting the host to `0.0.0.0` makes SDRLogger+ accessible to all devices on your local network. Only do this on a trusted home network.

---

## TCI / Radio

### TCI LIVE badge stays red

The red TCI LIVE badge means SDRLogger+ cannot connect to Thetis via TCI.

**Checklist:**
- [ ] Is Thetis running?
- [ ] Is TCI enabled in Thetis? Check **Setup → General → TCI** and ensure it is enabled.
- [ ] Is the TCI port in Thetis set to `50001` (or whatever port you configured in SDRLogger+ Settings)?
- [ ] Is the Host in SDRLogger+ Settings set to `127.0.0.1` if Thetis runs on the same machine?
- [ ] Click **Save Settings** in SDRLogger+ — this forces a reconnect attempt without requiring a restart.

---

### Frequency not updating in the logging form

TCI may have silently disconnected (this can happen if Thetis is restarted while SDRLogger+ is open).

**Fix:** Click **Save Settings** in SDRLogger+ Settings. This triggers a fresh TCI reconnect. If the TCI LIVE badge turns green, the frequency should resume updating immediately.

---

### HamLib not connecting

**Checklist:**
- [ ] Is `rigctld` running? Check Task Manager or run `tasklist | find "rigctld"` in a command prompt.
- [ ] Is the port in SDRLogger+ Settings set to `4532` (or whatever port you started rigctld with)?
- [ ] Is the rig model number correct in your rigctld command?
- [ ] Is the serial port accessible? Another application (like Thetis) might already have the COM port locked.

---

## WinKeyer

### WinKeyer not found in COM port dropdown

The COM port dropdown is populated by scanning available serial ports at the time the Settings page is opened.

**Fix:**
1. Ensure the WinKeyer is plugged in and powered before opening SDRLogger+ Settings.
2. Check **Device Manager** — the keyer should appear under "Ports (COM & LPT)". Note the COM number.
3. If no COM port appears, the driver may not be installed. Download the CP210x or FTDI driver appropriate for your WinKeyer model from the K1EL website.
4. Close and reopen Settings in SDRLogger+ to re-scan COM ports.

---

### WinKeyer Test button shows no response

The Test button opens the COM port and queries the WinKeyer firmware version. If it fails or shows no response:

**Checklist:**
- [ ] Is the correct COM port selected in Settings?
- [ ] Is another application (another logger, a terminal program, or a previous SDRLogger+ instance) holding the COM port open? Only one application can use a COM port at a time.
- [ ] Try a different USB cable — some USB cables are charge-only and lack data lines.
- [ ] Try a different USB port on your PC.
- [ ] Check that the WinKeyer power LED is lit.
- [ ] If using a WKmini via USB, confirm the correct baud rate. WinKeyer devices typically enumerate at a fixed baud rate — SDRLogger+ uses the standard K1EL protocol rate automatically, but a driver issue can cause mismatches.

---

### WinKeyer connects but CW is not being sent

If the Test button succeeds but no CW is heard from the radio:

**Checklist:**
- [ ] Is the WinKeyer key output connected to your radio's KEY jack (not the PTT or MIC jack)?
- [ ] Is the radio in CW mode? In SSB mode, the keyer input is typically inactive.
- [ ] Check the SDRLogger+ CW page — is **Enable WinKeyer** checked in Settings?
- [ ] Verify the keying priority: if TCI is connected and enabled, TCI will be used instead of WinKeyer. Disable TCI in Settings to force WinKeyer, or disconnect Thetis.

---

## flrig

### flrig CW "unknown method" error

If you attempt to send CW via the CW page and see an error about an unknown method or "no CW support":

**This is expected behavior.** flrig does not implement the `send_morse` XML-RPC method. CW keying via flrig is not possible. The error message in SDRLogger+ v0.44 and later clearly states this.

**Solution:** Use one of the supported CW keying methods:
- **TCI** — requires Thetis to be running and TCI connected
- **WinKeyer** — K1EL hardware keyer connected to a COM port (see WinKeyer section above)
- **HamLib** — `rigctld` running with a rig that supports `\send_morse`

---

### FT8 / FT4 spots not switching radio to digital mode

When you click an FT8 or FT4 DX cluster spot and the radio tunes to the correct frequency but stays in USB rather than switching to USB-D (or DATA-U):

**Fix:** Set the **Digital Mode Name** field in **Settings → flrig**.

- For Icom radios (IC-9100, IC-7300, IC-7610, etc.): enter `USB-D`
- For Kenwood or Yaesu radios: enter `DATA-U`

After saving, clicking a digital mode spot will send both the frequency and the correct mode name to the radio via flrig.

> **Note:** Leave the field blank only if your radio does not have a separate digital/data mode position. In that case, SDRLogger+ will not attempt to switch modes when tuning digital spots.

---

### RTTY spots switching radio to digital mode instead of RTTY

If RTTY cluster spots are incorrectly triggering the USB-D / DATA-U override instead of selecting native RTTY mode:

This was a bug fixed in **v0.44**. Update to v0.44 or later. In v0.44 and newer, the Digital Mode Name override applies **only** to audio-passthrough digital modes (FT8, FT4, JS8, WSPR, PSK31). RTTY spots always use the RTTY Mode Name field and are never overridden by the Digital Mode Name setting.

If you need RTTY via software AFSK (fldigi), set the **RTTY Mode Name** field in **Settings → flrig** to your radio's data mode name (e.g., `USB-D`). Leave it blank for native hardware FSK RTTY.

---

## Band / Frequency

### Band not auto-selecting for 17m or 30m

If the band dropdown does not auto-populate when operating on 17m (18 MHz) or 30m (10 MHz):

This was a bug fixed in **v0.44**. The IC-9100 and some other radios park the VFO at positions outside the standard ITU band edges (e.g., 10.0 MHz for 30m, 18.0676 MHz for 17m). In v0.44 the detection window for WARC bands was widened to cover these parking positions.

**Fix:** Update to SDRLogger+ v0.44 or later. No configuration change is needed.

---

### Out-of-band VFO warning toast appearing unexpectedly

SDRLogger+ displays a brief toast notification when the VFO moves outside the ITU amateur allocation for your configured region. If you are seeing this notification unexpectedly:

**Checklist:**
- [ ] Is your **ITU Region** set correctly in **Settings → My Station**? Region 2 (Americas) is the default. European operators should select Region 1.
- [ ] Are you operating on a WARC band (60m, 30m, 17m, 12m)? These bands have different allocations per region and per country. The warning uses the ITU-wide allocation, which may differ slightly from national allocations.
- [ ] The warning is informational only — logging and operation continue normally.

---

## QSO Uploads

### QRZ upload fails

**Checklist:**
- [ ] Is the **Logbook API Key** correct? Find it in your QRZ account under *Logbook → Settings → API Key*. This is **not** your QRZ password.
- [ ] Do you have an active **QRZ XML Data subscription**? A free account won't work.
- [ ] Is your QRZ **username and password** correct in Settings?
- [ ] Check the SDRLogger+ console or log output for specific error messages from QRZ.

---

### LoTW upload hangs or fails

**Checklist:**
- [ ] Is the **TQSL path** in Settings pointing to the correct `tqsl.exe`? Common path: `C:\Program Files (x86)\TQSL\tqsl.exe`
- [ ] Is your TQSL version **2.5 or newer**? The `-x` (no GUI) flag required by SDRLogger+ was added in TQSL 2.5.
- [ ] Does the **Station Location name** in SDRLogger+ Settings match **exactly** what's in your TQSL station locations? This match is case-sensitive and must include any spaces or punctuation exactly as entered in TQSL.
- [ ] Try manually running TQSL to verify it works independently. If TQSL prompts for a certificate password, SDRLogger+ may hang waiting for it — set TQSL to not require a password on upload if possible.

---

### Club Log 403 error

A `403 Forbidden` from Club Log means your credentials (API key, email, password, or callsign) are incorrect or don't match your Club Log account.

**Fix:**
1. Log into Club Log manually at [clublog.org](https://clublog.org) to verify your credentials.
2. Update the credentials in SDRLogger+ Settings.
3. Click **Save Settings**.

> **Warning:** Club Log tracks failed upload attempts by IP address. If you receive many 403 errors without fixing the credentials, your IP may be temporarily blocked by Club Log's firewall. Fix credentials promptly and wait for the block to lift (usually hours to a day).

---

### Club Log IP blocked

If Club Log has blocked your IP due to repeated credential errors:

1. Correct your credentials in SDRLogger+ Settings immediately.
2. Wait for Club Log's IP block to expire (can range from a few hours to 24 hours).
3. Do not attempt further uploads while blocked — each attempt may extend the block.
4. If the block persists, contact Club Log support.

---

## Digital Modes

### QSOs not appearing from WSJT-X

**Checklist:**
- [ ] Does the UDP port in WSJT-X (**File → Settings → Reporting → UDP Server port**) match the **UDP Port** in SDRLogger+ Settings?
- [ ] Is **"Accept UDP requests"** checked in WSJT-X Reporting settings?
- [ ] Is SDRLogger+ running and the Digital UDP listener enabled in Settings?
- [ ] Is Windows Firewall blocking the UDP port? Add an exception if needed.
- [ ] Try restarting both WSJT-X and SDRLogger+ after confirming settings match.

---

### Duplicate QSOs appearing

If both your digital app AND you are manually logging the same QSO:

- Pick one method: either let the digital app auto-log to SDRLogger+ via UDP, **or** log manually — not both.
- Delete the duplicate from the SDRLogger+ log via the log management tools.

---

## CW

### No audio in the CW decoder

**Checklist:**
- [ ] Is an **audio source** selected on the CW page? The dropdown must have TCI Audio or a microphone selected.
- [ ] If using TCI Audio, is the **TCI LIVE badge green**? No TCI connection = no TCI audio.
- [ ] If using microphone, has your browser been granted microphone permission? Check the browser's site permissions for `127.0.0.1`.
- [ ] Is the audio level coming from Thetis reasonable? Check Thetis audio output levels.

---

### Decoder not triggering / poor decode quality

- Lower the **squelch** threshold — it may be set too high for the signal strength.
- Verify the **Tone Hz** setting is close to the signal's audio frequency. Look at the waterfall for the bright line.
- Enable **AFC** to let the decoder track the signal automatically.
- Use a **narrow CW filter** in Thetis (250–500 Hz) to reject adjacent interference.

---

### Waterfall is blank

**Checklist:**
- [ ] Is an audio source selected on the CW page?
- [ ] For TCI Audio: is TCI connected and is Thetis streaming audio (i.e., is the radio receiving)?
- [ ] For microphone: has browser mic permission been granted?
- [ ] Try switching audio sources and switching back.

---

## Rotator

### WinError 10054 in the console / log

If you see `WinError 10054` or "connection was forcibly closed by remote host" messages related to the rotator poller, this is a harmless Windows behavior that occurs when PstRotator is not running.

When PstRotator is not running, Windows returns an ICMP "port unreachable" response to the UDP query. Python translates this into a `WinError 10054` exception.

**As of v0.44, this error is silently ignored** — it will no longer appear in the console or spam the diagnostic log. If you are on an earlier version, the messages are harmless and logging is unaffected; update to v0.44 to suppress them.

---

## General

### App won't start / port already in use

If SDRLogger+ fails to start because port 5000 is already in use:

```cmd
netstat -an | find "5000"
```

This will show what's using port 5000. If something else has claimed it:

1. Open `%APPDATA%\SDRLoggerPlus\config.json` in Notepad.
2. Change the `"port"` value to an unused port (e.g., `5001`).
3. Save the file and restart SDRLogger+.
4. Navigate to `http://127.0.0.1:5001`.

---

### Settings not saving

Settings are written to `%APPDATA%\SDRLoggerPlus\config.json`.

**Checklist:**
- [ ] Verify the folder exists: open `%APPDATA%\SDRLoggerPlus\` in File Explorer.
- [ ] Check that `config.json` is not marked as **Read-Only** (right-click → Properties).
- [ ] If running from source, verify the Python process has write permission to `%APPDATA%`.

---

### Database not found or empty log

SDRLogger+ creates `hamlog.db` automatically in `%APPDATA%\SDRLoggerPlus\` on first run. If the log appears empty:

- Check the folder exists: `%APPDATA%\SDRLoggerPlus\hamlog.db`
- If the file is missing, SDRLogger+ will create it on next launch.
- If the file exists but appears empty, it may be a fresh database (expected on first run) or the UI may need a hard refresh (**Ctrl + Shift + R**).

> **Note:** Your POTA activation log is stored in a **separate database file** from your general log. Make sure you're in the correct logging mode.

---

### Collecting a debug report for a bug report

If you are reporting a bug and need to capture diagnostic information:

1. Reproduce the issue (or note the approximate time it occurred).
2. Go to **Settings → Debug & Diagnostics**.
3. Click **Download Debug Report**.
4. Attach the downloaded `.txt` file to your GitHub issue or Discord message.

The report includes rig status, sanitized settings (passwords redacted), and the last 200 entries from the internal diagnostic log. Download it **before restarting** SDRLogger+ — the log is in-memory only and is cleared on restart.