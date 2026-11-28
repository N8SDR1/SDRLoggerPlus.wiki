# Logbook

Day-to-day logging: **Log History**, the **History** switch, the **QRZ Profile**
callsign box, **Edit QSO** confirmations, and **Club Log** credential tests.

The full manual is also in the app under **About → Help**.

---

## Log History

**Log History** is the whole log: search, sort, and filter every QSO. Columns include
date, time, call, band, mode, RST, grid, name, and country. Drag a column header to
reorder it; the layout is remembered.

The **Freq** button next to the Filter button shows an optional **frequency** column
in MHz, after Band. It's off by default and is remembered with your layout. In the
column's filter, **Blank** lists contacts saved without a frequency. To fill those in,
use **Settings → Logbook Health → Find missing frequencies**.

The summary line across the top counts:

| Count | What it is |
|---|---|
| **QSOs** | Contacts in the log. A number in parentheses is how many match the current filters. |
| **LoTW** | Individual QSOs with **LoTW received** (`LOTW_QSL_RCVD = Y`). |
| **Countries** | DXCC entities in the log. |
| **Grids** | Maidenhead grids in the log. |
| **Today** | QSOs logged today (UTC). |

The **LoTW** figure is a **contact count**, not a DXCC or state total. A paper card,
an eQSL, a QRZ confirmation, or a LoTW upload that is not confirmed yet does not add
to it. Hover the number for the same note. *(Asked for by K3UK.)*

The **QSL** column shows a badge per channel already confirmed: **L** LoTW, **E** eQSL,
**Q** QRZ Logbook, **C** card. The **Confirmations** button downloads or imports a
report and merges it into those flags.

---

## History On/Off

As you type a call in **Log Entry**, Log History filters to that station so you can
see whether you have worked them. The same filter follows:

- a **WSJT-X / JTDX / MSHV DX Call** (the station your decoder is working), and
- a click on a **DX cluster** spot.

**History Off**, the switch next to the Log Entry callsign, turns that auto-filter
off for all three. It is remembered. Log Entry still fills, and the callbook lookup
plus name/grid prefill still run. Turn it back **On** and the filter follows the
call again.

---

## QRZ Profile

The **QRZ Profile** panel shows the station you are working: photo, name, country,
grid, bearing, and the QSL badges (whether they accept LoTW, eQSL, and paper QSL).

It has its own **callsign box**.

- Type a call of at least three characters. SDRLoggerPlus looks it up and puts the
  **same call in Log Entry** (and, when History is On, filters Log History to it).
- Type a call in Log Entry, or click a spot, and the profile fills with that station.

Either box fills the other. Clearing the profile box clears the focused call.

Callbook credentials live under **Settings → Web Logbooks → QRZ** (HamQTH is the
fallback). Use **Test Credentials** there if a lookup comes back empty.

---

## Edit QSO

Open a row in Log History to edit it. Under **Confirmations** you can set the flags
the log already stores:

| Checkbox | Meaning |
|---|---|
| **LoTW received** | LoTW has confirmed this contact. Counts for awards and for the LoTW total on the summary line. |
| **eQSL received** | eQSL has confirmed this contact. |
| **QRZ received** | QRZ Logbook has confirmed this contact. |
| **Card received** | A paper card was received. |
| **Card sent** | A paper card was mailed. This is **not** a confirmation received. |

Upload and queued state stay on the **Sync** column. These checkboxes do not upload
the QSO; they record what you already know about the confirmation.

---

## Club Log

**Settings → Web Logbooks → Club Log** uploads each new QSO as you log it.

**Test Credentials** sends the email, password, callsign, and application key
**currently in the form** — you can test a change before you Save. A successful test
also re-enables uploads after an authentication failure (uploads stop on their own
after an HTTP 403 so Club Log's IP firewall is not tripped).

When the login is refused, the message is the reason Club Log sent (password and
key redacted). If the body is only a stock 403 page, the message instead tells you
to check three things:

1. An **application password** from Club Log → Settings → App Passwords — not the
   website sign-in password.
2. A **callsign on that account** (leave the callsign box empty to use your station
   callsign).
3. The **application key** issued for this program.

---

## See also

- [Digital Modes](Digital-Modes) — CQ modifiers on Digital Decodes, and how a DX Call
  fills Log Entry
- [Feature Status](Feature-Status) · [Quick Start](Quick-Start) · [Troubleshooting](Troubleshooting)
- In-app: **About → Help → Logging QSOs** and **Callbook, Uploads & Import**
