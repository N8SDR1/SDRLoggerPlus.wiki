# Troubleshooting

Common issues and fixes. If you're stuck, ask on **[Discord](https://discord.gg/r3Cuj5NA9p)** or **[open an issue](https://github.com/N8SDR1/SDRLoggerPlus/issues)**.

## A TCI radio won't connect

- **Check the port.** When you add a TCI rig, SDRLoggerPlus now **probes it first** — if the check fails, it tells you the port didn't respond. Confirm the radio's TCI server port under its own **Setup → CAT / TCI** (Thetis and Lyra each expose it there) and that the radio/software is actually running.
- Use the **Test** button in the Rig panel's TCI form to verify a host:port before saving, or **Edit** a saved rig to correct the port.
- Host is usually `localhost` (same PC) or the radio PC's IP.

## A Hamlib radio (Icom / Yaesu / Kenwood) won't connect

- **Start with "Popular Radios."** Pick the name on your front panel and the speed, bits and
  PTT settings are filled in for you — most failures are one of those being wrong.
- **Check the setting on the radio.** This is the usual culprit, and nothing in SDRLoggerPlus
  can detect it: the rig's own CAT speed has to match. Icom — *Menu → Set → Connectors → CI-V*
  (CI-V USB baud, and CI-V USB Echo Back **off**). Yaesu — *CAT RATE* in the menu.
- **Try the other COM port.** Many modern Icom and Yaesu radios present **two** ports over one
  USB cable, and the wrong one behaves exactly like a dead cable. The port list names the device
  behind each port to help you tell them apart.
- **Nothing to install.** SDRLoggerPlus bundles Hamlib — you don't need a separate Hamlib
  download or a `rigctld` daemon. (On **Linux** we use your distribution's copy: if the model
  list is empty, `sudo apt install libhamlib4` or `sudo dnf install hamlib`.)
- **IC-705 over Bluetooth?** 🧪 Unconfirmed. Pairing works and the port appears (labelled
  *Bluetooth*), but on our test opening the port failed with *"the remote system is not
  available"* — at any baud rate, with the radio registered as a data device, USB unplugged, no
  duplicate COM registrations, and the same result from a bare serial open with SDRLoggerPlus not
  running. If you hit that, the radio isn't accepting the serial connection and there is nothing
  to fix on the PC side. Worth trying: remove the pairing on both sides and re-pair **initiating
  from the radio**.
  **Wi-Fi** uses Icom's RS-BA1 protocol, which we don't speak directly — run
  [wfview](https://wfview.org/) and connect to its `rigctld` server instead.
- **Two devices on one COM number?** Virtual-port software (VSPE/ELTIMA, com0com) often doesn't
  register with the Windows COM name arbiter, so Windows can hand a paired radio a number that is
  already taken — and opening it reaches the wrong driver. SDRLoggerPlus flags this in the port
  picker; fix it in Device Manager → the port → **Port Settings → Advanced → COM Port Number**.

## A FlexRadio isn't discovered

- **Update to v2.9.0 or later.** Earlier builds had a startup race: the radio announces itself
  about a second after the backend starts, and if that landed before the app window finished
  connecting, the radio stayed invisible for the whole session — typically showing as "worked
  the first time, never again."
- Check the Flex is powered on and on the **same subnet**; discovery is a LAN broadcast on UDP
  **4992** and won't cross a router or a blocked firewall rule.
- You do **not** need to close SmartSDR or Aether — the radio's API is multi-client and
  SDRLoggerPlus connects alongside them.

## My decoder and SDRLoggerPlus fight over the radio

You don't need a COM-port splitter (and we'd steer you away from one — CAT is
request-and-response, so two apps polling one radio read each other's replies). Either:

- **Let WSJT-X / JTDX / MSHV own the port** and don't connect a rig in SDRLoggerPlus at all — it
  follows over UDP, and double-clicking a decode asks *your decoder* to call the station; or
- **Give the port one owner** — run **flrig** or **`rigctld`**, and point every application at
  it, SDRLoggerPlus included.

## A logged contact has no frequency, or the wrong one

- Before **v2.15.8**, logging a contact emptied the Log Entry frequency box, which then showed a grey **14.250** hint. If the rig didn't report a new frequency before the next contact, that contact was saved with no frequency. Update to v2.15.8 or later. While following a rig, Log Entry now logs the rig's current frequency every time.
- Check that the **Following** badge at the top of Log Entry is on and your radio shows as connected. The frequency box then has a green dot and can't be typed in.
- To find and fix earlier contacts with no frequency, use **Settings → Logbook Health → Find missing frequencies** (v2.15.10). Or turn on the **Freq** column in Log History and filter it for **Blank**, then use **Edit QSO**.

## The panadapter is blank

- The panadapter is **TCI-only** — it needs a connected **TCI** radio streaming IQ (Lyra / Thetis / SunSDR). Hamlib and flrig don't provide a panadapter.
- Make sure the TCI radio is connected (green in the Rig panel) and actually running its TCI server.

## AI talk points return an error

- The error shows the **real reason** from the provider: a bad key, an unknown model, a used-up quota, or a server that can't be reached.
- **"Model not found" or a retired model:** open **Settings → Chat AI** and pick a model from the list. The list loads live from the provider. Releases before v2.15.0 had model names built in, and the providers have since retired them.
- **Ollama:** make sure Ollama is running and you've pulled a model (`ollama pull llama3.2`). Installed models appear in the Model list.
- Free options that avoid quota headaches: **Ollama** (local, no key), **Google Gemini** (free key) or **Groq** (free key). Set them under **Settings → Chat AI** — see **About → Help → AI Talk Points** for the Ollama setup.

## Callbook lookups aren't filling in

- Add credentials under **Settings → Web Logbooks → QRZ** (or HamQTH) and use the **Test Credentials** button. Without a callbook, SDRLoggerPlus falls back to the bundled **cty.dat** for country + approximate coordinates only.
- The **QRZ Profile** callsign box and the Log Entry callsign fill each other. A call of at least three characters starts the lookup.

## Push to QRZ wants to send my whole log

Contacts imported from a file that doesn't record a QRZ upload status count as not
uploaded. If they're already in your QRZ logbook, press **Cancel** when Push to QRZ asks,
then use **Settings → Web Logbooks → QRZ.com → Mark all as already synced to QRZ**.
Sending them anyway does no harm (QRZ refuses duplicates, and they're then marked as
uploaded); it's only slow. See [Logbook](Logbook#push-to-qrz).

## Digital contacts are logged twice

Before v2.15.13, a program that sends contacts over the Decoder Link *and* writes them
to a log file the ADIF Monitor watches (STD, for example) got each contact logged twice.
Update to v2.15.13 or later: each contact is then logged once, and you can keep both
inputs on. Remove doubles already in your log with **Settings → Logbook Health → Find
duplicates**, which keeps the best copy of each. See
[Digital Modes](Digital-Modes#setup--decoder-link-udp).

## Old contacts show as not sent to Club Log

SDRLogger+ only records Club Log uploads it made itself. Upload your exported ADIF on
clublog.org, then use **Settings → Web Logbooks → Club Log → Mark all as already on Club
Log**. See [Logbook](Logbook#club-log).

## Club Log Test Connection fails

As of v2.15.11, Club Log uses a **token** from Club Log → **Settings → API** (see
[Logbook](Logbook#club-log)). The old email, application password and application key
are no longer used. **Test Connection** checks the token and callsign currently in the
form and shows Club Log's reply.

- **HTTP 401**: the token wasn't accepted. Copy it again with Club Log's copy button (no
  spaces), or revoke it and create a new one. A token unused for six months is deleted.
- **HTTP 403**: the token is fine, but the callsign isn't on that Club Log account.
  Correct the callsign, or leave it empty to use your station callsign.
- **Test mode** tokens check contacts without storing them. Create a normal token.
- After a refused token or callsign, uploads pause on their own. Save a new token or
  callsign, or run a passing test, to resume.

## Windows / macOS won't open the app

- The builds aren't code-signed/notarized yet. **Windows:** SmartScreen → **More info → Run anyway**. **macOS:** right-click the app → **Open** → confirm.

## SDRLogger+ uses a lot of memory

- Before **v2.15.7**, lightning ripples on the **3D Globe** or the 2D Map's globe view stayed in memory after they faded. During storms the app could grow by 100 MB or more a minute. Update to v2.15.7 or later.
- On an older version, restarting SDRLogger+ frees the memory. Turning **Lightning** off on the map stops the growth.
- In Task Manager, SDRLogger+ shows several processes. The page and graphics processes normally use a few hundred MB each, and the server (`SDRLoggerPlus.Server`) holds your log in memory, so a large log means a larger server process.

## Weather / lightning alerts

- Configure sources under **Settings → Alerts → Weather** (NWS, Ambient, Ecowitt). The lightning proximity alert reads the freshest strike data; if skies are quiet it will simply report no alert.

## Reset or move your setup

- **Settings → Backup & Restore** — turn on scheduled backups, or **Export / Import all app settings** to a single file to move your whole setup to another PC.

---

**See also:** [Installation](Installation) · [Supported Radios](Supported-Radios) · [Quick Start](Quick-Start)
