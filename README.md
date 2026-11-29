# Dash Commander v0.7.1-beta

Dash Commander is a small Windows tray app for racing games such as Forza Horizon and Forza Motorsport.
It turns the game's telemetry into **DualSense / DualSense Edge adaptive-trigger effects** (brake weight,
ABS pulse, traction-loss feedback, shift buzz). It also gives you a **live dashboard** you can open
on a phone, tablet or second screen.

This repo only hosts the installer downloads. The source code is private.

**Status:** beta, release `v0.7.1-beta`. Expect rough edges, and please report anything odd. What changed: [CHANGELOG.md](CHANGELOG.md).

**Latest download:** [Dash Commander v0.7.1-beta](../../releases/tag/v0.7.1-beta) → **DashCommander-Setup-0.7.1-beta.exe**. The newest release is always the one marked **(latest beta)**; older ones say **(superseded)**.

## Requirements

- Windows 10 or 11 (64-bit)
- A DualSense or DualSense Edge controller (USB or Bluetooth)
- You don't need to install Python. Everything is included in the installer.

## Install

1. Go to the [Releases page](../../releases) and download **DashCommander-Setup-0.7.1-beta.exe** from the newest release, **Dash Commander v0.7.1-beta (latest beta)**.
2. Run it. You don't need admin rights.
3. **Windows SmartScreen warning is expected.** The installer isn't code-signed yet, so Windows may
   show "Windows protected your PC". Click **More info**, then **Run anyway**.
4. Follow the setup wizard. Dash Commander opens a welcome page when it's done and then lives in
   the system tray (check the `^` overflow).

See [TESTING.md](TESTING.md) for the step-by-step test checklist (about 15 minutes), including how to
save the debug log for feedback.
