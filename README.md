# Dash Commander (beta 0.7.0)

Dash Commander is a small Windows tray app for racing games such as Forza Horizon and Forza Motorsport.
It turns the game's telemetry into **DualSense / DualSense Edge adaptive-trigger effects** (brake weight,
ABS pulse, traction-loss feedback, shift buzz). It also gives you a **live dashboard** you can open
on a phone, tablet or second screen.

This repo only hosts the installer downloads. The source code is private.

**Status:** beta 0.7.0. Expect rough edges, and please report anything odd.

## Requirements

- Windows 10 or 11 (64-bit)
- A DualSense or DualSense Edge controller (USB or Bluetooth)
- You don't need to install Python. Everything is included in the installer.

## Install

1. Go to the [Releases page](../../releases) and download **DashCommander-Setup-0.7.0-beta.exe**.
2. Run it. You don't need admin rights.
3. **Windows SmartScreen warning is expected.** The installer isn't code-signed yet, so Windows may
   show "Windows protected your PC". Click **More info**, then **Run anyway**.
4. Follow the setup wizard. Dash Commander opens a welcome page when it's done and then lives in
   the system tray (check the `^` overflow).

See [TESTING.md](TESTING.md) for a quick test checklist.
