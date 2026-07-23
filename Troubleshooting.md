# Troubleshooting

Common issues and fixes. If you're stuck, ask on **[Discord](https://discord.gg/r3Cuj5NA9p)** or **[open an issue](https://github.com/N8SDR1/SDRLoggerPlus/issues)**.

## A TCI radio won't connect

- **Check the port.** When you add a TCI rig, SDRLoggerPlus now **probes it first** — if the check fails, it tells you the port didn't respond. Confirm the radio's TCI server port under its own **Setup → CAT / TCI** (Thetis and Lyra each expose it there) and that the radio/software is actually running.
- Use the **Test** button in the Rig panel's TCI form to verify a host:port before saving, or **Edit** a saved rig to correct the port.
- Host is usually `localhost` (same PC) or the radio PC's IP.

## The panadapter is blank

- The panadapter is **TCI-only** — it needs a connected **TCI** radio streaming IQ (Lyra / Thetis / SunSDR). Hamlib and flrig don't provide a panadapter.
- Make sure the TCI radio is connected (green in the Rig panel) and actually running its TCI server.

## AI talk points return an error

- The error now shows the **real reason** from the provider. A 400/404 usually means the **model name** is wrong or your key can't access it; a 429 means you're out of quota.
- Free options that avoid quota headaches: **Ollama** (local, no key) or **Groq** (free key). Set them under **Settings → Chat AI** — see **About → Help → AI Talk Points** for the Ollama setup.

## Callbook lookups aren't filling in

- Add credentials under **Settings → Web Logbooks → QRZ** (or HamQTH) and use the **Test Credentials** button. Without a callbook, SDRLoggerPlus falls back to the bundled **cty.dat** for country + approximate coordinates only.

## Windows / macOS won't open the app

- The builds aren't code-signed/notarized yet. **Windows:** SmartScreen → **More info → Run anyway**. **macOS:** right-click the app → **Open** → confirm.

## Weather / lightning alerts

- Configure sources under **Settings → Alerts → Weather** (NWS, Ambient, Ecowitt). The lightning proximity alert reads the freshest strike data; if skies are quiet it will simply report no alert.

## Reset or move your setup

- **Settings → Backup & Restore** — turn on scheduled backups, or **Export / Import all app settings** to a single file to move your whole setup to another PC.

---

**See also:** [Installation](Installation) · [Supported Radios](Supported-Radios) · [Quick Start](Quick-Start)
