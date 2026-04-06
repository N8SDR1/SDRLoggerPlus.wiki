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