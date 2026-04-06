# POTA Activation Mode

SDRLogger+ includes a dedicated POTA (Parks on the Air) mode with a completely separate log database, purpose-built ADIF export, and a streamlined interface for activations.

---

## What is POTA?

**Parks on the Air (POTA)** is a worldwide amateur radio activity program where operators ("activators") set up and operate from designated parks, forests, wildlife refuges, and other protected outdoor areas. Hunters contact activators to collect park references, and activators earn awards for completing a minimum number of QSOs at each park.

A successful activation requires **at least 10 QSOs** from the park. QSOs are uploaded to the [POTA website (pota.app)](https://pota.app) via ADIF file.

For more info: [https://parksontheair.com](https://parksontheair.com)

---

## Enabling POTA Mode

1. Look for the **POTA** toggle or button in the SDRLogger+ navigation or logging panel.
2. Click to switch into POTA Activation mode.
3. The interface will indicate that POTA mode is active (the logging panel changes to reflect activation context).

> **Important:** POTA mode uses a **completely separate database** from your general logging. QSOs logged during a POTA activation are stored independently and will never appear in or mix with your regular log. This keeps your general log clean and your activation records organized.

---

## Setting Your Park Reference Number

Before logging your first QSO in an activation, enter your park reference number:

1. In the POTA logging panel, find the **Park Reference** field.
2. Enter your park reference in the standard format: `K-1234` (US parks) or `VE-0123` (Canadian parks), etc.
3. This reference is embedded in every QSO as `MY_SIG_INFO` in the exported ADIF.

> **Tip:** Double-check your park reference number against the POTA database at [pota.app](https://pota.app) before your activation. An incorrect reference means your QSOs won't count toward the park.

---

## Logging QSOs During an Activation

POTA logging works just like regular logging in SDRLogger+:

1. Enter the **callsign** of the station you worked.
2. SDRLogger+ auto-fills frequency and mode from your radio (via TCI or HamLib).
3. Callsign lookup fetches name and location from QRZ or HamQTH.
4. Adjust RST sent/received if needed.
5. Click **Save QSO**.

The QSO is saved to the POTA-specific database with your park reference attached.

> **Tip:** Log as you go — don't try to enter a pile of QSOs from memory at the end of the activation. Logging in real time is faster, more accurate, and means you won't lose contacts if your battery dies.

---

## Exporting the POTA ADIF File

When your activation is complete (or at any point during):

1. Click the **Export ADIF** button in the POTA section.
2. Choose a save location (your configured Backup Path is the default).
3. SDRLogger+ generates an ADIF file containing all QSOs from the current activation.

### POTA-Specific ADIF Fields

The exported ADIF includes the required POTA fields:

| ADIF Field | Value | Description |
|------------|-------|-------------|
| `MY_SIG` | `POTA` | Identifies this as a POTA activation |
| `MY_SIG_INFO` | e.g. `K-1234` | Your park reference number |
| `BAND` | e.g. `20m` | Band derived from logged frequency |
| `MODE` | e.g. `SSB` | Mode from radio |

The POTA upload system requires these fields to properly credit your activation.

---

## Uploading to POTA

1. Go to [https://pota.app](https://pota.app) and log into your account.
2. Navigate to **Upload Log** or **My Logs**.
3. Upload the ADIF file exported from SDRLogger+.
4. POTA will process the file and credit QSOs to the appropriate park reference.

> **Note:** POTA log processing can take a few minutes to a few hours depending on server load. You'll receive confirmation once your QSOs are processed.

---

## Switching Back to General Logging

When your activation is done:

1. Click the **POTA** toggle or button again to exit POTA mode.
2. SDRLogger+ returns to your regular general log.
3. Your POTA QSOs remain in the POTA database — they will not appear in your general log.

Your activation history is always accessible by switching back into POTA mode.

---

## Tips for POTA Activations

- **Charge everything the night before** — Laptop, tablet, power banks, radio battery.
- **Test TCI/HamLib connection before leaving home** — Nothing worse than arriving at the park and discovering a config issue.
- **Log as you go** — SDRLogger+ is fast. Log each QSO immediately after it's complete.
- **Check the park reference number** — Mismatched references don't count. Verify at [pota.app](https://pota.app).
- **Export at the end** — Once you've reached 10+ QSOs and you're done, export the ADIF and upload it as soon as you're back in cell range.
- **Use FT8 if conditions are rough** — Digital modes via WSJT-X integrate directly with SDRLogger+ POTA mode.
- **Add a POTA spot** — Let hunters find you by self-spotting on [pota.app/spot](https://pota.app) or via the POTA spotter.
