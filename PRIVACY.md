# Dash Commander privacy: beta settings stats

Dash Commander works fully offline. The only thing it can ever send over the internet on its own is the
**optional, anonymous beta settings stats** described here. It is **off** unless you say yes.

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
| Seconds driven on each settings combination | `1834.0` | Only counts while game data is flowing **and** the car is moving (not menus, pauses or parked) |
| Session number | `12` | How many sessions you've played |
| Settings changes | from hash → to hash, how long you drove the old settings | Which settings people move away from |
| Your 1–5 answer to "How did it feel?" (optional) | `4` | Only if you answer |

The exact list of fields is fixed in the app's code: anything else is stripped before sending, and
automated tests check this.

## What is never sent

Your name, email, Windows or PC name, IP address, location, car positions or routes, car names,
controller serial numbers, paired devices, file paths, logs or any files.

**IP addresses:** our database has no IP column and never stores one. Like any website, the hosting
service (Supabase) sees the connection's IP address when data arrives and may keep it briefly in its
standard server logs; it isn't added to the stats.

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

Only the project owner (Roman), in the Supabase dashboard. The key built into the app can only add
rows and request deletion of a tester ID; it can't read anything.

Questions: ask Roman (the same way you send feedback).
