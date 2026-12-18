# Testing Dash Commander v0.8.7-beta: checklist

Thanks for testing! This takes about 15 minutes. You need: the Windows PC with **Forza Horizon 5**,
a **DualSense** or **DualSense Edge** controller, and (optional) a phone or tablet on the same Wi-Fi.

Tick each box as you go. If anything goes wrong, skip to **"Something went wrong"** at the bottom.

## 1. Install
- [ ] Run **DashCommander-Setup-0.8.7-beta.exe**.
      If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**. (The beta isn't
      signed yet, so this is expected.)
- [ ] Leave **Start with Windows** and **Allow Dash Commander through Windows Firewall** ticked and
      finish the installer. Windows asks for permission once for the firewall: click **Yes**.
- [ ] The installer is driver-free: it should **not** show a ViGEmBus driver option or ask for a driver
      admin prompt. The optional ViGEmBus driver (only for Microsoft Store / Xbox app games, see 5c) is
      installed by you from the official release page if you need it.
- [ ] A **license** page opens first. Enter your key in the form ``DC-XXXX-XXXX-XXXX-XXXX``.
      If you need a key, ask the developer on [Discord](https://discord.gg/JAGbraKUnX).
      A typo is rejected and the app stays locked until a valid key is entered. Each key works on
      2 PCs. After a valid key, the app can keep running offline for about 7 days.
- [ ] After a valid key, the **setup wizard** opens (you can skip it; tray → **Setup wizard…**
      reopens it). Dash Commander is now in the system tray (bottom right, click the **^** arrow
      if you can't see the purple icon).

## 2. Pick your game
- [ ] On the Welcome page, under **Which game are you playing?**, click **Forza Horizon 5**.
      (You can also change it later: right-click the tray icon → **Game**.) It's remembered.

## 3. Connect the controller
- [ ] Plug the DualSense in with a USB-C cable, **or** pair it over Bluetooth in Windows settings.
- [ ] The Welcome page should say the controller is connected (green).
      If it says **controller not found**, follow the hint on the page. The common fixes are:
      * USB: use a data cable (some cables only charge) and try another port.
      * Bluetooth: in Windows Bluetooth settings the controller should say "Connected", not just
        "Paired". If it doesn't, remove it and pair it again (hold **Create + PS** until it flashes).
      * Close **DS4Windows**, **reWASD**, or turn off Steam Input for Forza. These apps can lock the
        controller so Dash Commander can't use it.

## 4. Turn on Data Out in Forza Horizon (5 or 6)
- [ ] Find this PC's **Data Out IP**: it's on the Welcome page (with a **copy** button), and in the
      tray menu as **Data Out IP: 192.168.x.x  Port: 5607**.
- [ ] Start the game, open **Settings → HUD and Gameplay**, scroll to the bottom and set:
      * **Data Out**: **On**
      * **Data Out IP Address**: the **Data Out IP** from above (for example `192.168.1.144`)
      * **Data Out IP Port**: **5607**
      (If that IP doesn't work and the game is on this PC, try `127.0.0.1` instead.)
- [ ] Get into a car and drive. The Welcome page's **waiting for game data** should turn green
      within a few seconds.

## 5. Feel the triggers
- [ ] Press **Test triggers** on the Welcome page. You should feel each effect.
- [ ] Tray → **Trigger test** (or the Diagnostics page): pick one effect (gas, brake, ABS, traction
      buzz, shift buzz, shift click, or All). It stays on until you pick **Off**, so you can take your time. The
      Diagnostics page has strength sliders. Press the brake slowly: it should get stiffer the deeper
      you go.
- [ ] Drive: the gas (R2) should get stiffer, the brake (L2) should get firm and buzz under hard
      braking (ABS), and R2 should rumble when the wheels spin and near the rev limit.
- [ ] Shift gears (up and down): both triggers should give one short, crisp **click** per gear change.
      It should feel nothing like the longer rev-limit buzz. Tell us if it's too weak, too strong or
      too long (Settings: Shift click strength / length).
- [ ] Try tray → **Adaptive triggers enabled**: turn it off, then on again. Off should make both triggers normal again.

## 5b. Assetto Corsa / ACC (optional, experimental)
- [ ] With Dash Commander running, start Assetto Corsa (or ACC) and go into a race. The game must
      **not** crash on track load. Older betas could crash it here.
- [ ] Drive. About 5 seconds after the track loads, the dash and the triggers should start working.
      This plugin is experimental: tell us what works and what doesn't.

## 5c. Microsoft Store / Xbox app Forza with a DualSense (new in 0.7.6)
Only if you have the **Store / Xbox app (Game Pass)** version of Forza Horizon 5 (or another Store game).
- [ ] Start the game with the DualSense connected. Within a few seconds the tray should show
      **Xbox controller: on (player 1)** and you may hear the Windows "device connected" sound.
- [ ] The game should now **recognise the controller**: menus respond, Xbox button prompts, driving works.
- [ ] Open **Diagnostics** (tray) → **Run diagnostics**. The **Xbox controller translation** line should
      say the driver is installed and the virtual controller is connected and receiving input. The
      **Xbox controller** section shows the same, live.
- [ ] Check every control: sticks, L2/R2 (analog), L1/R1, Cross/Circle/Square/Triangle, D-pad,
      Options (pause menu), Create / touchpad click (Back/View), stick clicks, PS (Guide / Game Bar).
- [ ] **Rumble:** crash into something. The DualSense should rumble, and the adaptive triggers should
      still work at the same time.
- [ ] **Double input?** If one press does two things (the game sees both controllers), report it, then
      Diagnostics → Xbox controller → set this game to **Always off**.
- [ ] Close the game. The tray goes back to **Xbox controller: auto (idle)** within a few seconds.
- [ ] If Diagnostics says the driver is missing (only matters for Store / Xbox app games): click
      **Get ViGEmBus 1.22.0 (official release page)**, install it yourself, then click **Recheck** and
      restart the game. Tell us if that failed.
- [ ] **Steam** Forza: nothing changes. The tray should say **auto (idle)** while it runs (Steam Forza
      reads the DualSense itself).

## 5d. Shortcut, double input and conflicting apps (new in 0.8.0)

**PS + Create shortcut** (needs the ViGEmBus driver)
- [ ] In a game, hold **PS + Create** for 2 seconds. The lightbar flashes green (Xbox controller on) or
      amber (off), the controller pulses, and a tray message says which. Do it again: it switches back.
- [ ] Holding the combo must not open the Xbox Game Bar or the game's Back/View menu. Let go after 1 s:
      nothing happens at all.
- [ ] Restart the game: the last choice is remembered (unless *Remember shortcut choice per game* is off
      in tray → Xbox controller).
- [ ] Without the driver installed: the lightbar flashes red and the tray says to install the driver.

**Double-input question**
- [ ] With **Steam** Forza running, set tray → Xbox controller → **On**. Within a few seconds a window
      asks "Double input detected in Forza Horizon … - turn translation off for this game?". Try **Yes**
      (it turns off for that game) and, another time, **No** (it never asks again for that game).
- [ ] Tell us if it ever asks when nothing was doubled (false alarm).

**Conflicting apps window**
- [ ] Start DSX or DS4Windows, then start Dash Commander. Within a few seconds **one** window should list
      it, with why it conflicts.
- [ ] **Close it** closes the app normally. If it stays open, **Force close** appears and asks first.
- [ ] Run the app as administrator and try again. The window should say so and offer **Close as
      administrator**.
- [ ] **Don't ask again for DSX**: restart Dash Commander. No window for DSX.
- [ ] Start a game with a conflicting app running: the window appears again (unless ignored).

## 5e. Beta settings stats (new in 0.8.0)
- [ ] First start of the new build: after a few seconds a **"Help tune the trigger feel?"** Yes/No window
      lists exactly what would be sent. Pick either. It should not ask again on the next start.
- [ ] Settings page → **Help tune the triggers**: the switch matches your answer. *What exactly is sent?*
      shows the same text. Server should say *configured* (or *not configured* in a local build).
- [ ] With sharing on, drive for a few minutes, then **View what's shared**: your tester ID, your
      settings snapshot and the rows waiting to be sent. Time only grows while you're driving (not in
      menus, paused or parked).
- [ ] Change a trigger setting, drive again: a `setting_changes` row appears in *View what's shared*.
- [ ] Drive 10+ minutes, then stop for 5 minutes (or exit): the page asks **How did the triggers feel?**
      (1–5, *Not now*, *Don't ask again*). It asks at most once a day.
- [ ] Turn sharing off: *waiting to send* drops to 0. **Delete my shared data** says it was deleted.
- [ ] Tray → **Beta settings stats** has the same switch, *View what's shared…* and *Delete my shared data…*.

## 5f. Crash reports
If Dash Commander closes unexpectedly, the next start should show **"Dash Commander closed unexpectedly"**
with **Copy report**, **Open folder**, **Send report** and **Dismiss**. You can also open the same
kind of report any time: tray → **Report a problem…**. Nothing is sent unless you click **Send report**.
- [ ] If you have a crash (or after **Report a problem…**): **"Dash Commander closed unexpectedly"**
      (or **"Report a problem"**) opens with those four actions.
- [ ] **Copy report** → paste into Notepad: starts with `**Dash Commander crash report**`, shows the
      version, Windows version, controller and connection, translation state, game, features, the
      traceback and log lines. Your user name, PC name, IPs (`<lan-ip>`) and serials must **not** appear.
- [ ] **Open folder** opens `%APPDATA%\DashCommander\crashes`.
- [ ] **Send report** with beta stats **off**: it asks "Send just this one?"; Yes sends it, and beta stats
      stay off. With beta stats **on** it sends straight away.
- [ ] **Dismiss**, restart: no window.
- [ ] Tray → **Report a problem…** opens the same window titled "Report a problem" with the log and a
      settings summary.
- [ ] You can paste a copied report into Discord **#bug-reports**.
## 5g. ABS pulse, traction grain and shift light

You need a DualSense and either **Forza Horizon 4, 5 or 6** with Data Out on, or **Assetto Corsa**
(shared memory). Settings are on the welcome / dashboard settings page; each of these has an on/off
switch and a 0–100 % strength slider (defaults: ABS 60 %, traction 50 %, shift light on).

**ABS pulse (brake / L2)**
- [ ] Brake hard enough to lock a wheel (or use a car/tyre combo that ABS-locks easily). L2 should
      keep its weighted pedal feel and *pulse* quickly (~20-30 Hz) while the tyres are locked.
- [ ] The pulse must stop the moment the tyres grip again — no lingering buzz after the lock-up.
- [ ] Turn **ABS pulse** off: L2 is a progressive brake only, even when a wheel locks. Set strength
      to 0 %: same. Turn it back on and try 30 % vs 100 %: the pulse should be obviously milder / stronger.

**Traction-loss grain (throttle / R2)**
- [ ] Floor it in a low gear (or cut traction control) so the driven wheels spin. R2 should feel
      slightly looser than the normal gas resistance, with a light grainy vibration that gets
      stronger the more the wheels spin — not the old hard chatter.
- [ ] Ease off until the wheels just barely hold: the grain should fade smoothly, without flickering
      on and off at the threshold.
- [ ] Turn **Traction-loss feedback** off, or drop strength to 0 %: only the normal gas resistance.

**Shift light (lightbar)**
- [ ] While you drive, the lightbar should move green → amber → red as RPM rises, and *flash red*
      right at redline (~97 % of max RPM).
- [ ] Hold **PS + Create** for 2 s (Xbox controller shortcut). The confirmation flash (green / amber
      / red) wins for a moment, then the shift light comes back at the current RPM colour — it must
      **not** stick on blue afterwards.
- [ ] Turn **Shift light** off: the lightbar goes back to the default blue and stays there (aside
      from confirmation flashes).

**Priority and games**
- [ ] A gear change during ABS or wheelspin still gives the crisp shift click on both triggers, then
      the ABS / traction effect returns immediately.
- [ ] Trigger test (Diagnostics) is still a toggle: it stays on until you turn it off.
- [ ] If you have Assetto Corsa: the same three effects should work (ABS also when the game's own
      ABS light is on). The game must not crash on track load (we only open shared memory, never create it).
- [ ] Please note how 60 % ABS and 50 % traction feel, and whether you'd raise or lower them.

## 5h. Setup wizard, updates, panic and presets

**Setup wizard**
- [ ] First launch (after a valid license key), or tray → **Setup wizard…**, opens the setup wizard,
      not just the old four-step welcome card. You can skip it; after Skip or Finish it should not
      auto-open again, but the tray item still reopens it.
- [ ] Controller step: with a DualSense (or Edge) on USB or Bluetooth, it should show the model and
      connection. Unplug and it should notice within a couple of seconds (the page polls).
- [ ] Games step: installed FH4 / FH5 / FH6 (Steam and/or Microsoft Store / Xbox app) and Assetto
      Corsa / ACC should be listed if they are actually installed. Please note any miss.
- [ ] Data Out step: it should show this PC's LAN IP and port **5607**, and for a Store / Xbox app
      game it should mention the loopback vs LAN-IP note. Set Data Out in the game to that IP and
      port; the "waiting for packets…" step should turn green when telemetry arrives.
- [ ] Translation, conflict scan, beta-stats consent (same wording as before, still off unless you
      say yes) and the dash QR / URL should all be present and accurate.

**Auto-updater**
- [ ] Tray → **Check for updates…** opens the update window and talks to the public releases repo.
      If you are already on the newest build it should say so. If a newer tag exists, you should
      see the notes and the four buttons.
- [ ] **View release page** opens the GitHub *release page* (a `/releases/tag/…` URL), not a direct
      download of the exe.
- [ ] If the release has a SHA-256 (SHA256SUMS.txt or a SHA-256 line in the notes), **Update now**
      is enabled. Clicking it should download, verify, run the installer silently, then relaunch
      Dash Commander. If there is no checksum, Update now stays disabled / refuses to install.
- [ ] **Skip this version** and **Remind later** should stop the tray notice as described. Turning
      **Check for updates automatically** off in the tray or settings should stop background checks.
      Going offline should not crash the app (the window can say it couldn't reach the repo).
- [ ] Dash Commander must not install an update unless you click **Update now**.

**Panic**
- [ ] Default hotkey **Ctrl+Alt+P** (with the app in the tray, even if another window is focused)
      instantly kills both trigger effects and rumble, flashes the lightbar red, and shows a tray
      toast "Triggers off". Press it again: effects come back, toast "Triggers restored".
- [ ] Hold **PS + Options** for about 1 second: same toggle. It must **not** fire the PS + Create
      Xbox-shortcut, and holding PS + Create must not fire panic.
- [ ] While panic is on, abs pulse, traction grain, progressive brake, gas resistance and the
      gear-change click must all stay off (no resistance at all). Turning panic off restores them.
- [ ] Rebind the hotkey on the settings page (it must include Ctrl, Alt or Shift). The new combo
      should work; the old one should not.

**Export / import presets**
- [ ] Settings page or tray → **Export / import presets…**. Export current (and export all) saves a
      `.dcpreset` file. Open it: JSON with a schema version, app version and trigger settings — no
      tester id, install id, email or IP.
- [ ] **Copy as text**, paste in Notepad (or Discord). **Import from clipboard** (or import the
      file) should show a preview of what would change, and nothing should change until you
      confirm. After apply, the sliders should match the file.
- [ ] Importing a named pack should not overwrite the built-in Default / Light / etc. names.

## 5i. Beta license keys (0.8.2)
- [ ] First launch (with no key saved) opens the **license** page, even before the setup wizard.
      Enter a valid ``DC-XXXX-XXXX-XXXX-XXXX`` key: it should be accepted, then continue to the
      setup wizard (or Settings if you already finished setup). Tray → **License…** reopens it.
- [ ] A typo or made-up key is rejected and the app stays locked (triggers have no resistance).
- [ ] After a valid key: unplug the network and restart. Dash Commander should still run (7-day
      signed offline token). Tray → **Check for updates…** works whether or not a key is present.
- [ ] If your key is revoked: the next online check shows a lock screen with the Discord invite
      https://discord.gg/JAGbraKUnX. Updates still work from that screen.
- [ ] **Update keeps license.** After a valid key is accepted, install a newer build over the top
      (tray → **Check for updates…** → **Update now**, or run the new Setup exe). After relaunch,
      you must still be licensed — no license page, triggers still work, the same key is shown
      under **License…**. You must not have to enter the key again, and it must not count as a
      second PC. Unplug the network before or right after the update: the 7-day offline token
      should still unlock the app. Uninstalling should ask whether to delete settings (default
      No); picking No (or a silent / update uninstall) must leave ``%APPDATA%\DashCommander``
      and the license in place.

## 6. Dashboard on your phone (optional)
- [ ] Right-click the tray icon → **Second screen → Show on another device (QR code)…**.
- [ ] Scan the QR code with your phone camera and open the link. If Windows asks about the firewall,
      click **Allow** (Private networks).
- [ ] The dash should show speed, gear and RPM live while you drive.
- [ ] Check the car name at the top. If it shows **"Car #1234"** or the wrong name, tap
      **name this car** / **rename** and type the right name. Please note which car it was. (The FH5 list is new,
      so a few names may be wrong.)
      The phone asks for a **6-digit pairing code** the first time you change something from it. The code
      is shown on the QR-code page on the PC, and in the tray menu under **Second screen → Pairing code**.

## 7. Exit
- [ ] Right-click the tray icon → **Exit (resets triggers)**. The triggers should go back to normal.

---

## What to report
Please post in Discord **#bug-reports** (invite: https://discord.gg/JAGbraKUnX). Include:
1. **The debug log.** Right-click the tray icon → **Save debug log for feedback (to Desktop)**. This
   saves `DashCommander-debug-….txt` on your Desktop; attach that file. (Or on the Welcome page:
   *Help & feedback* → **Copy debug log** and paste it into the post.)
   It contains your settings, controller info and recent errors. It has no passwords or personal files.
   If the app crashed, also **Copy report** from the crash window (or tray → **Report a problem…**).
2. **The Dash Commander version**, the **game**, and **what you were doing** when something went wrong
   (menu, driving, which car, USB or Bluetooth).
3. **How the triggers felt**: too strong, too weak, or just right? Gas, brake, wheelspin buzz, and rev-limit buzz.
4. **Car names** that were missing or wrong.
5. A **photo or screenshot** if something looks broken.

## Something went wrong
* **Nothing happens / no tray icon:** run *Dash Commander* from the Start menu again. It opens the
  Welcome page if it's already running.
* **Still "waiting for game data":** check the three Data Out settings above (the Data Out IP and
  5607 exactly), and make sure you're actually driving, not in a menu. Then open **Diagnostics**
  (tray menu or Welcome page) and press **Run diagnostics**: it tests each step and tells you what to
  fix. Save the debug log afterwards, it includes the results.
* **Diagnostics all green but still no game data:** the tray shows **Last game packet: never / Ns ago
  from IP:port**, live. If it stays at "never" while you drive, the game isn't sending. Restart the game
  after turning Data Out on, drive in free roam, try port **20777**, and check Resource Monitor
  (Win+R → `resmon` → Network) for forzahorizon*.exe sending UDP. Diagnostics lists these steps too.
* **Triggers do nothing at all:** Diagnostics → **Trigger test**: pick **Brake resistance** and
  turn it **ON**. L2 should get stiff, and stay stiff until you turn it off. If not, Steam Input or
  DS4Windows is holding the controller.
* **Controller found but triggers do nothing:** check *Adaptive triggers enabled* in the tray menu,
  try USB instead of Bluetooth, and close Steam/DS4Windows.
* In every case, **save the debug log first** (see above) before restarting, so we can see what happened.
* **Asked for a license key / locked:** you need a key (form ``DC-XXXX-XXXX-XXXX-XXXX``). Ask the
  developer on Discord. After a valid key, the app should stay licensed across updates — you should
  not have to enter it again. Checking for updates still works from the lock screen.
* **Dash Commander crashed:** start it again and use **Copy report** in the "closed unexpectedly" window
  (or tray → **Report a problem…**), then paste it into Discord **#bug-reports**.
