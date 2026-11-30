# Dash Commander v0.7.6-beta

Dash Commander is a small Windows tray app for racing games such as Forza Horizon and Forza Motorsport.
It turns the game's telemetry into **DualSense / DualSense Edge adaptive-trigger effects** (brake weight,
ABS pulse, traction-loss feedback, shift buzz). It also gives you a **live dashboard** you can open
on a phone, tablet or second screen.

This repo only hosts the installer downloads. The source code is private.

**Status:** beta, release `v0.7.6-beta`. Expect rough edges, and please report anything odd. What changed: [CHANGELOG.md](CHANGELOG.md).

**Latest download:** [Dash Commander v0.7.6-beta](../../releases/tag/v0.7.6-beta) → **DashCommander-Setup-0.7.6-beta.exe**. The newest release is always the one marked **(latest beta)**; older ones say **(superseded)**.

## Requirements

- Windows 10 or 11 (64-bit)
- A DualSense or DualSense Edge controller (USB or Bluetooth)
- New in 0.7.6: games that don't support the DualSense (for example the **Microsoft Store / Xbox app**
  version of Forza) see it as an **Xbox controller**. The installer offers the free, signed **ViGEmBus**
  driver for this if it isn't installed yet (one admin prompt). It stays installed if you uninstall
  Dash Commander, because other controller apps share it.
- You don't need to install Python. Everything is included in the installer.

## Install

1. Go to the [Releases page](../../releases) and download **DashCommander-Setup-0.7.6-beta.exe** from the newest release, **Dash Commander v0.7.6-beta (latest beta)**.
2. Run it. You don't need admin rights to install. Leave **Allow Dash Commander through Windows
   Firewall** ticked: Windows asks for permission once (click **Yes**) so the game can reach the app.
3. **Windows SmartScreen warning is expected.** The installer isn't code-signed yet, so Windows may
   show "Windows protected your PC". Click **More info**, then **Run anyway**.
4. Follow the setup wizard. Dash Commander opens a welcome page when it's done and then lives in
   the system tray (check the `^` overflow).

5. In the game, set **Data Out: On**, **Data Out IP Address**: the **Data Out IP** shown on the
   welcome page and in the tray menu (this PC's network IP, e.g. `192.168.1.144`), **Port: 5607**.
   `127.0.0.1` also works for a game on the same PC, but use the shown IP first.
6. Nothing arriving, or no trigger feedback? Tray → **Diagnostics** checks each step and tells you
   what to fix. Its **Trigger test** (also in the tray) holds any effect until you turn it off, no game
   needed. The tray also shows **Last game packet**, live.

See [TESTING.md](TESTING.md) for the step-by-step test checklist (about 15 minutes), including how to
save the debug log for feedback.
