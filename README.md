# Dash Commander v0.8.7-beta

Dash Commander is a small Windows tray app for racing games such as Forza Horizon and Forza Motorsport.
It turns the game's telemetry into **DualSense / DualSense Edge adaptive-trigger effects** (brake weight,
ABS pulse, traction-loss feedback, shift buzz). It also gives you a **live dashboard** you can open
on a phone, tablet or second screen.

This repo only hosts the installer downloads. The source code is private.

**Status:** beta, release `v0.8.7-beta`. Expect rough edges, and please report anything odd in
[Discord](https://discord.gg/JAGbraKUnX) (**#bug-reports**). What changed: [CHANGELOG.md](CHANGELOG.md).

**Latest download:** [Dash Commander v0.8.7-beta](https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.7-beta) → **DashCommander-Setup-0.8.7-beta.exe**. The newest release is always the one marked **(latest beta)**; older ones say **(superseded)**.

A **license key** is required (since 0.8.2). Enter it on first launch. If you need a key, ask the
developer on [Discord](https://discord.gg/JAGbraKUnX).

## Requirements

- Windows 10 or 11 (64-bit)
- A DualSense or DualSense Edge controller (USB or Bluetooth)
- A beta license key in the form `DC-XXXX-XXXX-XXXX-XXXX` (see below)
- Since 0.7.6: games that don't support the DualSense (for example the **Microsoft Store / Xbox app**
  version of Forza) see it as an **Xbox controller**. This optional feature uses the free **ViGEmBus**
  driver. The installer is driver-free and doesn't install it; Steam games don't need it. If you play
  Store / Xbox app games and don't have ViGEmBus, the app links to the official
  [ViGEmBus 1.22.0 release](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) and has a
  **Recheck** button. If you installed it, it stays installed if you uninstall Dash Commander, because
  other controller apps share it.
- You don't need to install Python. Everything is included in the installer.

## New in 0.8.x

- **License keys (since 0.8.2):** on first launch, enter a key in the form **DC-XXXX-XXXX-XXXX-XXXX**.
  Each key works on **2 PCs**. Ask the developer on [Discord](https://discord.gg/JAGbraKUnX) if you
  need one. After you activate, a signed token lets the app keep running **offline for about 7 days**.
  The key is stored in your user settings folder, so an update keeps you licensed — you should not
  have to enter it again, and it does not count as a second PC. If a key is revoked, a lock screen
  offers the Discord invite; checking for updates still works.
- **Crash reports (opt-in):** if the app closes unexpectedly, it saves a scrubbed report on your PC
  and offers **Copy report**, **Open folder**, **Send report** or **Dismiss**. Nothing is sent unless
  you click **Send report**. You can also use tray → **Report a problem…**, or paste a copied report
  into Discord **#bug-reports**.
- **ABS pulse, traction-loss grain and shift light:** the brake (L2) pulses during lock-up on top of
  the progressive pedal feel; the throttle (R2) gets a light grain when the driven wheels spin; the
  lightbar runs green → amber → red and flashes at redline. Each has an on/off toggle and a 0–100 %
  strength slider.
- **Setup wizard:** first launch (after the license) walks you through the controller, installed
  games, Data Out IP and port, and the phone dash QR. You can skip it and reopen it from the tray.
- **Auto-updater:** Dash Commander can check this releases repo for a newer build. **Update now**
  verifies the download (SHA-256) and installs only when you click. **View release page** opens the
  GitHub release page, never a direct .exe link.
- **Panic hotkey:** **Ctrl+Alt+P**, or hold **PS + Options** for 1 second, turns both trigger effects
  and rumble off immediately. Press again to restore. The hotkey is rebindable.
- **Settings export / import:** save or load a `.dcpreset` file (or copy it as text for Discord).
  Files do not include your name, email or install id.
- **Bug reports:** post in Discord **#bug-reports** (include the version, the game, and the steps).
  You can attach the debug log from the tray: **Save debug log for feedback (to Desktop)**.

Also in 0.8.0: a **conflicting apps** window, the **PS + Create** shortcut to switch the Xbox
controller on/off, a **double-input** check, and optional anonymous **beta settings stats** (off
unless you say yes). See [PRIVACY.md](PRIVACY.md) and [CHANGELOG.md](CHANGELOG.md).

## Install

1. Open the [v0.8.7-beta release page](https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.7-beta)
   and download **DashCommander-Setup-0.8.7-beta.exe** from the newest release, **Dash Commander v0.8.7-beta (latest beta)**.
2. Run it. You don't need admin rights to install. Leave **Allow Dash Commander through Windows
   Firewall** ticked: Windows asks for permission once (click **Yes**) so the game can reach the app.
3. **Windows SmartScreen warning is expected.** The installer isn't code-signed yet, so Windows may
   show "Windows protected your PC". Click **More info**, then **Run anyway**.
4. Follow the installer, then enter your **license key** when Dash Commander opens (form
   `DC-XXXX-XXXX-XXXX-XXXX`). After that, the **setup wizard** walks you through the controller,
   your game, and Data Out. You can skip the wizard; Dash Commander then lives in the system tray
   (check the `^` overflow).
5. In the game, set **Data Out: On**, **Data Out IP Address**: the **Data Out IP** shown in the
   wizard, on the welcome page and in the tray menu (this PC's network IP, e.g. `192.168.1.144`),
   **Port: 5607**. For Forza Motorsport also set **Data Out Packet Format: Dash**.
   `127.0.0.1` also works for a game on the same PC, but use the shown IP first.
6. Nothing arriving, or no trigger feedback? Tray → **Diagnostics** checks each step and tells you
   what to fix. Its **Trigger test** (also in the tray) holds any effect until you turn it off, no game
   needed. The tray also shows **Last game packet**, live.

See [TESTING.md](TESTING.md) for the step-by-step test checklist, including how to
save the debug log for feedback.

## Privacy

Dash Commander works offline for playing. The only things it may send are **optional, anonymous beta
settings stats** (off unless you say yes), a **crash report you choose to send**, and **license
activation / refresh** checks. Details, and how to view or delete your data:
[PRIVACY.md](PRIVACY.md).
