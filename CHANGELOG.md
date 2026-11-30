# Changelog

All notable changes to Dash Commander are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Versioning & releases

One naming scheme for everything. The version lives in one place: `__version__` in
`dashcommander/__init__.py`.

| Thing | Scheme | Example |
|---|---|---|
| App version (`__version__`) | `MAJOR.MINOR.PATCH-beta` | `0.7.1-beta` |
| Git tag | `vMAJOR.MINOR.PATCH-beta` | `v0.7.1-beta` |
| Release title (both repos) | `Dash Commander vX.Y.Z-beta`, plus ` (latest beta)` on the newest and ` (superseded)` on all older ones | `Dash Commander v0.7.1-beta (latest beta)` |
| Installer file | `DashCommander-Setup-X.Y.Z-beta.exe` | `DashCommander-Setup-0.7.1-beta.exe` |
| In-app title (pages, tray, PWA, exe/installer info) | `Dash Commander vX.Y.Z-beta` | `Dash Commander v0.7.1-beta` |
| Changelog heading | `## [vX.Y.Z-beta] - YYYY-MM-DD` | `## [v0.7.1-beta] - 2026-11-29` |

How to bump:
1. **Every update push bumps PATCH** (0.7.1 → 0.7.2). Bump MINOR for a bigger feature set (0.7.x →
   0.8.0) and reset PATCH; MAJOR stays 0 until 1.0.
2. Change `__version__`, the README title and TESTING.md installer name, and add a
   `## [vX.Y.Z-beta]` section here (move items out of *Unreleased*) with a compare link at the bottom.
3. Commit, push to `main`, and wait for a green build. Then tag `vX.Y.Z-beta` and push the tag.
4. CI checks that the tag matches `__version__`, builds `DashCommander-Setup-X.Y.Z-beta.exe`, and
   publishes it on both repos. The release notes come from this changelog section. The new release
   is titled `(latest beta)` and all older ones are retitled `(superseded)`. Copy this file to the
   public releases repo.
5. `tests/test_version_and_fh5.py` fails if the versions disagree or if a stale or typed version
   string is left in code.

Note: `v0.7.0-beta.2` is the one tag outside this scheme (it predates it). It is kept as is; the app
inside it reports `0.7.0-beta`, and its installer is named `DashCommander-Setup-0.7.0-beta.exe`.

## [Unreleased]

## [v0.7.6-beta] - 2026-11-30

### Added
- **DualSense / DualSense Edge → virtual Xbox 360 controller translation** (ViGEmBus), for games that
  don't read the DualSense, such as the **Microsoft Store / Xbox app version of Forza**. Windows is
  inconsistent about which games see a DualSense natively; this makes those games work out of the box.
  - Report-driven: each DualSense input report (USB 0x01, Bluetooth 0x31, and the Bluetooth "simple"
    0x01 report) is parsed and sent to the virtual pad straight away, on its own input thread.
  - Mapping: Cross/Circle/Square/Triangle → A/B/X/Y, L1/R1 → LB/RB, L2/R2 → analog LT/RT, sticks
    1:1 with Y flipped for Xbox (no added deadzone, the game applies its own), stick clicks, D-pad,
    Options → Start, Create and touchpad click → Back, PS → Guide.
  - **Rumble forwarding:** the game's Xbox rumble (ViGEm notification) goes to the DualSense motors
    through the single output writer, in the same report as the trigger effects, so the two never
    fight. The motor bits are only set while translation is active; in direct mode games keep their
    own DualSense rumble.
  - **Modes:** Auto (default) creates the virtual controller only while a game that needs it is running
    (installed under WindowsApps / XboxGames). Steam Forza and other native-DualSense or unknown games
    stay direct, so they don't get double input. Also On / Off, plus per-game overrides keyed by exe
    name (`xinput_mode`, `xinput_overrides`). Tray → **Xbox controller** submenu; Diagnostics has a
    live **Xbox controller** section and a new check.
  - **Driver:** the installer bundles the official signed **ViGEmBus 1.22.0** setup (SHA-256 pinned
    and Authenticode-checked in CI) and installs it silently only when it's missing (one admin
    prompt, new "Controller" task). If the driver is missing or too old, the tray and Diagnostics say
    so and offer a one-click **Install driver** (admin). Uninstalling leaves the driver installed on
    purpose: it's a shared driver that DS4Windows, DSX and others use.
  - **Client:** our own `ctypes` bindings to ViGEmClient.dll, which CI builds from the MIT source at a
    pinned commit. We don't use the vgamepad package, because its setup.py runs the driver installer
    during `pip install`.
  - **Hiding the real DualSense:** this isn't possible without another driver (HidHide). Dash Commander
    detects HidHide and explains how to use it with the triggers still working. That's why Auto
    translates only for games known to ignore the DualSense.
  - **Conflicts:** a tray warning when DS4Windows, DSX, DualSenseY, reWASD or Steam is running while the
    virtual controller is on, since they create virtual controllers too.
- CI: an optional end-to-end smoke test installs the bundled driver on the build machine, sends mapped
  DualSense reports through a virtual pad, reads them back with XInput and checks that rumble comes
  back (`tools/vigem_smoke.py`).

### Notes
- ViGEmBus and ViGEmClient are archived upstream. They're used for the beta only and **will be
  replaced before the Steam release** (docs/ROADMAP.md, THIRD_PARTY_LICENSES.md).
- Not yet tested with a real DualSense on the Store version of FH5. Please follow TESTING.md 5c.

## [v0.7.5-beta] - 2026-11-29

### Fixed
- **Assetto Corsa crashed on track load while Dash Commander was running** (Steam AC, reported by a
  tester).
  - Root cause: the AC/ACC plugin opened the game's shared memory with
    `mmap.mmap(-1, size, "Local\acpmf_physics")` (and `acpmf_static`). On Windows that call
    *creates* the named map if it doesn't exist yet. Dash Commander polls on every Windows PC, so the
    maps usually existed before AC started, with Dash Commander's sizes (800 / 820 bytes) and default
    security. When AC loaded a track it got those smaller, already-existing maps and crashed writing
    past their end.
  - Confirmed by the tester's AC crash log (AC 1.16.4 x64, lotus_evora_gx). The crash stack is
    `acs!SharedMemoryWriter::writeStatic (sharedmemorywriter.cpp:240)` ←
    `SharedMemoryWriter::update (sharedmemorywriter.cpp:435)` ← `Game::update`. AC overran
    `acpmf_static`, which Dash Commander had already created at only 820 bytes.
  - Fix: the game's maps are never created or pre-sized, and `acpmf_graphics` is never touched. They
    are opened read-only and only if they already exist
    (`OpenFileMappingW(FILE_MAP_READ)` + `MapViewOfFile`, new `dashcommander/winshm.py`). The plugin
    does nothing until the game process (acs.exe for AC, AC2-Win64-Shipping.exe for ACC) has been
    running for 5 s.
  - If the maps aren't there yet, it retries every 2 s. It releases them as soon as the game exits, so
    a restarted game starts clean.
  - It reads only the documented SPageFilePhysics / SPageFileStatic fields it uses (first 220 / 416
    bytes, pack 4), never past the real end of a map. Read errors are caught inside the plugin, which
    lets go and retries.
- Audit of the other polling and shared-memory adapters: none of them touch shared memory (Project
  CARS 2 / AMS2 and rFactor 2 / LMU are still placeholders). A test now fails the build if any code
  creates a shared-memory map (`mmap.mmap(` / `CreateFileMapping`).

### Added
- Plugin API: `SharedMemoryReader` and `GameProcessWatch` (open-existing-only shared memory and a
  game-process check) for future shared-memory plugins.

The Assetto Corsa / ACC plugin is still **experimental**: it has not been tested with the real games
yet. Please report how it behaves.

## [v0.7.4-beta] - 2026-11-29

### Changed
- **Shift click replaces the gear-change thump.** At every gear change (up or down), the triggers give
  one short, crisp click instead of a 90 ms push.
  - Full-travel resistance spikes for 60 ms (default), then both triggers release completely for
    25 ms. After that, the normal gas, progressive brake and ABS effects come straight back.
  - The spike-then-release edge makes it a click. The redline buzz is a continuous vibration from
    mid-travel, so the two feel clearly different.
  - Only real gear changes count: forward gear to a different forward gear, up or down. Neutral
    flicker is ignored (3 → N → 4 clicks once, 3 → N → 3 not at all). Going through reverse doesn't
    click. At most one click per 120 ms.
  - New settings:
    - **Shift click** on/off;
    - **strength**, 1-8 (default 8);
    - **length**, 30-150 ms (default 60);
    - **which triggers**: both (default), gas (R2) only or brake (L2) only.
  - Presets:
    - Default: 8 / 60 ms;
    - Light: 5 / 50 ms;
    - Feedback only: 8 / 60 ms;
    - Sim (heavy): 8 / 70 ms.
  - Old settings are migrated. On/off and strength carry over, and the old 90 ms default becomes the
    new 60 ms click; other custom lengths are kept (clamped to 30-150 ms). Saved user presets with the
    old keys are converted when applied.
- The welcome page's trigger demo starts with two shift clicks.

### Added
- **Shift click** in the trigger test (Diagnostics page and tray): one click per second on the chosen
  triggers until you turn it off. The strength comes from the resistance slider.

## [v0.7.3-beta] - 2026-11-29

For testers whose Diagnostics are all green but who still get no game data. Also a new trigger test
and a progressive brake.

### Fixed
- **Phones couldn't reach the dashboard on a fresh install.** The second screen now defaults to on: the
  dashboard is served on the network and the remote controls stay read-only until a device is paired.
  Settings saved by 0.7.2 with the old "off" default are switched on once.
- **The Data Out IP showed 127.0.0.1 at startup** because the network IP wasn't detected yet. It is now
  detected before it's logged or shown. Until the full adapter check finishes, a quick
  default-route lookup is used instead of 127.0.0.1.
- **Forza install detection said "unknown (running from )"** when Windows hid the game's path. The
  path is now read with QueryFullProcessImageNameW. Steam libraries (libraryfolders.vdf) are also
  checked for a Forza folder. If neither works, it says "Steam or other (path hidden; forzahorizon6
  running)".

### Changed
- **Progressive brake (L2).** The brake now uses the DualSense multi-position feedback mode, with a
  separate strength for each of the 9 trigger zones. Resistance rises the deeper you press: light at
  the top and stiff near the bottom, like a real brake pedal.
  - New **Brake progression** setting, 0-10, default 6. 0 gives the same resistance over the whole
    travel; higher values give a softer top and a firmer bottom, up to brake stiffness + 3 (max 8) in
    the last zone. Brake stiffness still sets the overall feel.
  - ABS works as before. While the tyres lock, the ABS pulse takes over L2, and the progressive
    resistance is back on the next update.
  - Presets: Default 6, Light 4, Sim (heavy) 9 (brake stiffness 6, since the progression adds the
    bottom firmness).
- **Trigger test: on/off toggle instead of the 3-second test** (Diagnostics page and tray →
  **Trigger test**).
  - Pick the effect to feel: gas resistance, brake resistance (progressive), ABS pulse, traction-loss
    buzz, shift/redline vibration, or All (cycles every 2.5 s).
  - Resistance and vibration strength sliders on the Diagnostics page. No game data needed, and it
    works even with adaptive triggers switched off.
  - Stays on until you turn it off. Turns itself off when real driving data starts or the app exits.
  - The welcome page's 6-second demo is still there.

### Added
- **Tray: "Last game packet: never / Ns ago from IP:port (port, bytes)"**, updated live in the tray
  tooltip (every 2 s) and the menu. You can see whether anything arrives while you drive.
- **Diagnostics: next steps when the self-test passes but the game sends nothing:**
  - restart the game after turning Data Out on;
  - drive in free roam;
  - try port 20777 (also listened on);
  - check Resource Monitor → Network for forzahorizon*.exe sending UDP;
  - modded or non-clean installs may not send Data Out.

## [v0.7.2-beta] - 2026-11-29

Fixes for "telemetry never arrives" (FH6 tester report) and the crash dialog on exit.

### Fixed
- **Crash dialog when closing the app.** Tray → Exit stopped the app, then a second stop request hit the
  already-closed event loop ("RuntimeError: Event loop is closed" in a PyInstaller "Unhandled
  exception" box). Stopping is now safe to repeat.
- Errors are never lost any more. Logging starts first. Any crash is written to `dashcommander.log`
  and to `crash-YYYYMMDD-HHMMSS.txt` in the settings folder, and a short message names the error and
  the files instead of a raw traceback. If the settings folder can't be written, the temp folder is used.
- Startup problems no longer stop the app:
  - UDP 5607 in use or reserved: a clear message on the welcome page, in Diagnostics and in the log.
  - Dashboard port 3002 busy or reserved by Windows (Hyper-V/WSL ranges): the next free port is used
    and shown.
  - mDNS (UDP 5353) unavailable, controller driver failing to load, no tray, or a read-only settings
    folder: logged, and the app keeps running.
- On Windows the UDP port is opened exclusively. If another app already holds it, even only on
  127.0.0.1, the bind now fails with a message, instead of silently receiving nothing while the
  other app gets the game's packets.
- CI: release notes are read from the `## [vX.Y.Z-beta]` changelog heading, and the build fails if
  that section is missing.
- The "allow phones on your network" firewall question no longer appears when the installer's firewall
  rule is already there. Tests can no longer open a blocking dialog, and CI stops the test step after
  15 minutes instead of hanging.

### Changed
- **Listens on all network interfaces (0.0.0.0) by default.** Saved settings that still had the old
  127.0.0.1 default are moved over. The game can now send to this PC's network IP, which also works
  when an Xbox app / Game Pass install can't reach 127.0.0.1, or when the game runs on another device.
- **One Data Out IP everywhere.** The welcome page, Diagnostics, the tray tooltip and menu ("Data Out
  IP: x.x.x.x  Port: 5607", click to copy), README and TESTING.md show this PC's main network IPv4.
  127.0.0.1 is mentioned only as a fallback.
  - The IP is picked from the default-route adapter, skipping Hyper-V, WSL, VPN, VirtualBox and
    similar virtual adapters.
  - It is refreshed every 30 s.
- The trigger demo now runs even while stale game data is around (it overrides game-driven effects
  while it runs).

### Added
- **Diagnostics** (tray menu and welcome page). Step-by-step checks with pass/fail and plain-language
  fixes:
  - the Data Out IP to enter;
  - UDP port bound;
  - game packets in the last 10 s, with size and source;
  - a self-test packet to 127.0.0.1 and to the LAN IP;
  - the Windows Firewall rules;
  - Xbox / Game Pass Forza package detection (Steam vs. Store), with the exact `CheckNetIsolation
    LoopbackExempt -a -n=<package>` command, a Copy button and an "Allow (admin)" button;
  - DualSense found (USB/BT) or blocked;
  - conflicting apps;
  - **Test triggers (3 s, no game needed)**: strong L2 resistance plus R2 vibration.
  The results are included in the debug log.
- The installer adds inbound Windows Firewall allow rules for DashCommander.exe, UDP 5607 and TCP 3002
  (private and public; one admin prompt, optional task) and removes them on uninstall.
- The log records the first UDP packet on each port (size and source) and every unrecognised packet
  size once.

## [v0.7.1-beta] - 2026-11-29

### Added
- Forza Horizon 5 car names from a user-provided community list (ManteoMax's FH5 spreadsheet, supplied
  by Roman): 894 FH5 car IDs are now in the bundled car list. Before this, about 85% of FH5 cars were
  named by inference from FH4/Motorsport IDs; now every car in the list has a name.
  The licence of this list has **not** been verified. Check it before a commercial release (see
  THIRD_PARTY_LICENSES.md).
- `tools/build_cardb.py --merge-fh5 <csv>` to refresh the FH5 table from a new export of the sheet.
- CHANGELOG.md, and a test that keeps the app, installer and changelog versions in step.

### Changed
- Where the sheet and the permissively licensed FM/FH4 lists describe the same car, the sheet's FH5
  naming is used (e.g. "1995 Nissan NISMO GT-R LM" instead of "1995 Nissan GTRLM").
- Where the sheet gives one ID to two different cars, or its ID clearly points at a different car
  than the FM/FH4 lists (a few blocks of shifted IDs in the sheet), the FM/FH4 name is kept.
- Names you set with "name this car" still take priority over every bundled list.
- The version now comes from one place, `dashcommander/__init__.py`. Page titles and headers (home,
  dashboard, second-screen page), the PWA name, the tray tooltip and menu, the exe's file version, the
  installer's version info and window title, and the GitHub release titles and notes all read it.
  Before this, some of them still showed 0.7.0.
- CI checks that a pushed tag matches the app version, and uses this changelog section as the release
  notes.
- One naming scheme for tags, release titles, installer names, in-app titles and changelog headings
  (see *Versioning & releases* above). Older releases were retitled to match.

## [v0.7.0-beta.2] - 2026-11-29

Tester polish build for the first FH5 + DualSense test. Released as tag `v0.7.0-beta.2`; the app and
installer still say 0.7.0-beta (`DashCommander-Setup-0.7.0-beta.exe`).

### Added
- First-run page: a "Which game are you playing?" picker (FH5 first, remembered; also in the tray under
  **Game**), step-by-step FH5 Data Out instructions (Settings › HUD and Gameplay › Data Out On,
  127.0.0.1, port 5607), and clear "waiting for game data" / "controller not found" status with hints
  for USB, Bluetooth, Steam Input, DS4Windows, reWASD and HidHide.
- One-click debug log: tray → **Save debug log for feedback (to Desktop)**, and **Copy / Save debug
  log** on the welcome page. It includes version, settings (pairing tokens removed), controllers,
  packet rate and recent errors.
- **Import car list file…** on the welcome page. **Update car list** also accepts a file path or
  `file://` URL.
- TESTING.md: a plain-language checklist for testers.
- reWASD and HidHide are detected as apps that may hold the controller.

### Fixed
- Launching a second copy no longer wipes the running copy's log; the previous run's log is kept as
  `dashcommander.prev.log`.
- A controller that can't be opened is logged once instead of every 2 seconds. A controller that keeps
  failing is closed properly.
- Damaged or out-of-range settings are repaired on load. An unreadable `settings.json` is kept as
  `settings.json.bad` and defaults are used.
- The chosen Horizon game is shown even before a car is detected.
- Names from "name this car" survive a change of game choice.
- Tests read and write files as UTF-8, so they pass on Windows.

## [v0.7.0-beta] - 2026-11-29

### Added
- First beta: Forza telemetry driving DualSense / DualSense Edge adaptive triggers, tray app,
  phone/tablet second screen (PWA) with QR code, `dashcommander.local` discovery and pairing,
  car-name database, plugin-based game adapters and JSON dashboard layouts.
- Windows installer (Inno Setup), built and tested in GitHub Actions on every push. Tag builds are
  published as prereleases.
- Dashboard edit mode on an 8×16 grid, with move, resize, swap and size presets.
- Model S-style dashboard look and the purple/pink logo.

### Fixed
- Dashboard layout shrink bug (the "shrink fix").
- CI runs the tests in UTF-8 mode on Windows.

[Unreleased]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.6-beta...HEAD
[v0.7.6-beta]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.5-beta...v0.7.6-beta
[v0.7.5-beta]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.4-beta...v0.7.5-beta
[v0.7.4-beta]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.3-beta...v0.7.4-beta
[v0.7.3-beta]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.2-beta...v0.7.3-beta
[v0.7.2-beta]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.1-beta...v0.7.2-beta
[v0.7.1-beta]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.0-beta.2...v0.7.1-beta
[v0.7.0-beta.2]: https://github.com/DaIslandGames/dash-commander/compare/v0.7.0-beta...v0.7.0-beta.2
[v0.7.0-beta]: https://github.com/DaIslandGames/dash-commander/releases/tag/v0.7.0-beta
