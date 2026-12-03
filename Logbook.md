# Logbook

Day-to-day logging: **Log History**, the **History** switch, the **QRZ Profile**
callsign box, **Edit QSO** confirmations, and the **Club Log** token.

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

## Push to QRZ

**Push to QRZ** in Log History sends contacts SDRLogger+ hasn't uploaded to your QRZ
logbook yet, plus ones edited since they were uploaded. When more than 50 are waiting,
it says how many and asks first.

**Imported logs** (*v2.15.12*): an ADIF import keeps each contact's QRZ upload status from
the file. Most loggers write it as `QRZCOM_QSO_UPLOAD_STATUS`, and QRZ's own export carries
its log ID. Contacts the file marks as uploaded aren't sent again. Contacts whose file
doesn't say count as not uploaded. If they're already on QRZ, either tick **These QSOs are
already in QRZ** when importing, or use **Settings → Web Logbooks → QRZ.com → Mark all as
already synced to QRZ** afterwards. ADIF export writes the same fields back.

---

## Club Log

**Settings → Web Logbooks → Club Log** uploads each new QSO as you log it.
As of v2.15.11 Club Log connects with a personal **token** instead of your email and
password.

**Setting it up**

1. Sign in at [clublog.org](https://clublog.org/) and open **Settings → API**.
2. Give the token a label such as SDRLogger+, leave **Test mode** unticked, and click
   **Create token**.
3. Club Log shows the token **once**. Copy it, paste it into the **Token** box, and
   press **Save**. Treat it like a password: don't post it or screenshot it. If it is
   lost or exposed, revoke it on the same page and create another.
4. Leave **Callsign** empty to use your station callsign. It must be a callsign on
   that Club Log account.

**Test Connection** checks the token and the callsign in the form (you can test before
you Save) without uploading anything, and shows Club Log's own reply:

- *HTTP 401*: Club Log didn't accept the token. Copy it again exactly, or create a new one.
- *HTTP 403*: the token works, but the callsign isn't on that Club Log account.

If Club Log refuses the token or the callsign during an upload, uploads **pause**,
because Club Log blocks addresses that keep sending refused requests. Saving a new token
or callsign, or a passing test, resumes them. A contact Club Log refuses shows the reason
on its **C** badge in Log History. Club Log's **Settings → API** page lists the recent
requests it received from your token, which helps if something goes wrong.

**Older contacts and Mark all as already on Club Log**

SDRLogger+ uploads a contact when you log it, and only knows about uploads it made
itself. Contacts logged earlier, or while Club Log wasn't set up, show a dash in the Sync
column. To get them onto Club Log:

1. Export your log to ADIF.
2. Upload that file on clublog.org. Club Log adds only the contacts it doesn't already
   have. If it offers to clear your existing Club Log log first, leave that unticked.
3. In **Settings → Web Logbooks → Club Log**, press **Mark all as already on Club Log**
   (as of v2.15.13). It shows how many contacts it will mark and asks first. The Sync
   column then shows **C** as sent for them.

Marking uploads nothing. It only marks your own contacts, not ones logged under a club or
contest call, and it leaves QRZ upload status alone.

---

## See also

- [Digital Modes](Digital-Modes) — CQ modifiers on Digital Decodes, and how a DX Call
  fills Log Entry
- [Feature Status](Feature-Status) · [Quick Start](Quick-Start) · [Troubleshooting](Troubleshooting)
- In-app: **About → Help → Logging QSOs** and **Callbook, Uploads & Import**
