# Changelog

All notable changes to Dash Commander are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Versioning & releases

One naming scheme for everything. The version lives in one place in the app (`__version__`).

| Thing | Scheme | Example |
|---|---|---|
| App version (`__version__`) | `MAJOR.MINOR.PATCH-beta` | `0.7.1-beta` |
| Git tag | `vMAJOR.MINOR.PATCH-beta` | `v0.7.1-beta` |
| Release title | `Dash Commander vX.Y.Z-beta`, plus ` (latest beta)` on the newest and ` (superseded)` on all older ones | `Dash Commander v0.7.1-beta (latest beta)` |
| Installer file | `DashCommander-Setup-X.Y.Z-beta.exe` | `DashCommander-Setup-0.7.1-beta.exe` |
| In-app title (pages, tray, PWA, exe/installer info) | `Dash Commander vX.Y.Z-beta` | `Dash Commander v0.7.1-beta` |
| Changelog heading | `## [vX.Y.Z-beta] - YYYY-MM-DD` | `## [v0.7.1-beta] - 2026-11-29` |

The newest published release is titled **(latest beta)**; older published releases say **(superseded)**. The installer is named `DashCommander-Setup-X.Y.Z-beta.exe`. Docs in this repo are updated when a release is published.

Note: `v0.7.0-beta.2` is the one tag outside this scheme (it predates it). It is kept as is; the app
inside it reports `0.7.0-beta`, and its installer is named `DashCommander-Setup-0.7.0-beta.exe`.

## [Unreleased]

## [v0.8.7-beta] - 2026-12-18

Hotfix for the trigger feel bugs found after v0.8.6-beta.

- **Brake stiffness** 1-8 now sets the pedal's overall force: the curve tops out at the stiffness setting. **Brake progression** only shapes the curve (softer initial bite, steeper ramp into a firm wall over the last ~20 %). Before, high progression made stiffness 2/3/4, 5/6 and 7/8 feel the same.
- **Gas stiffness** 1-8 now scales the whole throttle ramp, so each step feels different. In Full dynamic the resistance also follows the stiffness setting instead of squeezing 1-8 together.
- **Gas free travel** always stays free. The throttle start zone used to paint resistance over the free-travel zones when Start zone resistance was above 0; the start zone now begins after free travel.
- **Shift cue under partial throttle**: the cue is now felt from 10 % of R2 travel (was 40 %), and between pulses R2 returns to the normal throttle resistance instead of going limp. Test Triggers and the slider preview do the same. The knock and pulse cadence are unchanged.
- **Shift-point timing**: fast low-gear pulls (about 1500 rpm/s and up) keep the shift-point slider value; only slow high-gear pulls move the cue later, toward 95.5 %. The climb-rate estimate no longer starts from 0 after an upshift.
- **Update window** checks the running version after the installer starts and shows "Updated to vX.Y.Z! You can close this window." Release notes now render headings, bold text and bullets instead of raw Markdown.
- **Settings**: Auto Select and the Select Game dropdown are the same height, and the bottom setup buttons have even spacing.

## [v0.8.6-beta] - 2026-12-17

A big tester update: the shift-point buzz learns each car's real rev limiter and gets a distinct feel, the installer no longer bundles the ViGEmBus driver, and first-run setup and Settings are cleaner.

**Shift-point buzz** now uses each car's real rev limiter instead of the top of the tach, so it works on cars whose limiter is below EngineMaxRpm. It has a new, distinct feel: a short knock when you reach the shift point, then a tight high-pitch pulse, so it is easier to tell apart from ABS and wheelspin. On slow high-gear pulls the cue waits until you are closer to the limiter (around 95-96 %) instead of buzzing several seconds early. Two consistent limiter bounces now lock in a car's limiter.

The **installer is driver-free**: ViGEmBus is optional and only needed for Microsoft Store / Xbox app / Game Pass games. The **first-run setup wizard** is simpler, and **Settings** has a compact layout. Xbox translation no longer attaches a virtual Xbox controller for Store background apps while a native-DualSense Steam game (like FH6) is running.

### Added
- License-tied beta release channel. Each license key has a `release_channel`
  (`stable` by default, `beta` opt-in) in Supabase. Stable licenses keep the current update check
  but skip early `vX.Y.Z-beta.N` builds; beta licenses are offered the newest build by version,
  stable or early beta. The app caches the channel from license activation/check (missing or
  unknown = `stable`, also while offline) and shows a small `BETA` badge only on the beta channel
  or when running a `-beta.N` build. Tagging `vX.Y.Z-beta.N` publishes a GitHub Pre-release that is
  never marked Latest and does not retitle or replace the public releases; `vX.Y.Z` tags publish as
  Latest stable; existing `vX.Y.Z-beta` tags publish exactly as before.
  - The database change is additive (a `release_channel` column, default `stable`); setup and the
    commands to mint beta-channel codes or move a key between channels are in the Supabase README.
  - Cut an early build: set `__version__` to e.g. `0.8.6-beta.1`, add `## [v0.8.6-beta.1]` to this file,
    merge, then tag `v0.8.6-beta.1` and push the tag.

- **Anonymous learned shift / limiter stats (opt-in).** If **Share anonymous stats** is on, learned car limiter and two-speed EV shift RPMs are shared anonymously (car, game, RPMs, app version; no personal info) to build a community limiter database. **Delete my shared data** removes them too.
- **Draft EULA** (Redline Foundry, marked as draft). The installer publisher is now Redline Foundry.

### Changed
- **Driver-free installer, optional ViGEmBus (DSX-style).** The installer no longer bundles or runs the
  ViGEmBus driver setup, and has no driver task or admin prompt for it. Upgrades remove the leftover
  driver setup that older versions copied to the `drivers` folder (an installed driver is never touched).
  Xbox controller translation still uses ViGEmBus when it's already installed (ViGEmClient.dll is still
  included). When it's missing or too old, the tray, Diagnostics and setup wizard explain that the driver
  is optional (only Microsoft Store / Xbox app / Game Pass games need it; Steam games use Steam Input),
  link to the official [ViGEmBus 1.22.0 release](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0)
  and offer **Recheck**.

- **Setup wizard polish:** no Settings / Skip buttons, license auto-advance, two-button data sharing choice, a Steam tip instead of a list of apps to close, a required controller step with a live input test and trigger demo, a supported games list, the ViGEmBus step only when needed, combined Data Out + live packet test, and a single QR code.
- **Settings page:** removed the beta tune-triggers card; balanced compact 3-column layout, collapsible trigger sections, **Test triggers** moved into Triggers, leading ? icons, and Auto Select plus a manual game dropdown.
- **Shift-point cue feel:** a 50 ms knock on R2 when you cross the shift point, followed by a pulsed ~100 Hz cadence instead of a flat buzz.
- **Shift timing on slow high-gear pulls:** smoothed RPM climb rate holds the cue back to about 0.4 s before the limiter, capped at 95.5 %. Fast low-gear pulls keep your slider setting.

### Fixed
- **Shift-point buzz now uses each car's real rev limiter, not EngineMaxRpm.** Forza's EngineMaxRpm
  is the top of the tach; on many cars the limiter is lower (2023 Audi R8 V10 GT: 10000 vs ~9250,
  92.5 %), so a 95 % shift point was never reached and R2 never buzzed. The buzz now arms at
  "shift point x limiter". Limiters are learned while you drive (full-throttle plateau / bounce at
  the limiter, two consistent bounces, accepted down to 70 % of max) and saved to
  car_limiters.json next to settings.json, keyed by car + EngineMaxRpm so engine swaps are learned
  separately. A set of measured FH6 limiters ships as defaults (your learned values override them).
  Until a car's limiter is known, the buzz arms at 90 % of max (99-100 % still means "at the
  limiter").
- **Electric cars:** single-speed EVs never get a shift buzz. Two-speed EVs (Taycan / e-tron GT)
  learn where gear 1 tops out from real 1 -> 2 upshifts and buzz only in gear 1, never in top gear.

- **Limiter learning is faster:** two consistent limiter bounces lock in the car's limiter (was three), and the first real bounce arms all slider settings.
- **Ghost Xbox controller connect/disconnect popups:** Xbox translation ignores Windows Store background apps and does not auto-attach the virtual pad while a native-DualSense Steam game is running, unless you set that game to On.
- **Settings and tray:** Settings IP readout, trigger layout, 60 FPS setup input, demo, and tray exit fixes.

## [v0.8.5-beta] - 2026-12-04

A tester-focused update: the shift-point buzz, game rumble, brake feel, button presses, and focus during a race.

The **shift-point buzz** (a vibration on R2 near the rev limit) now follows the slider. **99% or 100% means "at the limiter."** If a car never reaches the top of the rev counter, the buzz still starts when the needle pins, and it stays on through limiter bounce.

If a buzz always starts at the **same RPM** and the slider or buzz strength does nothing (around 7,500–7,600 on the 2020 GR Supra), that is Forza Horizon 5's **own controller vibration**, forwarded through Xbox translation — not the R2 effect. On Diagnostics, untick **Forward game rumble** or set its strength to 0, or turn off Vibration in FH5's settings, then test the R2 buzz again.

**Brake progression** has a wider, smoother range at any base stiffness. Every setting has a hover / tap tooltip. Short button taps and the first press after the pad connects now register. The **PS button no longer maps to Xbox Guide** unless you opt in (Guide opens Game Bar and feels like alt-tab). Auto prompt windows wait until you leave the game, so they don't steal focus mid-race.

### Added
- **Forward game rumble can be muted or scaled** (Diagnostics, next to the Xbox controller options). When Xbox translation is on, Forza Horizon 5 often vibrates the virtual pad at its own shift / redline point (a fixed RPM; on the 2020 GR Supra testers felt it around 7,500-7,600). That motor buzz is the game's rumble, not the R2 shift-point effect, so the shift-point slider and buzz strength cannot change it. Untick Forward game rumble, turn the strength to 0, or turn off Vibration in FH5's settings, then test the R2 buzz again. Default is still on at 100 %.
- **Xbox translation no longer maps PS to Guide or the touchpad to Back, unless you opt in.** Guide is the Xbox button and opens Xbox Game Bar (it looks like alt-tab). A touchpad click used to be Back; together with Options (Start) that is a Start+Back chord some overlays treat as Guide, and a thumb pressing Options can graze the touchpad. Options still maps to Start, Create to Back. Tick the boxes on Diagnostics if a game needs Guide or touchpad-as-Back. The PS + Create shortcut is unchanged.
- **Auto prompt windows wait until the game is not in the foreground.** Update, conflicts, license, crash and double-input windows no longer pop over a race and steal focus. They open when you leave the game. If a window must be created while a game has focus, it is asked not to activate (SW_SHOWNOACTIVATE) and is not focused. A browser is not opened as a fallback in that case.

- **Hover / tap tooltips on every setting.** Each control on the Settings page, the dashboard
  Controls drawer, Diagnostics, the setup wizard (license key, data sharing, conflicting apps) and
  the layout editor now has a small **?** next to it. Hover the row with a mouse, or **tap the ?**
  on a phone, tablet or second screen (it stays open until you tap elsewhere or press Esc; keyboard
  users can Tab to it). Each tip says what the setting does, its range and units, and a tip. A test
  fails if a new setting ships without one.
- **Moving the shift-point buzz or gear-change click sliders plays a one-second preview** on the
  controller, so you can feel strength changes without driving to the rev limiter.

### Changed
- Xbox translation: PS does not send Xbox Guide unless "Map PS to Xbox Guide" is on (Diagnostics). Touchpad click does not send Back unless "Map touchpad click to Back" is on. Defaults are off so a racer keeps focus.
- **Brake progression has a much wider feel and works with any base stiffness.** Progression 10 now
  starts at the lightest touch (1) and reaches the strongest resistance (8) on a full press, whatever
  the base stiffness; progression 0 is still a flat pedal at the base stiffness, and the default (5
  base, 6 progression) starts softer than before (zones 2-2-2-3-3-4-5-6-7 instead of 3-3-3-3-4-4-5-6-7).
  Before, the light and heavy ends were both scaled off the base stiffness (a low base left almost no
  range and high progression ended at only base+3), so progression above the base looked flat and
  stair-stepped and a full press rarely reached maximum. Throttle settings are untouched.
- **The shift point slider now reads in percent** (70% to 100% of max RPM, was 0.70 to 1.00), and
  **99% or 100% means "at the rev limiter"**. Forza's limiter bounces a hair under the car's
  maximum RPM, so those settings arm at 98.5% instead of waiting for a number the car never
  reaches. The buzz also stays on through limiter bounce (it releases 2 points lower) instead of
  stuttering.
- **The lightbar shift light no longer flashes before your shift point.** It used to flash red at
  97% regardless of the slider; it now flashes at 97% or your shift point, whichever is later, and
  the amber to red blend ends there. Defaults look the same as before.
- Setting labels say which effect they control: **Shift-point buzz (R2, near the rev limit)** is
  separate from **Gear-change click (every shift)**.

### Fixed
- **Shift-point buzz at 99 % or 100 % now fires on FH5 cars whose limiter sits below EngineMaxRpm.** 0.8.4 waited for rpm / max to reach the slider (a 99 % setting never buzzed if the car limited at 97 %). The current build already treated 99/100 % as "at the limiter" at 98.5 %; it now also arms a hair under this car's observed peak once the needle has pinned at high throttle, and it still holds through limiter bounce. Old 0.8.2–0.8.4 settings files keep their fraction (0.97 stays 97 %, not 0.97 % or 100 %), and a percentage (97) is converted instead of being clamped to 1.0. The first-run wizard does not rewrite trigger settings on upgrade.
- **Xbox translation: short taps and the first press after the pad connects now register.** Games poll XInput about once a frame, but a DualSense tap can be pressed and released between two polls, so the first press did nothing and the second worked. Every digital button is now held on the virtual pad for at least 40 ms, a neutral report is sent when the pad is plugged (so the first real press isn't also the first update the game sees), leftover HID reports are drained at connect, and output writes wait for an in-flight input read so a trigger-effect write can't drop the next button press.
- **Pressing Options should no longer alt-tab you out of a race through Dash Commander.** The DualSense Options button was already mapped to Xbox Start (not Guide) on USB and Bluetooth; Guide (PS) and touchpad-as-Back, plus auto prompt windows, could still steal focus. Guide and touchpad mapping are now off by default, and auto prompts are deferred while the game is in the foreground.
- Forza Horizon packets reported as 323 bytes, and parked-car packets of an unexpected length, are now
  read at the Horizon offset instead of possibly the Motorsport one. Forza Horizon 5 and 6 (and 4)
  are parsed identically: same 324-byte layout, same fields and ranges.
- **"Test triggers" ignored your settings.** The demo played fixed shift click and shift buzz
  strengths, so changing the shift buzz strength (or click strength / length / triggers) seemed to
  do nothing. It now plays your values.
- A shift point typed as a percentage (for example `99` in a hand-edited settings file or a shared
  preset) was clamped to 100% and the buzz never started; it is now read as 99%.
- The Diagnostics shift-buzz test and the real buzz now share one code path, so they can't drift.

## [v0.8.4-beta] - 2026-12-04

Layout orientation and a larger dash grid, a fix for custom layouts created on a second screen,
throttle start-zone sliders, and a single first-run setup wizard. Weekly releases are now on
Fridays.

### Added
- **First-run setup is one window.** The existing step-by-step setup wizard now starts with the
  beta license key, then data sharing (settings stats and crash-report explanation, both off
  unless you opt in), then conflicting apps (the same list and actions as the conflicts window;
  skipped automatically when none are running), then the usual controller / games / Data Out /
  packets / Xbox translation / dash steps, and ends with an update check. Back/Next and
  "Step X of N"; the key step cannot be skipped. Existing installs that already have a key and
  have answered data-sharing consent are not shown the wizard again after an update. Later
  prompts (conflicts at game start, updates, crash reports) queue one at a time and never
  overlap. Controller, game and Data Out setup remains available from the tray.
- Tray **Second screen → Open dash preview…** opens the local dash (and the layout editor) in an
  app window. **Open dash in browser (this PC as a second screen)** is the explicit browser path
  for using a browser on this PC as a second screen. Phones and tablets still open the LAN dash
  in their own browser.
- **Layout orientation.** When creating a custom dash layout you pick Portrait or Landscape; the editor
  grid and preview follow that choice. Every profile has an orientation marker (`portrait`,
  `landscape`, or `both` for built-ins that still adapt to the device). The marker shows as a small
  badge in the profile list on the dash and in the editor. Existing layouts without the field get a
  sensible default (from the grid, or `both` if they already have a landscape arrangement); nothing
  is dropped, and settings / layout JSON import still works.
- **Throttle start zone.** Two new trigger tunables: start-zone length (default 15 % of travel) and
  start-zone resistance (percent of max trigger strength). On **Sim (heavy)** the first 15 % of
  throttle travel uses a light 10 % tick, then blends smoothly into the rest of the heavy curve so
  there is no sudden wall. **Default**, **Light** and **Feedback only** leave start-zone resistance
  at 0, so their existing free first travel is unchanged. Already-saved Sim-like setups pick up
  15 % / 10 % on upgrade; Default-like setups keep a free start.

### Changed
- **Local UI opens in standalone app windows**, not the default browser: settings, setup wizard,
  license, updates, conflicting apps, crash reports, diagnostics, the second-screen QR page,
  the local dash preview, and "View what's shared". If that kind of window is already open, it
  is focused instead of opening a second one. The browser is used only for the LAN dash on
  another device, the explicit "Open dash in browser" tray item, true external links (GitHub
  release page, Discord), or when the app window cannot start (the reason is logged).
- **Larger short axis on the dash grid.** Portrait is now 10×16 (was 8×16); landscape is 16×10
  (was 16×8). Existing layouts load in place: widgets are not shifted or clipped, and the two new
  cells are just extra room.

### Fixed
- **Remind me later** on the update prompt now closes the window immediately (and, as the last
  step of the setup wizard, finishes the wizard). The existing snooze interval is still
  recorded, so the prompt does not reappear right away. (The API already saved the reminder;
  the page never called ``window.close()`` after a successful response.)
- First-run data sharing is a themed wizard step, the same style as the other steps, instead of
  a native Windows MessageBox that looked different and could stack on top of the other windows.
- **Custom layouts created on a second screen (phone / Surface / any LAN browser) no longer vanish.**
  If the device was not paired, hitting Done used to write only to that browser's local storage,
  close the editor as if the layout was saved, then reload from the PC — which never had it — and
  fall back to Default. All the work was lost. The editor now saves only to the PC, shows a visible
  Saved / Unsaved / Saving… / Save failed status, keeps an unsaved draft on the device if a save
  fails, and asks you to pair (with the 6-digit code) instead of silently dropping the layout.
  After a successful save the profile is in `%APPDATA%\DashCommander\layouts\`, shows up on every
  screen, and is still there after a restart.

## [v0.8.3-beta] - 2026-12-02

License activation survives updates, and a failed license check no longer locks a valid tester.

### Added
- TESTING.md check **Update keeps license**: after an upgrade, a previously activated key should still unlock the app (including when the network is unavailable and a signed offline token is still in its grace period).

### Changed

### Fixed
- **License check during or after an update.** ``check_license`` can return ``invalid`` for a rate
  limit, a blip, or a missing activation row. The app now falls back to a still-valid signed token
  (~7-day offline grace) instead of locking a tester who already activated. Definite answers
  (``valid``, ``revoked``, ``limit_reached``) are still honoured immediately.
- **Silent uninstall / auto-update no longer offers to delete settings.** Inno runs the previous
  uninstaller silently on a ``/SILENT`` upgrade. The data-dir prompt is skipped when
  ``UninstallSilent`` is set, so ``%APPDATA%\DashCommander`` (license key, token, machine id,
  settings, layouts) is never wiped by an update. A manual uninstall still asks, with the default
  **No**.

## [v0.8.2-beta] - 2026-12-02

Beta license keys so early tester builds can be issued and revoked.

### Added
- **Beta license keys.** Testers enter a key of the form ``DC-XXXX-XXXX-XXXX-XXXX`` on first launch
  (and from the tray: **License…**, also offered in the setup wizard flow). The server stores only a
  SHA-256 hash of the key, a label, a revoked flag and a max-activation count (default 2). Activations
  record a hash of a machine id (never the raw id), first/last seen and the app version. Activating or checking a key returns valid, revoked, limit reached or invalid, plus a signed token with a ~7-day offline grace period. Checks are rate-limited. A revoked or expired license shows a lock screen with the Discord invite
  https://discord.gg/JAGbraKUnX. The auto-updater still works while unlicensed. Adaptive triggers
  stay off until a valid license is in place. A future Steam ownership check is planned.

### Changed

### Fixed

## [v0.8.1-beta] - 2026-12-02

Trigger feedback (ABS pulse, traction grain, shift light), crash reports, a first-run setup wizard,
an auto-updater, a panic hotkey, and preset export/import.

### Added
- **ABS pulse on the brake (L2):** when the brake is pressed and any wheel is locking, a fast
  (~20-30 Hz) trigger pulse is layered on the existing progressive brake resistance. It uses the
  DualSense vibration mode with the same per-zone strengths as the weighted pedal (the firmware
  allows only one effect mode per trigger). Lockup is taken from Forza Data Out tire slip / combined
  slip, or wheel rotation speed vs car speed, and from Assetto Corsa ``wheelSlip`` plus the physics
  ``abs`` flag. The pulse stops the instant slip recovers (no hysteresis).
- **Traction-loss grain on the throttle (R2):** when driven wheels spin (slip above the threshold and
  throttle above ~10 %), steady gas resistance is reduced and a light grainy vibration, proportional
  to slip, takes its place. Hysteresis (off at 70 % of the enter threshold) stops it flickering at the
  edge. Front-wheel-drive cars only look at the front tyres, and so on.
- **Lightbar shift light:** ``CurrentEngineRpm / EngineMaxRpm`` is mapped green → amber → red, and
  the bar flashes at redline (default ≥ 97 %). Confirmation flashes (PS + Create, translation
  on/off) take priority, then the shift light returns.
- Each of the three effects has an on/off toggle and a **0–100 % strength slider** in the settings UI
  and in per-car / built-in presets. Defaults: ABS on at 60 %, traction on at 50 %, shift light on at
  100 %. Existing 1–8 strength values are migrated (untouched defaults become the new ones; other
  values scale). These settings are included in the opt-in beta settings snapshot.
- **Crash reports.** Every crash now leaves a scrubbed report in `<data folder>\crashes\`
  (`crash-YYYYMMDD-HHMMSS.txt` + `.json`): app version, Windows version, Python/frozen, controller model
  and connection, translation-layer state, game and plugins, enabled features, last 200 log lines and the
  full traceback. User name/home path → `%USERPROFILE%`, PC name → `<pc>`, private IPs → `<lan-ip>`, other
  IPs → `<ip>`, MACs, serials, device instance IDs and emails removed.
  - Next start after a crash: **"Dash Commander closed unexpectedly"** window with **Copy report**
    (paste-ready for #bug-reports), **Open folder**, **Send report** (straight away if beta stats are on,
    otherwise a one-time "send just this one" consent that doesn't turn stats on) and **Dismiss**.
  - Tray → **Report a problem…** builds the same report on demand (latest log + settings summary).
  - Sent crash reports are insert-only, size-capped, and rate-limited per install; **Delete my shared data** removes them too.
- **First-run setup wizard** (also **Setup wizard…** in the tray). Walks through controller
  detection (DualSense / Edge, USB or Bluetooth), installed supported games (Steam and Microsoft
  Store / Xbox app for FH4/5/6 and Assetto Corsa / ACC), the PC's LAN IP and the exact Data Out
  settings for the game (IP = that LAN address, port 5607; Store games mention the loopback /
  LAN-IP note), a live "waiting for packets…" check that turns green when Data Out arrives,
  translation-layer status, the conflict scan, the optional beta-stats consent step (same wording
  and default-off as before), and the dash QR / URL for a phone. The wizard is skippable and is
  remembered as completed (`first_run_done`).
- **Auto-updater.** On startup and every 12 hours, Dash Commander checks the public releases repo (including prereleases) and compares release tags using SemVer (so a `-beta` build is older than the same numbers without it). If a newer build is out, a
  tray notice opens a small window with the release notes and **Update now**, **View release page**
  (the GitHub release *page* only), **Skip this version**, and **Remind later**. Update now
  downloads the installer to a temp folder, verifies its SHA-256 against a published
  `SHA256SUMS.txt` asset (or a `SHA-256:` line in the notes), then runs Inno Setup `/SILENT` and
  relaunches. There is no checksum → the installer is not run. The check is on by default and can
  be turned off in settings / the tray. Dash Commander never installs without a click. Offline is a
  soft failure (no crash, no retry storm).
- **Panic hotkey.** Default **Ctrl+Alt+P** (rebindable; must include a modifier) and a controller
  combo (hold **PS + Options** for 1 second — does not conflict with **PS + Create**) instantly set
  both triggers to zero resistance, stop rumble, flash the lightbar red, and show a tray toast
  "Triggers off". Press again to restore. Panic takes priority over every effect, including the
  gear-change click.
- **Settings export / import.** Export the current preset, or all presets, to a `.dcpreset` JSON
  file (schema version, app version, effect settings, optional car/game tags). No name, email,
  install id, IP or other PII. Import validates the file, migrates older schemas / 1–8 strength
  values, and shows a preview diff before applying. **Copy as text** is for pasting in Discord;
  you can also import from the clipboard. When beta settings stats are on, sessions are tagged
  with `preset_fingerprint` — a 16-hex hash of the preset contents — so testers who imported the
  same shared pack aggregate together (the live fingerprint stays sticky while your settings still
  match what you imported).

### Fixed
- After a PS + Create (or translation) confirmation flash, the lightbar returns to the shift-light
  colour — or default blue if the shift light is off — instead of always snapping back to blue.

### Changed
- Crash files moved from the data folder (`crash-*.txt`) into its `crashes\` subfolder, and console
  mode no longer writes a second report for the same runtime crash.

### Notes
- The DualSense can only run one trigger effect mode at a time, so the ABS pulse *is* the progressive
  brake shape in vibration mode, not a second effect mixed with feedback. The gear-change shift click
  still wins on both triggers for its short duration. The trigger test remains a toggle.
- Assetto Corsa shared memory is still opened read-only and never created. The physics read now
  includes the ``abs`` flag (offset 252); older, smaller maps still attach.

## [v0.8.0-beta] - 2026-11-30

A bigger feature release: a startup conflict scan, a PS + Create shortcut for the Xbox controller,
double-input detection, and opt-in anonymous beta settings stats.

### Added
- **Startup conflict scan.** When Dash Commander starts, and again when a game starts (game data begins
  or the Xbox-controller scanner sees a game), it looks for programs that fight over the DualSense:
  DSX, DS4Windows, reWASD, DualSenseY, Forza Helper, Steam (Steam Input) and HidHide's settings window.
  Anything it finds is listed in **one** window (a small Edge app window, or a browser tab if Edge is
  missing) that says why each one conflicts. Each item has **Close it** and **Don't ask again for
  <app>**; the window also has **Close all**, **Ignore (this time)** and **Scan again**. Also in
  tray → **Conflicting apps**.
  - Nothing is closed without consent. **Close it** first asks the app to close normally (WM_CLOSE to
    its windows, the same as Exit). If it's still running, the window offers **Force close**, which
    only runs after you confirm it.
  - Apps running as administrator: Windows doesn't let a normal app close them. The window explains
    this and offers **Close as administrator** (one Windows prompt; force only if you also confirm).
  - **Close all** never closes Steam (that would close your Steam games too) or HidHide's settings
    window, and skips anything marked "Don't ask again".
  - The new setting **Automatically close conflicting apps** is off by default (tray → Conflicting apps,
    or in the window). When on, apps are only asked to close normally: never force-closed, never Steam,
    never anything marked "Don't ask again". Whatever doesn't close is still listed in the window.
  - Settings: `conflicts_auto_close` (default false), `conflicts_never_ask` (list of app ids). The
    existing `notify_conflicts` turns the scan window off entirely.
- **PS + Create shortcut:** hold both for 2 s to switch the Xbox-controller translation on or off for
  the running game.
  - Confirmation: a lightbar flash (green = on, amber = off) plus a short rumble pulse, and a tray
    message. If the ViGEmBus driver is missing, the lightbar flashes red and the tray points to
    **Install driver**. Without a running game, or with Xbox controller mode Off, it flashes amber and
    explains why.
  - New setting **Remember shortcut choice per game** (default on) saves the choice as that game's
    per-game override; off = this session only. Another new setting turns the shortcut off (default
    on). Both are in tray → Xbox controller.
  - While the combo is held (until both buttons are released), Guide and Back are kept off the virtual
    pad. A hold given up before 2 s sends nothing.
  - DualSense input is now read whenever the shortcut is enabled (not only while translating).
  - A per-game **Off** now also applies in global **On** mode (Off stays the master switch).
- **Double-input detection:** while translation is active, Dash Commander asks once per game session
  (tray message + small window) *"Double input detected in <game> - turn translation off for this
  game?"*. **Yes** = per-game override Off; **No** = don't ask again for that game
  (`xinput_double_input_never`). Signals, chosen for few false alarms:
  - The running game reads the DualSense natively (non-Store Forza) and translation was forced on.
  - Another XInput controller is connected besides ours **and** an app that makes virtual pads (Steam,
    DSX, DS4Windows, reWASD, DualSenseY) is running.
  - Not implemented: detecting that the game itself writes DualSense output reports. Windows gives no
    user-mode way to see another process's HID output writes, and the DualSense has no readable
    "current output state". Documented in README.
- **Beta settings stats (opt-in, anonymous).** So Roman can see which trigger settings testers drive
  with and like compared with the default. **Off by default**: a one-time Yes/No prompt (full plain-language
  list of what's sent), plus a switch on the settings page (**Help tune the triggers**) and in tray →
  **Beta settings stats**. Details in `PRIVACY.md`.
  - Sends only: random tester ID, app version, game, car class/PI, a canonical snapshot of every trigger
    setting + its hash, built-in preset name (own preset names are not sent), seconds driven per exact
    settings combination (only while game data is flowing and the car is moving), session count,
    settings-change events (from → to, time on the old settings) and an optional 1–5 rating.
  - "How did it feel?" after sessions of 10+ minutes, at most once a day, *Not now* / *Don't ask again*.
  - **View what's shared** (local JSON preview of every queued row) and **Delete my shared data**
    (server-side delete by tester ID via `delete_my_data`, retried if offline; local queue cleared).
  - Rows queue in `beta_telemetry_queue.jsonl` (capped) and upload at session end, exit and every 15 min
    to Supabase's REST API with the public key; exponential backoff, never blocks the UI or crashes on
    network errors. No endpoint configured = local only, UI says "not configured".

### Known gaps
- **PS before Create can leak a brief Guide press.** Guide/Back are hidden only once both buttons are
  down; pressing PS noticeably before Create sends a short Guide press to the game (may open Game Bar).
  Press both together.
- **Double-input heuristic (a) skipped:** "the game writes its own DualSense output reports" can't be
  seen from user mode on Windows.
- After a shortcut flash the lightbar returns to default blue (the previous colour can't be read).
- **Untested on real hardware** (CI and tests use mocked HID / XInput / ViGEm): combo timing on a real
  DualSense; lightbar + rumble flash over USB and Bluetooth; Guide/Back suppression in game; XInput
  slot detection with Steam Input / DSX / DS4Windows; double-input false alarms on real setups
  (incl. Store FH5); the red driver-missing flash; closing real DSX / DS4Windows / elevated apps from
  the conflict window; beta stats upload from an installed build to the live Supabase project.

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

[Unreleased]: https://github.com/DaIslandGames/dash-commander-releases/releases
[v0.8.7-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.7-beta
[v0.8.6-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.6-beta
[v0.8.5-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.5-beta
[v0.8.4-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.4-beta
[v0.8.3-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.3-beta
[v0.8.2-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.2-beta
[v0.8.1-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.1-beta
[v0.8.0-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.8.0-beta
[v0.7.6-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.6-beta
[v0.7.5-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.5-beta
[v0.7.4-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.4-beta
[v0.7.3-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.3-beta
[v0.7.2-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.2-beta
[v0.7.1-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.1-beta
[v0.7.0-beta.2]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.0-beta.2
[v0.7.0-beta]: https://github.com/DaIslandGames/dash-commander-releases/releases/tag/v0.7.0-beta
