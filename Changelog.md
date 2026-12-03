# Changelog

All notable changes to SDRLoggerPlus v2 are recorded here.
This file is bundled with the app and shown in About → Changelog.

## 2026-12-03 — v2.15.13 "Deneb"

**Contacts from STD and other digital programs are no longer logged twice, and contacts you already put on Club Log can be marked as sent.**

### Fixed — the same contact from two inputs is logged once
A program such as STD can report each contact over the **Decoder Link** (UDP) and also write it to its log file, which the **ADIF Monitor** watches. Both copies went into the log:
- The ADIF import compared the start time as text, so "2330" from the Decoder Link and "233000" from the log file looked like two different contacts.
- The Decoder Link never checked the saved log. It only remembered the last few minutes, so a contact the ADIF Monitor had already added, or one from before a restart, was logged again.

Every input now checks your log first: the Decoder Link, the ADIF Monitor, ADIF over UDP and ADIF file import. A contact with the same callsign, band and UTC minute that's already there isn't added again, whichever input reports it first. Mode isn't compared, because programs spell it differently (FT8, MFSK, DATA). The same station on another band, or in a later minute, is still a new contact. **Logbook Health → Find duplicates** uses the same rule, and removes doubles logged before this release.

### Added — Mark all as already on Club Log
SDRLogger+ only records Club Log uploads it made itself, so contacts put on Club Log another way showed as not sent. If you uploaded your log on clublog.org, use **Settings → Web Logbooks → Club Log → Mark all as already on Club Log**. It shows how many contacts it will mark and asks before marking. Afterwards the Sync column shows them as sent. It uploads nothing, it only marks your own contacts (not ones logged under a club or contest call), and it leaves QRZ upload status alone.

## 2026-12-03 — v2.15.12 "Deneb"

**Importing a log that's already on QRZ no longer makes Push to QRZ send all of it.**

### Fixed — imported contacts keep their QRZ upload status (#78)
An ADIF import marked every contact as not yet uploaded to QRZ, unless **These QSOs are already in QRZ** was ticked. Importing a log that was already on QRZ and pressing **Push to QRZ** then sent the whole log. QRZ refused the copies as duplicates, so nothing on QRZ changed, but it took a long time.

Most loggers record in the ADIF file whether each contact was uploaded to QRZ, and SDRLogger+ now reads it:
- **Uploaded**, or a QRZ log ID from QRZ's own export: marked as already on QRZ, so Push to QRZ skips it.
- **Edited since upload**: Push to QRZ sends it again.
- **Not uploaded**, or the file doesn't say: Push to QRZ sends it. Nothing is guessed.

Ticking **These QSOs are already in QRZ** still marks the whole file as uploaded. **Settings → Web Logbooks → QRZ.com → Mark all as already synced to QRZ** does the same for contacts already in your log.

### Changed — ADIF export includes the QRZ upload status
Exported ADIF now records each contact's QRZ upload status, upload date and QRZ log ID, so another logger, or a later import here, knows which contacts are already on QRZ.

### Changed — Push to QRZ asks before a big upload
When more than 50 contacts are waiting, **Push to QRZ** says how many and asks before sending. If they're already in your QRZ logbook, press Cancel and use **Mark all as already synced to QRZ** instead.

## 2026-11-30 — v2.15.11 "Deneb"

**Club Log works again, now with a Club Log token. SSB spots set the right sideband.**

### Changed — Club Log connects with a token (action needed)
Club Log now connects logging programs with a personal **token** instead of your email and password. The old connection's **Test Credentials** answered "HTTP 403" even when everything was entered correctly (#64). Uploads now go through Club Log's current API.

To set it up once:
1. Sign in at clublog.org and open **Settings → API**.
2. Give the token a label such as SDRLogger+, leave **Test mode** unticked, and click **Create token**.
3. Club Log shows the token **once**. Copy it, paste it into **Settings → Web Logbooks → Club Log → Token**, and press **Save**.

**Test Connection** checks the token and that your callsign is on that Club Log account, without uploading anything, and shows Club Log's own reply. The email, application password and application key boxes are gone; the old values are removed the next time you save settings. If Club Log upload was on, the Club Log tab shows a notice until a token is entered, and nothing is sent until then.

If Club Log refuses the token or the callsign, uploads **pause**, because Club Log blocks addresses that keep sending refused requests. Saving a new token or callsign, or a passing test, resumes them. A contact Club Log refuses shows Club Log's reason on its **C** badge in Log History. If your account reaches Club Log's request limit, sending waits for the time Club Log gives.

### Fixed — SSB spots on 40m and below set LSB in Log Entry
Clicking an SSB spot below 10 MHz tuned the radio to LSB, but Log Entry's **Mode** box could still show USB, so the contact was logged as USB (#77). The Mode box now uses the same rule as the radio: LSB below 10 MHz, USB from 10 MHz up.

### Fixed — 60m SSB is USB
60m phone is USB (required in the US, standard practice elsewhere), but an SSB spot or a blank mode on 60m set LSB. The radio and Log Entry now both use USB on 60m. flrig and FlexRadio rigs now also receive USB or LSB from an SSB spot instead of the bare "SSB" they can't use.

## 2026-11-28 — v2.15.10 "Deneb"

**See each contact's frequency in Log History, and fill in contacts saved without one.**

### Added — Freq column in Log History
A new **Freq** button next to the Filter button shows a frequency column in MHz, right after Band. It's off by default, and once turned on it stays on with the rest of your column layout. The column's filter takes MHz; choose **Blank** to list contacts with no frequency.

### Added — Logbook Health: Missing frequencies
**Settings → Logbook Health → Find missing frequencies** lists every contact saved with no frequency, newest first. Type the frequency in MHz and press **Save** (or Enter). It's checked against the band the contact was logged on, so a typo like 7.074 on a 20m contact is refused. Nothing is filled in automatically: the band alone doesn't say where in the band you were. Saving works like an edit in Log History, so the corrected contact is sent to QRZ again (its copy had no frequency either). LoTW and eQSL aren't changed.

Most blank frequencies come from contacts logged with Following on before v2.15.8, or from older imports that had none.

### Fixed — DX Cluster spotter country
The DX Cluster's **Spotter country** setting came back as nothing at all instead of empty after a restart, because the database stores empty text that way. Spots were unaffected (both meant worldwide), but the settings box received an invalid value. It now always reads back as empty.

## 2026-11-27 — v2.15.9 "Deneb"

**Solar flux and sunspot number now show today's values.**

### Fixed — SFI and SSN were last month's averages
The solar flux (SFI) and sunspot number in the header and the Solar panel came from a NOAA report of **monthly averages**, so they showed last month's figures. On Nov 27 SDRLogger+ showed SFI 108 and SSN 46 (October's averages) while the day's values were 91 and 30. The DX Coach and the propagation forecast use the same numbers, so they assumed a stronger sun than there was.

SFI and SSN now come from NOAA's **daily** reports. The flux updates three times a day, and the panel's "Updated" time shows when. If NOAA is unreachable or more than three days behind, the numbers come from HamQSL (N0NBH), which is also daily. The K-index was already live and is unchanged.

## 2026-11-26 — v2.15.8 "Deneb"

**Log Entry logs your rig's real frequency on every contact.**

### Fixed — a contact could be logged with no frequency
With **Following** on, logging a contact emptied the frequency box. The box then showed a grey **14.250**, which was only the box's hint text and looked like a real frequency. The box refilled only when the rig next reported a new frequency. If you stayed on frequency and logged the next station, that contact was saved with **no frequency** and had to be corrected by hand.

While Log Entry follows a rig, the frequency now comes straight from the rig every time it is shown or logged, so it can't be emptied or left behind. Clearing the form after a contact keeps the frequency, and band and mode no longer jump back to old values. SAT mode still logs the satellite uplink, and without a rig the frequency you type is used.

The empty-box hint now reads **not set**, so it can't be mistaken for a frequency.

If earlier contacts have a blank frequency, you can fill it in with **Edit QSO** in Log History.

## 2026-11-18 — v2.15.7 "Deneb"

**Fixes a memory leak that let SDRLogger+ grow to several gigabytes with lightning on the globe.**

### Fixed — memory kept growing while lightning showed on a globe
With **Lightning** turned on, the 3D Globe and the globe view on the 2D Map draw a ripple around every recent strike. Each ripple stayed in memory after it faded, so during storms the app could grow by 100 MB or more a minute and reach several gigabytes over a session.

The cause was in the globe library. Its rings layer creates a new circle for every ripple and expects finished animations to be cleaned up, but the version of the animation library it now installs with keeps them. SDRLogger+ now draws the lightning ripples itself: one circle per strike, reused for every ripple and removed when the strike ages out. The ripples look and time the same as before.

If your copy has grown large, restarting SDRLogger+ frees the memory. After updating, it stays flat.

## 2026-11-18 — v2.15.6 "Deneb"

**Log Entry shows which bands and modes you still need for that country.**

### New — DXCC entity glance
While a call is in Log Entry, a grid for that DXCC entity sits under the lookup card. The columns are the bands already in the log. The rows are Phone, CW, and Digital. Green is confirmed, amber is worked, and an empty cell is still needed. A country never worked still shows the grid, with every cell empty. If the prefix could still be more than one country, the grid stays hidden.

A blue corner on a cell means this callsign, not only the country, has been worked on that band and mode group.

Confirmed is LoTW, a paper card, eQSL, or QRZ, the same rule Statistics already uses. A contact just logged keeps its country, so the next look includes it. Cluster colors, decode colors, and DX Coach are unchanged.

## 2026-11-17 — v2.15.5 "Deneb"

**Share QSO totals now includes the newest counted contact’s call.**

### New — Last worked
Share QSO totals now includes the newest counted contact’s call for the UTC week, month, and year. The board shows that as Last worked.

One call per period. It fills from the log already there. The next counted contact replaces it.

Contest contacts stay out and cannot become that call. Turning the switch off clears it.

No new Hostinger upload.

## 2026-11-16 — v2.15.4 "Deneb"

**Every non-contest contact already in the log counts.**

### Fixed — a logged contact counts, with or without a radio stamp
v2.15.3 still skipped a contact that has no radio stamp. STD, WSJT-X, JTDX, MSHV, and VARAC do not save through Logger’s log button. They append ADIF, and Logger’s ADIF monitor (or ADIF-over-UDP) imports the new record. Those rows have no stamp, so the posted total is 0. The same hole hits a manual ADIF import.

Every non-contest contact already in the SDRLogger+ log counts for the UTC week, month, and year. The path does not matter: log entry inside SDRLogger+, the ADIF monitor (STD `std.adi`, WSJT-X, JTDX, MSHV, VARAC, or any other watched file), ADIF-over-UDP, or a manual ADIF import.

Contest contacts stay out. POTA contacts count in Voice, CW, or Digital. Lyra, STD, and Combo link are not required. The roster is not used to guess a source.

Week is the ISO week (Monday 00:00 UTC). Month and year are the calendar periods in UTC. A log that already has contacts in 2026 will show those on Monthly and Yearly. This week’s board is only contacts dated since Monday 00:00 UTC.

The ADIF monitor and UDP listener also stamp new imports Logger. The count does not depend on that stamp.

Leave **Share QSO totals** on. Do not log another contact to test it. Within about a minute the existing log is recounted and posted. Today’s FT8 contacts should show under Digital on qrvsdr.cc Weekly and in Discord `#qsos`.

## 2026-11-16 — v2.15.3 "Deneb"

**QSO totals count a contact logged in SDRLogger+, on any radio.**

### Fixed — QSO totals count any radio
A contact logged in SDRLogger+ counts, on any radio. Combo link is not required.
Lyra and STD are not required. Mac and Linux count the same as Windows.

When the TCI session identifies itself, the saved label is still Lyra or STD.
Otherwise the label is Logger. Either label counts.

Contest contacts stay out. POTA contacts count in Voice, CW, or Digital.
Contacts already in the log stay out. An ADIF import stays out. There is no
backfill. Only a contact saved after this build gets a stamp.

The public board and `#qsos` still hide a total of 0. Presence is unchanged.
The roster does not feed the totals.

## 2026-11-16 — v2.15.2 "Deneb"

**Opt-in QSO totals for the QRV Board. Sharing stays off until you turn it on.**

### New — share QSO totals
**Settings → QRV Board → Share QSO totals** is a second switch, off by default
and separate from **Share that I am QRV**.

While it is on, Logger posts a replacement snapshot to
`https://qrvsdr.cc/v1/qso.php` with `"app": "Logger"` and the `install_key`
from a presence heartbeat. The snapshot carries week, month, and year buckets
of voice, CW, and digital. The week is the ISO week, starting Monday 00:00 UTC.

Only QSOs stamped Lyra or STD at save time count. Contest contacts are
excluded. Turning the switch off sends one snapshot of zeros.

No per-QSO or ADIF upload. Nothing new to upload to Hostinger.

## 2026-11-16 — v2.15.1 "Deneb"

**Opt-in QRV Board presence. Sharing stays off until you turn it on.**

### New — share that you are QRV
**Settings → QRV Board → Share that I am QRV** publishes the station callsign
already stored under **Settings → Station**. Heartbeats, QRT, and the roster go
to `https://qrvsdr.cc/v1/` with `"app": "Logger"`, plus band and mode. The **QRV**
panel (**Add Panel → QRV**) has the same switch and lists who is on the board.

A heartbeat is sent only while a radio is connected and the dial is on a band
the board accepts. Turning the switch off, disconnecting the radio, changing
the callsign, or quitting sends QRT.

This release sends presence only: callsign, band, and mode. Exact frequency
(Hz), TCI spots, operator notes, and QSO / ADIF upload stay on this computer.

## 2026-11-15 — v2.15.0 "Deneb"

**Chat AI works again, the DX Coach judges paths from real reception reports, and propagation uses live ionosonde data.**

### Fixed — Chat AI and talk points work again
Every AI feature had stopped working. The model names built into the app had been retired by
the providers, and some requests used a format the providers no longer accept. Now:
- **The model list loads live from your provider**, so it never goes stale. Pick a provider, add a key
  if it needs one, and choose from the models it offers today. If your saved model has been retired,
  Settings tells you.
- **Free options:** **Ollama** (runs on your PC, no key), **Google Gemini** (free key, new in this
  release), **Groq** (free key), and **OpenRouter** (its free models are marked ★). **OpenAI** and
  **Anthropic** are the paid choices, and **Custom** works with LM Studio or any other
  OpenAI-compatible endpoint.
- **Errors say what went wrong**: a bad key, an unknown model, a used-up quota, or a server that can't
  be reached.

### New — the DX Coach ranks by evidence, not a guess
The Coach used to hide spots behind a fixed propagation score that was often wrong. It now shows
every needed spot and ranks it by the strongest evidence available:
1. **Heard you** — PSK Reporter or the RBN heard *your* signal within about 1,500 km of the DX on that band.
2. **Heard near you** — a receiver within about 1,500 km of you heard the DX.
3. **Heard in your region** — a receiver on your continent heard the DX.
4. **Likely / Possible / Unlikely** — a forecast, used only when nobody near you has heard it.

Each row shows the reason. The **minimum reliability** slider is gone. If you want the long shots out of
the way, turn on **Hide unlikely paths** in **Settings → DX Coach**. It is off by default.

### Improved — propagation forecasts use live ionosonde readings
Forecasts in the Propagation panel and the DX Coach now use live **ionosonde** measurements from the
GIRO network (via prop.kc2g.com), not just a solar-flux model. When fresh readings are available, the
panel shows them as the forecast basis. Other changes:
- The maximum usable frequency (MUF) is now worked out at the points along the path where the signal
  actually reflects, as the ITU method does.
- Reliability falls off smoothly above the MUF instead of dropping off a cliff.

Checked against paths that spots proved open, the old model called 0 of 55 daytime paths workable.
The new one calls 47 of 55.

### Fixed — 160m showed closed every night
The lowest usable frequency never fell below 2 MHz at night, so top band always read 0%. It now drops
below 1.8 MHz after dark, and there is no jump at sunset or sunrise.

### Fixed — every US spot showed as "New DXCC"
Some spot feeds spell a country differently from your log, for example "United States of America"
versus "United States". Spot status now also works out the entity from the callsign, so the names
no longer have to match.

### Fixed — one bad SpotHole spot no longer drops the whole update
A spot with a missing number used to abort the entire poll. Those spots are now handled.

## 2026-10-17 — v2.14.5 "Antares"

**Bugfix — the Dark map works again (no API key needed).**

CARTO, the provider of the default **Dark** basemap, started requiring an API key for their free tile
service — so the map filled with "API KEY REQUIRED" placeholder tiles. Nothing changed in SDRLogger+;
this was a change on CARTO's end. The Dark basemap now uses a **keyless** dark map (Esri World Dark
Gray), so it loads again with nothing to configure. OpenStreetMap, Satellite and Terrain were never
affected, and there is no API key to enter anywhere.

## 2026-10-17 — v2.14.4 "Antares"

**Bugfix — marking a confirmation no longer re-sends the QSO to QRZ.**

In 2.14.3, marking a QSO as LoTW / eQSL / card confirmed from the log went through the same write path
as a data edit, which re-queued the contact for a QRZ re-upload on the next sync. QRZ de-dupes, so no
logbook was doubled — but it was needless traffic (and could hit QRZ's rate limit on a bulk confirm).
Confirmation-only edits are now saved **without** touching the upload queue; a genuine data edit (call,
grid, mode, …) still re-uploads the correction as before.

## 2026-10-17 — v2.14.3 "Antares"

**LoTW contact count, History Off for decoder and cluster clicks, Club Log test replies, CQ modifiers on decodes, and a QRZ Profile callsign box.**

### New — Log History counts individual QSOs confirmed by LoTW
The Log History summary now shows how many contacts have **LoTW received** (`LOTW_QSL_RCVD = Y`), next to the log size. The number is how many contacts LoTW has confirmed. Award screens still count DXCC entities and states on their own. A paper card, eQSL, QRZ confirmation, or a LoTW upload that is still unconfirmed stays out of this total. *(Thanks K3UK.)*

### Fixed — History Off now covers WSJT-X and cluster spots
**History Off** already stopped a typed callsign from filtering Log History. A WSJT-X / JTDX DX Call, and a click on a cluster spot, still applied that filter. The same switch now gates those too. Log Entry and the QRZ lookup still fill. (#62)

### Fixed — Club Log Test Credentials shows why it was refused
**Test Credentials** used to replace Club Log's reply with "rejected the credentials". It now shows the reason Club Log sent. When the reply is only a stock 403 page, the message says to use an **application password** (Club Log → Settings → App Passwords, not the website sign-in password), a callsign on that account, and the application key issued for this program. The test uses the values currently in the form. (#64)

### New — CQ modifiers on Digital Decodes
A CQ such as `CQ POTA W1AW` or `CQ DX` keeps the words between **CQ** and the callsign (POTA, SOTA, DX, 070, and combinations of those). Digital Decodes shows that text beside the call (`CQ POTA`, `CQ DX`, …), and the **CQ type** box filters the list by it. The same filter applies on the grid map while **Follow Digital Decodes** is on. A blank box shows every decode; typing `CQ` matches every CQ. (#61)

### New — QRZ Profile callsign box, and confirmations you can edit
The **QRZ Profile** panel has a callsign box. A call typed there is looked up and fills **Log Entry** with the same call; a call typed in Log Entry fills the profile. **Edit QSO** can mark **LoTW received**, **eQSL received**, **QRZ received**, **Card received**, and **Card sent**. Received marks are the confirmations the log already stores. Card sent records the paper card that was mailed. (#60, #48)

## 2026-08-01 — v2.14.2 "Antares"

**Three fixes from the field — LoTW CW uploads, dark-theme paging buttons, and spot modes.**

### Fixed
- **LoTW/QRZ rejected CW contacts logged as CWL/CWU.** SDRLogger+ tracks the CW sideband (CWU/CWL) for
  rig control, but LoTW/TQSL and the ADIF spec only accept plain **`CW`** — so a CWL contact failed
  upload validation ("error on line …"). Exports now emit `CW` for the whole CW family across LoTW, QRZ
  and file export. USB/LSB and other modes unchanged. *(Thanks K3UK.)*
- **Log History page buttons were invisible on dark themes.** The pager arrows and "page X of Y" text now
  follow each theme's text colour and read clearly on every dark theme. *(Thanks W1DFC.)*
- **A spot with no mode could leave the rig on the wrong mode.** Clicking a spot whose feed carries a
  blank mode now falls back to the band's phone mode (LSB below 10 MHz, USB above) instead of sending an
  empty mode command. *(Thanks Zuzudaddy.)*

## 2026-07-31 — v2.14.1 "Antares"

**Hotfix — DX cluster spots now work in comma-decimal locales.**

On systems whose regional format uses a **comma decimal separator** (e.g. Romanian, German), the spot's
frequency went out as `21074,0` instead of `21074.0`; DX cluster nodes reject the comma ("Error - Commas
not allowed"), so the spot was refused. Frequencies are now always formatted with a period regardless of
locale, and commas in the comment are stripped. _(Caught by YO8RFS thanks to v2.14.0's new cluster-reply
messages — which surfaced the exact reason.)_

## 2026-07-31 — v2.14.0 "Antares"

**Whole-log filtering & export, ARRL-rules grid counting, cluster spot diagnostics, and a country-name cleanup tool.**

### ⚠ Heads-up — grid confirmation counts now default to LoTW + card
Grid Tracker, the map overlay, and VUCC now count **award-valid confirmations (LoTW + paper card)** by
default (the ARRL rule) instead of any confirmation. If you also count **eQSL / QRZ**, flip the new
**All conf** toggle. Nothing in your log changed — only what the grid views count.

### New
- **Filter the whole log, export what you see** — Log History filters your entire log in the browser
  (call, name, band, mode, date range), and Export gives you exactly the filtered set across all pages. (#41)
- **Standardize country names** (Settings → Logbook Health) — imported logs keep the source file's country
  spelling, so one entity shows up as "USA" / "UNITED STATES OF AMERICA" / "United States". This finds
  entities logged under more than one name (grouped by DXCC number, so provably the same country) and
  unifies them. Opt-in, preview first, backup-first, **local-only — never re-uploads to QRZ / LoTW / eQSL**.
- **See what the cluster says when you spot** — SDRLogger+ reads the node's reply after a spot, so a
  silently-rejected spot tells you why. Plus a per-cluster **VE7CC extended (CC11)** toggle — turn it off
  to connect in plain mode like most loggers (no `-0` on your call), which some nodes need to accept spots.

### Improved
- **ARRL-rules confirmation counting** for grids/VUCC with the LoTW+Card / All-conf toggle. (#46)
- **Whole-log export/upload no longer truncates** — ADIF export and LoTW selection see every QSO, past
  100k; already-uploaded QSOs are still skipped so nothing is re-sent. (#56)

### Fixed
- **Rotator (PSTRotator)** stream resync so the beam stops lagging; rebuilds on more fault types. (#58)

_Thanks to Brent (@n9bc) for the filtering/grid/export/rotator work, and to Tic (YO8RFS) and K3UK for the
cluster and country-name reports._

## 2026-07-31 — v2.13.1 "Vega"

**Fixes a lockout when hosting a shared log, and some POTA/multi-op quality-of-life.**

### Fixed
- **"Share on network" could lock you out of your own app.** Turning on hosting made the app require
  a token for its *own* desktop connection, leaving you stuck on an endless "Reconnecting…" screen
  that also blocked Settings. The local machine is now trusted on its own backend (only *other*
  stations need a token). If you hit this on 2.13.0, updating fixes it. (#57)
- **Never get trapped by a connection screen.** After a few failed attempts the reconnect overlay now
  offers **"Continue to app (work offline)"** so you can always reach Settings.

### New
- **Multi-op panel follows your rig** — the *You're on* band/mode auto-fill from your connected rig
  (with Follow radio on) and update as you tune, instead of starting blank.
- **POTA spot fills the worked park (#59)** — clicking a POTA station now carries its park reference
  into the log. POTA mode gains a **Park (worked)** field that auto-fills and uploads as a real POTA
  hunt (`SIG_INFO`); the explicit **P2P** field stays and mirrors into it. General mode drops a
  `POTA US-1234` note into Remarks.

## 2026-07-28 — v2.13.0 "Vega"

**Quality-of-life features from the issue tracker, plus the first multi-op contest-serial coordination.**

### New
- **Multi-op contest serials from the host** — when logging to a shared host, serial numbers are drawn
  from the host's sequence so two operators never log the same number; the on-screen preview reflects
  the host's count, with a local fallback if the host briefly drops. Matches N1MM / N3FJP multi-op
  behaviour. (#52)
- **Sort DXCC by prefix in Statistics** — the DXCC breakdown can sort by primary prefix, shown next to
  each entity. (#49)
- **Q65 and MSK144 modes** added to the mode dropdown. (#50)
- **QRZ profile QSL badges** — the QRZ card shows whether a station accepts LoTW, eQSL and paper QSL at
  a glance. *(Thanks to Brent, @n9bc.)* (#39)
- **Log History auto-filter toggle** — a **History On/Off** switch next to the callsign field lets you
  keep the full history in view instead of auto-filtering to the callsign you're entering; AI and DX
  Coach are unaffected. (#40)

## 2026-07-28 — v2.12.0 "Arcturus"

**Correct time everywhere, new Logbook Health tools, an NTP clock sync, and a cleaner Help & Settings.**

### Changed — QSO times are now UTC end-to-end
The recurring "off by a day" issues are fixed at the root: every QSO is stored, compared, filtered,
exported and uploaded in **UTC**, with date and time from one instant so they can't drift.
- **Re-importing an ADIF no longer duplicates evening QSOs** (the dedupe check missed contacts near
  UTC-midnight; it now matches, so a re-import of the same file skips 100%).
- ADIF, Cabrillo, QRZ, LoTW, eQSL, Club Log and HRDLog all emit the same UTC date **and** time.
- A read/logic fix only — **no re-upload is triggered** and your data isn't rewritten.

### New — Logbook Health (Settings → Logbook Health)
Opt-in, backup-first maintenance for your **local** log; never re-uploads to or deletes from
QRZ / LoTW / eQSL.
- **Verify QSO times** — reconstructs times lost to the old bug (from the ADIF `TIME_ON` field);
  anything uncertain is reported, never guessed.
- **Find duplicates** — keeps one of each same-station/band/minute set (preferring synced, then most
  complete); **different-mode** sets (CW vs FT8) are flagged for you to choose, one always kept.
- **Super Check Partial** (callsign-suggestion master list) moved here.

### New — Sync your PC clock from NTP
**Right-click the header clock** to see your offset from internet time and, on Windows, **Sync now**
(asks for admin approval).

### Fixed — Spotting your own QSO
Clear message when no spot-capable cluster is connected (**SpotHole is receive-only** — add a telnet
cluster). A per-cluster **Spots** toggle picks which cluster sends your spots.

### Improved — Help & Settings
- **Help guide search** with a results dropdown; new **Logbook Health** and **Clock & Time Sync**
  topics; **WAN sharing** guidance (Tailscale / ZeroTier) for multi-op over the internet.
- **Settings reorganized** into a logical flow, with Logbook Health right after Web Logbooks.

## 2026-07-27 — v2.11.0 "Deneb"

**Multi-operator networked logging — early testing (beta).**

> ⚠️ **Multi-op is brand new and in an EARLY TESTING phase.** It works and is tested in-code
> but is **not yet proven at scale on real multi-station hardware** — **don't rely on it for a
> critical contest yet.** Please report issues on
> [GitHub](https://github.com/N8SDR1/SDRLoggerPlus/issues) or the Discord. Single-station
> logging is unchanged. See [Contesting → Multi-operator networked logging](Contesting#multi-operator-networked-logging).

### New — Multi-op networked logging *(early testing / beta)*
Share **one live log across several stations**. Each computer runs its own app + radio; only
the log is shared.
- **Host** a shared log or **connect** to one (host address + per-device token, all secured).
- **Live** — contacts on any station appear on all, with shared dupe-check + score.
- **Outage-tough** — a host/Wi-Fi blip never loses a QSO (queued + re-sent); dupe-check keeps
  working offline from a local cache.
- **Host-allocated serials** (one atomic sequence — WPX/Sweepstakes), **time sync** (all
  stations agree with no internet), a **coordination panel** (who's-on-what + RF-collision
  warnings + operator chat), and a **live ADIF evacuation mirror** to a USB drive.

### Fixed
- Custom ADIF fields (IOTA/SOTA/contest extras) now round-trip faithfully across the shared log.

## 2026-07-27 — v2.10.1 "Capella"

Award/confirmation accuracy, plus QRZ auto-upload and microwave bands.

### New
- **QRZ auto-upload after logging (opt-in)** — Settings → QRZ, off by default. Club Log /
  HRDLog / eQSL already did this; QRZ can now too.
- **Microwave bands** — the log-entry band selector gains **13cm / 9cm / 6cm / 3cm** (plus
  1.25m / 33cm / 23cm), so **QO-100** and other microwave QSOs can be logged.

### Fixed
- **FFMA now counts live-logged QSOs** — grids confirmed on a QSO logged in the app (not
  imported) were invisible to the award. *(thanks @n9bc)*
- **LoTW submode confirmations no longer dropped** — a submode QSO (MSK144 / FT4 / JS8 …)
  is reported by LoTW under its ADIF parent (`MFSK`) and never matched; now matched
  most-specific-first with a guard against confirming a different mode. Your next download
  may pick up confirmations missing for years. *(thanks @n9bc)*
- **Bulk delete no longer leaves awards counting deleted QSOs.** *(thanks @n9bc)*

## 2026-07-27 — v2.10.0 "Capella"

Contesting from either side of the pileup, Super Check Partial call history, and a
club-callsign fix so contest logs never pollute your personal logbook — plus scoring
corrections for the North-America parties.

### New
- **Super Check Partial (call history)** — a suggestions dropdown in Log Entry offering
  matching calls from a bundled master list, **worked-before stations ranked first** with a
  *last-worked* hint, and **prefill from your last QSO** (name / QTH / county / grid, all
  editable). One-click **Update master list** from supercheckpartial.com.
- **Contesting from either side** — for home-area contests (ARRL DX, CQ 160, ARRL 10 m /
  160 m / RTTY Roundup) a **DX operator** now sends the DX-side exchange (power, CQ zone, or
  a serial) instead of a state, and captures the right field from the W/VE stations worked.
  Side chosen from your station country/callsign, with an **Operating as** override.
- **Per-session operating callsign** — run a contest under a **club / portable / special-event
  call** and those QSOs log/export under *that* call, never your personal logbook or LoTW/QRZ.
- **FlexRadio** promoted from experimental to a **supported** radio.
- **Log History** gains a **Grid** column.

### Fixed
- **NAQP / NA Sprint scoring** — multiplier over-count fixed (US/Canada were double-counted
  and non-NA DX wrongly scored a mult; now US states + provinces + NA countries only).
- **CQ WW 160 scoring** — USA/Canada no longer counted as both a state/province and a DX
  country.
- **Contest exchange wiring** — every required sent field is wired + guarded by a test;
  Field Day / Winter FD **Class** (1E, 2F) is captured and exported again.
- **ADIF import** — band/mode validated, fabricated defaults flagged, import-issue report
  shown; edits to imported QSOs persist.
- **Backend test hang** (CI) from a spot-status cache deadlock.

## 2026-07-25 — v2.9.3 "Altair"

### New
- **Grid Tracker Map view** — a **Map / Chart** toggle in the Grid Tracker panel. Chart is
  unchanged and stays default; **Map** paints the same worked/confirmed grids on a real
  basemap (Dark / OSM / Satellite / Terrain) with pan/zoom. Grid labels at zoom, live
  decodes with callsigns in the tooltip, **Fit-to-worked**, and a **Chase** overlay of the
  unworked grids in view. View + basemap are remembered.
- **Worked-grid overlay on the 2D map** — toggleable, with its own band filter.
- **"Mark all as already synced to QRZ"** — maintenance action in **Settings → QRZ** that
  clears pending QSOs to already-synced **without uploading**, curing the imported-log
  duplicate-upload storm. Import "already in QRZ" checkbox reworded to be clear.

### Fixed
- **Double-click-to-call worked again for WSJT-X / JTDX.** A v2.9.2 mode-code change also
  altered the reply, so the decoders silently ignored it. The reply now echoes the
  decode's fields verbatim. *(Needs "Accept UDP requests" in the decoder.)*

## 2026-07-24 — v2.9.2 "Altair"

### New
- **FFMA award** — track all **488** six-metre grids of the contiguous 48 states,
  confirmed by LoTW or paper QSL, in **Statistics → FFMA**. A checklist grouped by grid
  field (confirmed / worked-unconfirmed / needed) with a **Needed** filter.
- **A layout per log mode** — bind a layout to General / POTA / SAT / Contest in
  **Settings → Appearance**; switching modes *offers* to load it (never a silent swap).
- **Up to 10 saved layouts** (was 3).
- **Release the radio to a hardware sat controller** — opt-in in **Settings → S.A.T.**
  stops SDRLogger+'s direct CAT polling while the controller has the rig, for a clean
  shared CI-V bus on older radios (IC-9100). Direct Hamlib only.

### Fixed
- **FlexRadio didn't reconnect on startup** — connected manually but never returned after
  a restart. The Flex backend had no startup reconnect and the saved rig type wasn't
  recorded; both fixed. *(Reported by Bill, WK2X.)*

## 2026-07-24 — v2.9.1 "Altair"

A same-day follow-up to v2.9.0.

### Fixed
- **A failed Hamlib connect made every later attempt silently do nothing.** After one
  failed connect, clicking Connect again did nothing — no error, no change — until the
  app was restarted. Fixed: the service no longer claims a radio it never opened, and a
  retry actually retries.

### New
- **Serial-port collision warning.** Windows can hand a paired radio a COM number that
  virtual-port software (VSPE/ELTIMA, com0com) already holds, and the port then opens the
  wrong device. The picker now flags any number claimed by more than one device.

### Verified
- **IC-705 confirmed over USB** — the first bench-verified Popular Radios entry, with a
  setup hint written from what the radio actually does.

### Corrected
- **Bluetooth CAT is documented as unconfirmed, not working.** On a controlled test an
  IC-705 paired and Windows built the port, but the port would not open and the radio did
  not accept the serial connection — cause unknown, and not on the PC side. USB is the
  confirmed path. See [Supported Radios](Supported-Radios).

## 2026-07-24 — v2.9.0 "Altair" 🛰️

Hands-free satellite operating, much friendlier radio setup, and the FlexRadio detection
fault testers reported is fixed.

### New
- **S.A.T. Web panel** — your CSN S.A.T. controller's **own web interface docked inside the
  app**: next passes, pick a satellite to track, TLE + frequency-database updates, rotator and
  pass log. Real controller, real data.
- **Follow the controller** — optional auto-activate: arms when AOS falls inside your lead time
  (90 s default), releases after LOS, and takes the Log Entry into **SAT** mode and back to
  **General** with it. Manual **Activate** always overrides. Verified on a live AO-07 pass.
- **Popular Radios** — pick the name on your front panel (IC-7300, IC-705, FT-710, TS-590SG,
  K4 …) and speed/bits/PTT are filled in, leaving only the port. It also names the setting *on
  the radio* that has to agree — Icom CI-V baud, Yaesu CAT RATE.
- **Serial ports say what they are** — *"COM3 — Silicon Labs CP210x USB to UART Bridge"*, real
  USB above virtual ports, and **Bluetooth** rigs (IC-705 and similar) labelled as such.
  *(Bluetooth CAT itself is 🧪 unconfirmed — the port appears and is selectable, but on our test
  the radio refused the serial connection. See [Supported Radios](Supported-Radios).)*

### Fixed
- **FlexRadio wasn't detected after the first run** — a Flex announces itself about a second
  after startup, usually before the app window has finished connecting, so that announcement
  went nowhere and the radio was never mentioned again for the session. *(Thanks to Andrew
  O'Brien for the report and the "worked once, then never again" detail that pinned it down.)*
- **Digital decodes never showed stations as already worked** — a decode carries a
  one-character mode code (`~` = FT8) rather than a name, which could never match a logged
  "FT8".
- **Settings were rewritten several times a second** when a configured radio was switched off
  and the Settings window was open.
- **The S.A.T. Activate button was unreliable until a restart**, and the Log Entry didn't
  always follow it.

### Changed
- **PTT is read-only, and now says so** — SDRLoggerPlus never keys your radio; the setting moved
  to **Advanced** with two choices (read over CAT, or don't). DTR/RTS removed.
- **Settings → S.A.T. "Controller Tools" removed** — the embedded S.A.T. Web panel shows the
  same information live.
- **Help guide** — new **Satellites** section, a guide to running alongside **WSJT-X / JTDX /
  MSHV / VarAC** without a COM-port splitter, and a plain statement that radio control needs
  **no separate Hamlib install**.

### Still experimental
- **FlexRadio 6000** 🧪 — the detection fix explains the mixed tester reports; a close-and-reopen
  cycle still needs confirming. Inert unless you own a Flex.
- **Popular Radios** starting values 🧪 — from documentation, not a bench, and marked as such in
  the app until an operator confirms them.

## 2026-07-23 — v2.8.1 "Rigel" 📡

The **stable 2.8 release** — three digital-logging fixes, plus the v2.8.0 rig engine
promoted to stable. **Native FlexRadio 6000 ships as experimental** (verification in
progress; inactive unless you own a Flex).

### Fixed (thanks YO8RFS)
- **JTDX logged QSOs weren't saved** — JTDX's shorter "QSO logged" UDP packet made the
  parser drop the whole message; JTDX now logs (MSHV / ADIF monitor were unaffected).
- **Imported QSOs wouldn't upload to QRZ** — ADIF-monitor/imported contacts were
  marked "already synced," so QRZ upload skipped them. Imports are now not-synced and
  upload normally ("mark as synced" stays for importing a QRZ export).
- **Imported QSOs didn't appear until Reload** — monitor imports now refresh the
  logbook/summary/grid live.

### Promoted to stable from v2.8.0
Unified rig engine · 🧪 experimental FlexRadio 6000 · S.A.T. rig-control lock +
auto-switch · flrig active-rig hand-off & frequency-follow fixes.

## 2026-07-23 — v2.8.0 "Rigel" 📡 (pre-release · Flex test)

A rebuilt rig-control engine, **native FlexRadio 6000 support**, and satellite +
flrig refinements. FlexRadio is new and **not yet bench-verified against hardware** —
this build is a pre-release for Flex owners to test.

### New
- **Native FlexRadio 6000 (SmartSDR) support** — Flex radios are **auto-discovered**
  on your LAN and appear in **Settings → Station → Radio Type → FlexRadio**. Connects
  to the radio's control API **alongside SmartSDR**, follows the active slice, tunes
  frequency/mode. ⚠ **Unverified on hardware** — please report issues.
- **Unified rig engine** — TCI, Hamlib, flrig and FlexRadio now run through one
  internal backend abstraction (no behaviour change to existing rigs).
- **S.A.T. takes the radio during a pass** — while the CSN S.A.T. controller is
  actively tracking, SDRLogger+ **pauses its own rig control** (🛰 badge, greyed
  Band/Mode) and only reads freq/mode from the controller; control resumes when the
  pass ends. Activating the controller auto-switches the Log Entry to **SAT** mode;
  deactivating returns it to **General**.

### Fixed
- **flrig: active rig surfaced** — when the selected rig disconnects, SDRLogger+ hands
  off to another live rig app-wide, so the status bar + Log Entry follow-gate track it.
- **flrig: frequency follows band changes** — flrig now broadcasts its new state after
  an app-initiated tune, so Follow-Radio stays in sync.
- **"Supported TCI radio"** wording on the Meters/Panadapter no-data hints.

## 2026-07-23 — v2.7.0 "Vega" 🛰️

Contest scoring is now exact across the entire catalog, a big Satellite-panel
overhaul, and a batch of logbook-integrity features.

### New
- **Winter Field Day scoring** — QSO points by mode, a power multiplier
  (QRP ×4 / Low ×2 / High ×1), one multiplier per mode (Phone/CW/Digital) per
  band, and a self-declared **objective-bonus** box that adds to the final score.
- **ARRL/RAC section roster** — the Multipliers panel now shows **worked / total**
  sections and lists the ones you still need; the section field flags an unknown
  section as you type.
- **Satellite panel overhaul** — following a connected CSN S.A.T. controller, the
  Log Entry auto-fills satellite, **band**, and up/downlink frequency & mode, and
  the S.A.T. panel shows the live pass in **both miles and km**: azimuth/elevation,
  range, **altitude, footprint**, Doppler-shifted up/downlink, sub-satellite point,
  and signal. It follows the live (Doppler-corrected) frequency on screen but
  **logs the nominal** transponder frequency (what LoTW expects).
- **US Counties Award (USA-CA)** — county tracking and award progress, with county
  capture from ADIF import. *(Brent, N9BC)*
- **Duplicate-QSO warning** on log entry, and a **QSL sync ledger** with credential
  redaction in logs. *(Brent, N9BC)*
- **Credential encryption at rest** + a settings migration framework and a
  frequency-repair pass for older logs. *(Brent, N9BC)*

### Changed
- Contest **Power class** now covers every ruleset that uses a power multiplier
  (Field Day, Winter Field Day, Stew Perry, …).

### Fixed
- **Contest scoring is now exact across the whole catalog** (issue #23). Newly
  correct: CQ WPX low-band ×2 + North-America exception, CQ WW DX NA↔NA = 2,
  CQ WW / ARRL VHF per-band points, ARRL 160 m any-DX = 5, 10-10 member points,
  distance scoring for Stew Perry & ARRL International Digital, and ARRL 10 m
  multipliers counted once per mode.

## 2026-07-19 — v2.6.0 "Vega+" 🌟

Contest release: a rule-aware contest logger for the ARRL & CQ majors, plus a
serious frequency-unit fix and several logging correctness fixes.

### New
- **Contest suite** — data-driven contest logging for the ARRL / CQ majors
  (CQ WW / WPX / 160 / RTTY, ARRL DX / Sweepstakes / 10 m / 160 m / RTTY Roundup /
  Field Day, NAQP, NA Sprint and more). **Contest Entry** window (per-contest &
  per-worked-station exchange, live dupe flagging, running score, serials,
  quick-edit / delete with logbook sync); standalone **Contest Score** and
  **Multipliers** panels; a dupe/mult-coloured **Bandmap**; power-class score
  multiplier; in-session config, role override, resume-session guard. Built-ins
  are read-only (clone to customise).
- **Starter layouts** — a desktop **View → Layouts** menu with five ready-made
  workspaces (General, Contest, POTA, Satellite, Digital) + save / apply / reset.
- **Rig setup moved to Settings → Station** — the standalone Rig panel is gone.
- **Status-bar Mute** — silences all spoken announcements (cuts off mid-sentence).
- **Log Entry auto-fill** — QTH (city + state) and a new **Grid** box fill from the
  callbook; WSJT-X auto-logged QSOs get callbook gap-fill.
- **Combo: auto "+dB over S9"** — RST-Rcvd's over-S9 field fills from the meter.

### Fixed
- **QSO frequency unit (1000×)** — ClubLog / eQSL / HRDLog uploads sent FREQ 1000×
  too high; frequency is now canonical **kHz** end-to-end (forms still show MHz).
- **Edit-a-QSO date shift** — editing could move a contact a day; now done in UTC.
- **Contest QSO export time** — contest QSOs exported `TIME_ON=000000`; real time
  is now kept.
- **Settings numeric inputs** — commit on blur / Enter (clamped) instead of every
  keystroke, so an interrupted edit can't strand a bad value.
- **Contest rule corrections** — ARRL Digital drops RTTY; CQ WW VHF adds FM; Stew
  Perry's bogus grid multiplier removed. (Band-weighted / distance scoring for a
  few contests is a tracked known gap.)

## 2026-07-18 — v2.5.0 "Vega+" 🌟

Fit-more-on-screen release: scale the UI to your display, plus two logging fixes.

### New
- **UI Scale** — two independent, down-only (70–100%) zoom controls for smaller /
  high-density screens. **Whole-app zoom** (desktop): the View menu or
  **Ctrl + / − / 0**, and a stepper in **Settings → Appearance → UI Scale**.
  **Per-panel scale** — a `− % +` stepper in each panel's tabset header (click the
  % to reset), saved with your layout. Map / Globe / Panadapter stay at true
  pixels. *(N9BC)*

### Changed
- The old **Compact Mode** toggles (superseded by UI Scale) are gone.
- The per-panel "open settings" affordance on a tab is now a **gear icon**. *(N9BC)*
- **2D Map** fit-fixes at small sizes; the Layers / Solar fly-outs no longer clip
  under the globe. *(N9BC)*

### Fixed
- **"Today" QSO count** stayed at 0 for QSOs logged in the evening — it compared a
  locally-stored QsoDate against a UTC "today" boundary. It now counts by your
  **local** day.
- **Lightning banner distance** showed km even with the Weather **Alert range** set
  to miles — it now matches the Alert-range unit you set.

## 2026-07-16 — v2.4.0 "Vega+" 🌟

More reach, less friction: see who's hearing *you*, filter the FT8 firehose down
to your alert rules, and reach rig setup straight from the status bar.

### New
- **"Heard Me" signal-path layers** — PSK Reporter (digital) and RBN skimmer
  (CW/RTTY) arcs from your station to every receiver that recently spotted you,
  on both the **3D globe** and the **2D map**. Band follows your rig (or pick one
  / All bands), per-layer look-back windows, clickable receiver points showing
  the RX report (freq / mode / SNR / age). *(N9BC)*
- **Rig status-bar switcher** — the bottom-right pill shows the connected radio;
  **left-click** to switch or connect any configured rig, **right-click** (or
  "Add / manage radios") to open the Rig panel for setup. *(N9BC + N8SDR)*
- **"Match Alerts" decode filter** — the Digital Decodes list can now be narrowed
  to just the decodes that match your **Digital Decode Alert** rules, so a
  "needed grids, North America" rule filters the list too, not only the alerts.

### Changed
- The **Map's Overlays** menu is now simple toggles (Lightning, Rotate Globe,
  PSK Layer, RBN Layer) with shared band/window controls; RBN cluster-feed
  settings moved into **Settings → Map**. *(N9BC)*

### Fixed
- **8-character extended grids** (e.g. `EN54xl17` from PSK Reporter) were rejected
  by the grid→lat/lon parser, silently dropping every 2D-map arc. Now accepted. *(N9BC)*

## 2026-07-16 — v2.3.0 "Vega+" 🌟

Native FT8 / digital-mode tools — decode monitoring, smart alerting, and grid
tracking, built right into SDRLoggerPlus. No JTAlert or GridTracker needed.
See **[Digital Modes](Digital-Modes)** for the full walkthrough.

### New
- **Digital Decodes panel** — the live FT8/FT4 decode stream from WSJT-X / JTDX /
  MSHV over UDP, each decode coloured by what it would give you (new DXCC / band /
  zone / grid), with Needed-only and CQ-only filters. **Double-click a decode**
  and your decoder answers that CQ (WSJT-X / JTDX, with "Accept UDP requests" on).
- **Digital Decode Alerts** (Settings → Digital Decode Alerts) — geo-scoped rules
  that sound / speak / pop only for what you want: an award need (DXCC / band /
  zone / grid) × a region (continent, DXCC entity, US call area, prefix, grid
  field) × band/mode. So "needed grids, North America only, 20m" is one rule.
  Quick-add presets; voice uses the shared Voice section.
- **Grid Tracker panel** — a Maidenhead grid map: worked (green, brighter =
  confirmed), needed (red tint), and stations active right now from the decode
  stream (cyan ring; a needed + live grid pulses "chase now"). Country outlines,
  pan / zoom, hover, VUCC progress, and **Follow Digital Decodes** to lock the
  map to your decoding session.
- **Live log-entry populate** — when your decoder's DX Call changes (you call CQ,
  or a station answers you), it fills the Log Entry, fires the callbook lookup
  (QRZ Profile), and drops the station on the map. The finished FT8 QSO auto-logs
  to Log History.
- **Compact Log History summary** — QSOs / Countries / Grids / Today on one line.

### Changed
- **Settings → WSJT-X / JTDX** is now **Decoder Link (UDP)** — it feeds both
  auto-logging and the live decode stream.

### Fixed
- A grid you just worked no longer re-appears as "needed" on the next decode —
  logging now records the grid in the needed-status cache.

## 2026-07-15 — v2.2.1

### Fixed
- **Settings wouldn't save (HTTP 400).** A non-nullable field that shipped empty
  in 2.2.0 tripped implicit validation and blocked every settings save, on every
  tab. Fixed.

## 2026-07-15 — v2.2.0 "Vega" 🌟

### New
- **DX Coach** — turns live spots + your award needs + solar / gray-line data
  into proactive, factually-grounded operating suggestions, with a needs matrix
  (DXCC / WAS / zones), band-class filters, and optional voice.
- **Confirmations** — Log4OM-style confirmation ingest: LoTW / eQSL / QRZ merge
  into your log with a QSL column (L / E / Q / C), one-click downloads, and
  background auto-sync.
- **Voice** — a shared announcement voice (accent + male / female) for band
  openings, Hot List, RBN alerts, and the DX Coach, with a volume control.

## 2026-07-10 — v2.1.0 "Vega" 🌟

Feature release on the 2.0 "Vega" line.

### New
- **Units — Imperial / Metric master toggle** (Settings → Appearance). One
  switch drives distance, satellite range/altitude, wind, temperature, and
  lightning proximity. The Weather wind switch can still override it (defaults
  to follow the master).
- **WSJT-X / JTDX** now has its own Settings section, with a **second
  independent UDP source** — auto-log from two decoders at once (e.g. WSJT-X
  and JTDX on separate ports).
- **AI talk points — bring your own provider.** Chat AI works with any
  OpenAI-compatible endpoint via a Base-URL field: OpenAI, Anthropic, **Groq**,
  **OpenRouter**, and **Ollama** (local, no key), plus Custom. Provider errors
  now show the real reason. The Help Guide includes an Ollama setup walkthrough.
- **POTA Activators filters** — the DX-cluster toolbar on the POTA panel:
  Follow-rig (Band/Mode), Band, Mode, a Region filter (park location), and
  search. Follow-rig persists across restarts.
- **TCI rig setup — connection check + edit.** Adding a TCI rig probes the
  host:port first, so a wrong port tells you immediately instead of leaving a
  rig that never connects. Saved rigs now have an Edit button (name/host/port).
- **Panadapter** — spectrum height (SPC) and spectrum line-colour controls; the
  palette and line colour live behind a colour gear.
- **ADIF Monitor** — Browse buttons to pick the watched `.adi` files.

### Improvements
- Larger, more legible band-activity tiles in the header bar.
- About page shows the real version number.
- New landscape splash screen.

### Fixes
- **Lightning proximity alert** now reads the freshest strikes (last ~0–10 min)
  instead of data up to an hour old — storm warnings reflect current conditions.

## 2026-07-08 — v2.0.1

### Fixes
- **App icon + splash screen** — replaced the leftover QSOThief-lineage
  artwork with the SDRLogger+ icon. (A dedicated wide splash graphic is
  still to come in a later release.)

## 2026-07-08 — v2.0.0 "Vega" 🌟

First production release of SDRLoggerPlus v2 (.NET 10 backend + React /
Electron). Codename **Vega** — the alpha star of the Lyra constellation,
for the Lyra ↔ SDRLogger+ integration at the heart of this release.

### Lyra Combo Link (headline)
- Two-way link over the existing TCI socket — no bridge app. Grab a call
  in Lyra's CW decoder and it populates SDRLogger+ (call + lookup);
  SDRLogger+ sends the callbook first name back so Lyra's `{NAME}` token
  fills; a `{LOG}`-tagged CW macro logs the QSO in SDRLogger+ as it sends
  the signoff.
- **Auto received-S** — the "S" of RST-Rcvd is computed live from the
  shared S-meter (SNR-gated), with an Auto/Manual toggle; works on CW,
  SSB and digital.
- Survives Lyra restarts (auto-reconnect); a `● Lyra Combo` badge shows
  when linked. Requires Lyra v0.14.0.

### Maps
- **2D Map panel restored** and reworked — a responsive globe + map
  cockpit that stays usable docked small, the focused call/spot offset
  clear of the globe, and a **radio-tower DX marker** on the 2D-map globe.
- **3D globe day/night terminator** with a Settings → Map shade slider.

### DX cluster
- **Follow rig** with independent **Band** and **Mode** toggles — e.g.
  "CW across all bands" or "CW on the current band only" (CWU/CWL fix).

### Elsewhere
- **In-app User Guide** (About → Open the User Guide) covering every
  feature, plus GitHub + Discord links.
- **"Lyra" theme** (Settings → Appearance) styled after the Lyra SDR.
- **Analog meter** shows mode + frequency on one line (white RX / red TX),
  TCI-aware.
- **Updater** matches Lyra: pre-releases visible, once-per-version, shows
  the changelog in the prompt.

## 2026-07-06 — Panadapter deep-clean session

### Fixes
- **Panadapter spectrum orientation** — un-mirror HL2 baseband so the RF
  spectrum reads correctly (USB energy right of the VFO, LSB left).
  Matches Lyra's own panadapter on the same TCI stream.
- **Panadapter waterfall dynamic range** — auto-track noise floor with
  a dB-stretch mapping so background pixels reliably sit at LUT[0]
  regardless of signal strength. Matches Lyra's `AutoDbScaler`.
- **Panadapter waterfall grid alpha** — bumped from 6% → 35% so the grid
  is visible without fighting for attention.

### Additions
- **TCI-driven filter passband overlay** — translucent green rectangle
  over the RX filter's actual Hz range, with a compact mode + width
  chip in the header (`USB 100 to +2700 Hz`, `CWU 500 Hz`). Reads
  TCI's `rx_filter_band` and `cw_pitch` — no per-mode guessing.
- **Four waterfall palettes** — Classic, Heat, Viridis, Rainbow.
  Viridis and Rainbow are byte-for-byte identical to Lyra's palettes
  so the two apps render matching waterfalls side by side.
- **Panadapter STEP picker** — mouse-wheel tuning step
  (1 Hz / 10 Hz / 100 Hz / 500 Hz / 1 kHz / 2.5 kHz / 5 kHz / 10 kHz).
  Shared with the Rig panel's VFO wheel step.
- **Waterfall floor / ceiling sliders** — dB-stretch style controls
  that shift/compress the LUT into the interesting signal window.

## 2026-07-06 — POTA + spot + cluster QoL

### Additions
- **POTA self-spot** — the "Spot Myself" button in the LogEntry POTA
  banner now POSTs to `api.pota.app/spot`. Set POTA credentials in
  Settings → Web Logbooks → POTA.
- **DX cluster outbound spot** — LogEntry's Spot button sends
  `dx FREQ CALL COMMENT` to the primary DX cluster. Only one cluster
  gets the spot at a time (clusters peer + relay upstream, so posting
  to multiple would flag your call as a duplicate source).
- **Primary spot cluster picker** — Settings → Cluster gains an
  "Outbound Spots" dropdown to choose which of your configured
  telnet clusters receives self-spots.
- **DX cluster spot cap + age filter** — Settings → Cluster gains a
  Max Spots slider (50–300) and header dropdown for the age filter
  (5 / 10 / 15 / 30 / 60 min).

### Fixes
- **TCI spot click-twice-to-set** — LogHub now sends frequency before
  mode on the TCI path, matching Lyra's expected order. First click
  lands correctly.
- **TCI CWU/CWL routing** — inbound `modulation:0,CW` now derives
  CWU / CWL from the current dial (>10 MHz = CWU, <10 MHz = CWL,
  standard ham convention).
- **HamQTH lookup stall** — dropped 15 s → 5 s timeout, added a
  negative-result cache, hard-stopped at 6 s in the LogHub chain so
  a slow HamQTH server can't hang the callsign panel.

## 2026-07-05 — eQSL + UDP ADIF + Log-entry mode arc

### Additions
- **eQSL.cc real-time upload** — every logged QSO fires an
  `ImportADIF.cfm` POST if enabled (Settings → Web Logbooks → eQSL).
  Includes a Test Credentials button.
- **Generic UDP ADIF listener** — port 52001 (v1 default) auto-imports
  ADIF records broadcast by VarAC / N1MM / Logger32 / DXKeeper. Enable
  in Settings → ADIF File Monitor.
- **Log-entry mode arc** — the LogEntry panel now has General / POTA /
  SAT tabs (matching v1 SDRLogger+).
  - **General** — mode-switcher + v1.x-style field layout.
  - **POTA** — activating-park chip, P2P park ref field,
    `my_pota_ref` / `pota_ref` tagged in AdifExtra.
  - **SAT** — bespoke fields for satellite name, uplink/downlink
    freq + mode, worked-station grid. Auto-populates from the S.A.T.
    controller when it's tracking a pass.

### Fixes
- **Log History stats** — Countries + Grids now count correctly on
  imported logbooks (was counting by DXCC id, which was null on v1
  ADIF exports; now counts distinct Country name).
- **Log History Remarks column** — the empty column between Country
  and the edit/delete buttons now shows the QSO's Remarks / Comment.
- **Band case normalization in stats** — mixed-case bands ("40m" vs
  "40M") from different ADIF sources now collapse into one bucket.
- **SAT panel v1 parity** — added missing rows (AZ / EL, Max EL,
  Range, Time to LOS / AOS in, Elapsed) and a proper Transponder
  subsection. Text brightened from washed-out dark-300/400 to
  readable dark-100/200. Pass Log always renders its header.

### Settings
- **HamQTH Test Credentials button** — parity with the QRZ tab.
- **Weather alert banner** now renders at the top of the app
  (was pinned at the bottom above the status bar).

## Session notes

Each session's work is grouped chronologically above.
For fine-grained commit history, see `git log` on the `v2-alpha` branch.
