# Dash Commander privacy: beta settings stats, crash reports and license checks

Dash Commander works fully offline for playing. The only things it can send over the internet are:

- the **optional, anonymous beta settings stats** described here (off unless you say yes)
- a **crash report you choose to send** (see [Crash reports](#crash-reports))
- **license activation and refresh** checks (see [Beta license keys (0.8.2)](#beta-license-keys-082))

Stats and crash reports are never sent automatically. License checks happen when you enter a key and
when the app refreshes it.

## What it's for

Roman tunes the default trigger feel. These stats show which trigger settings testers actually drive
with, for how long, and how they rate them, so testers' favourites can be compared with the default.

## When you're asked

- Once, a few seconds after Dash Commander starts (a Yes/No window with the full text below), and on the
  settings page (**Help tune the triggers**) until you answer.
- You can change your mind any time: settings page, or tray → **Beta settings stats**.
- Answering No (or closing it) means nothing is recorded or sent.

## Exactly what is sent (only if you said yes)

| Data | Example | Why |
|---|---|---|
| Random tester ID made on your PC | `3f1c…-…` (UUID v4) | Groups your sessions without knowing who you are |
| Dash Commander version | e.g. `X.Y.Z-beta` | Compare builds |
| Game | `fh5`, `fh6`, `forza_fm`, `assetto` | Feel differs per game |
| Car class / PI, if the game reports it | `A`, `800` | Feel differs per class |
| Every trigger/feel setting + a short hash of them | `gas_stiffness: 2, abs_strength: 7, …` | The point of the stats |
| Preset in use | `Default`, `Light`, `(custom)`, `(your saved preset)` | Built-in names only. Names you give your own presets are **not** sent |
| Preset fingerprint (if present) | a 16-hex hash such as `a1b2c3d4e5f60789` | A hash of the trigger settings (plus a built-in or imported pack name / tags, when those apply). It is **not** an identity: it only lets testers who imported the same shared `.dcpreset` aggregate together. It cannot be reversed to a name, email or PC. |
| Seconds driven on each settings combination | `1834.0` | Only counts while game data is flowing **and** the car is moving (not menus, pauses or parked) |
| Session number | `12` | How many sessions you've played |
| Settings changes | from hash → to hash, how long you drove the old settings | Which settings people move away from |
| Your 1–5 answer to "How did it feel?" (optional) | `4` | Only if you answer |

The exact list of fields is fixed in the app's code: anything else is stripped before sending, and
automated tests check this.

## Beta license keys (0.8.2)

To activate or refresh a key the app sends, over HTTPS to the license service only: the key itself (so
the server can hash it; the database stores **only the hash**, plus a label the developer assigned, a
revoked flag and a max-activation count), a **hash of a machine identifier** (never the raw Windows
MachineGuid or a PC name), and the app version. The server returns a short signed token (status +
expiry, about 7 days) which is kept on your PC so the app can keep running offline. License keys and
tokens are stripped out of crash reports. They are **not** included in beta settings stats or in
exported ``.dcpreset`` files.

If a key is revoked or has expired and the app cannot refresh it, a lock screen offers the Discord
invite so you can ask for help. Checking for updates still works.

## What is never sent

Your name, email, Windows or PC name, IP address, location, car positions or routes, car names,
controller serial numbers, paired devices, file paths, logs or any files.

**Preset export / import** (`.dcpreset` files, or "Copy as text" for Discord) contains only
schema/app version, trigger settings, optional car/game tags, and the fingerprint hash above.
Exports are refused if they would include a tester id, install id, email, IP, pairing tokens or
similar identity fields. Importing a file does not turn beta stats on, and does not send the file
itself — only the usual session rows, and only if you already opted in.

**IP addresses:** our database has no IP column and never stores one. Like any website, the hosting
service (Supabase) sees the connection's IP address when data arrives and may keep it briefly in its
standard server logs; it isn't added to the stats, crash reports or license records.

## When it's sent

Rows wait in a small file on your PC (`beta_telemetry_queue.jsonl` in the Dash Commander data folder,
`%APPDATA%\DashCommander`) and are sent at the end of a session, when you exit, and every 15 minutes,
over HTTPS. If you're offline they wait and are retried later (the file is capped in size).

If the build has no stats server configured, nothing is sent at all and the settings page says
**not configured**.

## See it, stop it, delete it

- **View what's shared:** settings page → *View what's shared*, or tray → Beta settings stats → *View
  what's shared…*. Shows your tester ID, the exact field list, your current settings snapshot and every
  row waiting to be sent.
- **Turn off:** untick *Share anonymous settings stats*. Anything not sent yet is deleted from your PC.
- **Delete my data:** settings page or tray → *Delete my shared data*. This turns sharing off, deletes
  the local queue, and asks the server to delete every row with your tester ID. If you're offline it
  retries automatically. If you opt in again later you get a new tester ID.

## Who can see it

Only the project owner (Roman), in the hosted dashboard. The key built into the app can only add
rows and request deletion of a tester ID; it can't read anything.

Questions: ask Roman (the same way you send feedback), or on [Discord](https://discord.gg/JAGbraKUnX).

## Crash reports

If Dash Commander crashes, it saves a report **on your PC** (in the `crashes` folder inside the Dash
Commander data folder, `%APPDATA%\DashCommander\crashes`). The next time it starts it shows
**"Dash Commander closed unexpectedly"** with **Copy report**, **Open folder**, **Send report** and
**Dismiss**. Tray → **Report a problem…** makes the same kind of report on demand (latest log plus a
settings summary).

**What's in a report:** the Dash Commander version, Windows version, Python/build info, controller model
and connection (USB / Bluetooth), Xbox-controller translation state, the game and plugins in use, which
features are switched on, the last 200 log lines and the error's traceback. You can read the full text in
the window before doing anything with it.

**Removed before it's even saved:** your Windows user name and home folder path (shown as
`%USERPROFILE%`), your PC name, IP addresses (your home network address shows as `<lan-ip>`, others as
`<ip>`), MAC addresses, controller serial numbers and device IDs, and email addresses. Paired-device
tokens, the beta tester ID, the pairing code, license keys and license tokens are never included.

**Sending:** only when you click **Send report**. If beta stats sharing is on, it's sent with your tester
ID. If it's off, the window asks whether to send **just this one** report; that creates a random ID (or
reuses the existing one) but does **not** turn stats sharing on. **Delete my shared data** deletes your
crash reports from the server too. **Copy report** never sends anything: it puts the text on your
clipboard so you can paste it into #bug-reports yourself.

The server accepts at most 20 reports per install per day, and each report is at most 64 KB.
