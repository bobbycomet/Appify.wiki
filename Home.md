<html><head></head><body><h1>Appify Migration Guide: v1.0.x → v2.0.0</h1>
<hr>
<h2>Overview</h2>
<p>Appify 2.0.0 is a major release built around intelligent browser detection and native Wayland/X11 support. Your config file is backwards-compatible, and Appify will migrate your data automatically on first launch — but installed PWAs created with v1.0 need to be <strong>reinstalled</strong> so their launch scripts are regenerated using the new detection system.</p>
<p><strong>What stays the same:</strong></p>
<ul>
<li>Your app list, URLs, kiosk flags, and extension records are all preserved</li>
<li>Config directory location is unchanged: <code>~/.pwa_manager/</code></li>
<li>Profile directories and all browser profile data (logins, cookies, extensions) are untouched</li>
<li>Dark mode, nice/ionice, and GPU settings carry over automatically</li>
</ul>
<p><strong>What requires a reinstall of each PWA:</strong></p>
<ul>
<li>Launch wrapper scripts (<code>.sh</code> files) must be regenerated — this is what the reinstall does</li>
<li>Browser detection is now smarter; the wrapper is built differently for native vs Flatpak vs Snap</li>
<li>Wayland/X11 flags are now injected dynamically; old scripts lack these flags</li>
<li>The default browser is now auto-detected from your system rather than always defaulting to <code>edge</code></li>
</ul>
<hr>
<h2>What's New in v2.0.0</h2>
<h3>1. Intelligent Browser Detection</h3>
<p>Appify now auto-detects every installed browser at startup, checking for native binaries, Flatpak packages, and Snap packages. The result is stored in config as <code>available_browsers</code> and the best default is selected automatically.</p>

  | v1.0 | v2.0
-- | -- | --
Browser command | Hard-coded cmd in config (e.g. brave-browser-stable) | detect_browser_installation() probes PATH, Flatpak, and Snap at runtime
Flatpak/Snap | Required manual flag in browser config | Installation type is detected, and launch command is built accordingly
Missing browser | Silently failed or used wrong binary | Install is blocked with a clear error message


<hr>
<h2>Troubleshooting</h2>
<h3>Browser and Installation Problems</h3>
<p><strong>Browser dropdown shows my browser as unavailable</strong>
Your browser may be installed under a different package name. Install the browser first, then click <strong>Rescan Browsers</strong> from the hamburger menu.</p>
<p><strong>App won't install: <code>Error: brave is not installed</code></strong>
Appify verifies the browser exists before installing. Install the browser, click <strong>Rescan Browsers</strong>, then reinstall the PWA.</p>
<p><strong>Default browser changed to the wrong one</strong>
Appify reads your system default on every startup. Change the system default via your distro's <strong>Settings → Default Apps</strong>, then restart Appify. Or select your preferred browser in the dropdown before installing each PWA.</p>
<p><strong>Browser won't update while Appified apps are open</strong>
Close all apps made with Appify and close the main browser instance before updating. If the browser still does not update:</p>
<ul>
<li><code>sudo apt update &amp;&amp; sudo apt upgrade</code> for native <code>.deb</code> installs</li>
<li>Check the Snap or Flatpak store if installed that way</li>
<li>For browsers installed as a <code>.deb</code> (like Edge), download the newest <code>.deb</code> and install it with your package manager or Gdebi</li>
</ul>
<hr>
<h3>Display and Session Problems</h3>
<p><strong>Wayland apps are blurry or incorrectly scaled</strong>
The wrapper script was generated before Wayland support was added. Use <strong>Regenerate All Wrappers</strong> (hamburger menu, available in v2.2.2+) to rewrite all launcher scripts for your current session. If you are on an older version, reinstall the affected apps individually.</p>
<p><strong>App opens on the wrong screen or at the wrong scale on a multi-monitor Wayland setup</strong>
Reinstall the app (or use <strong>Regenerate All Wrappers</strong>) while on Wayland — the wrapper needs to be generated from the correct session type to include the right Ozone flags.</p>
<p><strong>Screen tearing when playing video on X11 with Nvidia</strong>
This was fixed in v2.2.0. Reinstall the affected apps (or use <strong>Regenerate All Wrappers</strong>) to pick up <code>--use-gl=desktop --ignore-gpu-blocklist</code> for Chromium browsers. For Firefox, reinstalling regenerates <code>user.js</code> with WebRender enabled.</p>
<p><strong>Appify title bar says <code>UNKNOWN</code> for session type</strong>
Neither <code>WAYLAND_DISPLAY</code> nor <code>DISPLAY</code> environment variables are set in the process context Appify is running under. Try launching Appify from your application launcher rather than a terminal. If it is a terminal launch, ensure your session env vars are exported.</p>
<hr>
<h3>Gaming and Controller Problems</h3>
<p><strong>Gaming app has no gamepad input</strong>
Re-check the <strong>WebHID Gamepad</strong> checkbox before clicking Install. Appify applies three gamepad flags to the wrapper — if the checkbox was not checked at install time, those flags are absent. Reinstall with the checkbox enabled.</p>
<p><strong>Gamepad checkbox shows a warning dialog about WebHID portal</strong>
The <code>xdg-desktop-portal</code> daemon or your desktop environment's backend for it is not running. The warning is informational — you can still install, and the browser flags will be set — but the device-permission dialogue that lets the browser access your controller may not appear. To fix it, install the correct portal backend for your desktop and start the daemon:</p>
<pre><code>systemctl --user start xdg-desktop-portal
</code></pre>
<p>The specific backend package depends on your desktop environment (e.g. <code>xdg-desktop-portal-kde</code>, <code>xdg-desktop-portal-gnome</code>, <code>xdg-desktop-portal-hyprland</code>).</p>
<p><strong>Controller works in the browser normally, but not inside an Appified gaming PWA</strong>
The PWA profile is sandboxed. Make sure the Gamepad checkbox is enabled and reinstall. Also, confirm your xdg-desktop-portal stack is running (see above).</p>
<hr>
<h3>Stale Wrappers and Session Changes</h3>
<p><strong>I switched from X11 to Wayland (or vice versa) and my apps launch incorrectly</strong>
The launcher scripts embedded the old session type at install time. Use <strong>Regenerate All Wrappers</strong> from the hamburger menu (v2.2.2+). It rewrites every installed app's launcher and <code>.desktop</code> file for the current session in one action without touching any profile data. On older versions, reinstall each app individually.</p>
<p><strong>Desktop shortcut launches but browser says 'not found'</strong>
The wrapper script references a browser binary that has moved or been removed (common after switching from native to Flatpak). Use <strong>Regenerate All Wrappers</strong> or reinstall the affected app after clicking <strong>Rescan Browsers</strong>.</p>
<p><strong>App opens the wrong browser after I changed how it is installed (e.g. native → Flatpak)</strong>
Same cause as above. Click <strong>Rescan Browsers</strong>, then use <strong>Regenerate All Wrappers</strong> or reinstall the app.</p>
<hr>
<h3>Firefox-Specific Problems</h3>
<p><strong>userChrome.css stopped working after a Firefox update</strong>
This is expected behaviour; it is a Firefox limitation, not an Appify bug. Firefox's internal UI structure changes between updates and can break userChrome.css silently. Check the file against the current Firefox version, update it if needed, then reinstall the app in Appify to copy the updated file into the profile.</p>
<p><strong>userChrome.css is not being applied at all</strong>
Confirm that a file was selected in the <strong>Firefox Advanced Options</strong> frame before installing. The path is saved in <code>profile.json</code> as <code>"userchrome_css_source"</code> — if that field is missing or empty, no file was copied. Select the file and reinstall.</p>
<p><strong>Firefox profile launches but opens a blank page instead of the app URL</strong>
The <code>user.js</code> file in the profile may be missing or corrupted. Reinstall the app — Appify rewrites <code>user.js</code> on every install, which sets <code>browser.startup.homepage</code> to the correct URL.</p>
<p><strong>Firefox kiosk app exits immediately or shows an error window</strong>
On Wayland, Firefox kiosk mode requires <code>MOZ_ENABLE_WAYLAND=1</code> to be set. This is handled by the wrapper script — if the script is old, reinstall or use <strong>Regenerate All Wrappers</strong>.</p>
<hr>
<h3>Config and Data Problems</h3>
<p><strong>Custom app missing from the app list</strong>
Open <code>~/.pwa_manager/config.json</code> and search for your app name.</p>
<ul>
<li><strong>If found</strong> — the app is in config but not showing. Click <strong>Refresh</strong> in the UI.</li>
<li><strong>If not found</strong> — it was not saved to config. Recreate it via <strong>Install Custom</strong>. Your browser profile data is still at <code>~/.pwa_manager/profiles/&lt;slug&gt;/</code>, so cookies and logins will be preserved once you reinstall.</li>
</ul>
<p><strong><code>config.json</code> has an old <code>cmd</code> field for a browser</strong>
This is harmless. Appify ignores <code>cmd</code> and detects the browser binary at runtime. No manual editing needed.</p>
<p><strong>App categories are not showing in the Browse by Category panel</strong>
This requires v2.2.2 or later. If you are on an older version, update Appify. If you are on v2.2.2+, built-in app categories are backfilled automatically on first launch — click <strong>Refresh</strong> if the panel appears empty.</p>
<p>Custom apps you added yourself have no category assigned by default. To add one, open <code>~/.pwa_manager/config.json</code>, find the app's entry, and add a <code>"category"</code> field with one of the 11 category names.</p>
<hr>
<h3>Running Out of Socket Connections (X11)</h3>
<p>If you cannot launch anything and apps fail silently, you may have hit the X11 socket connection limit. This happens when many browser instances and Appified apps are open simultaneously. Run:</p>
<pre><code>lsof -U | awk '{print $1}' | sort | uniq -c | sort -nr | head -20
</code></pre>
<p>Output will look something like this:</p>
<pre><code>560 msedge
294 Discord
168 dbus-daem
 81 brave
 69 gamemoded
 36 pipewire
 23 dolphin
 22 xdg-deskt
</code></pre>
<p>If one process has an unusually large count, close its windows and tabs to free up connections. The fix is to close apps you are not using — Appified apps, browser tabs, and Electron apps all consume X11 socket connections.</p>
<hr>
<p><em>Appify Migration Guide — v1.0.x → v2.0.0, updated through v2.2.2</em>
<em>https://github.com/bobbycomet/Appify</em></p></body></html># Appify Migration Guide: v1.0.x → v2.0.0

---

## Overview

Appify 2.0.0 is a major release built around intelligent browser detection and native Wayland/X11 support. Your config file is backwards-compatible, and Appify will migrate your data automatically on first launch — but installed PWAs created with v1.0 need to be **reinstalled** so their launch scripts are regenerated using the new detection system.

**What stays the same:**
- Your app list, URLs, kiosk flags, and extension records are all preserved
- Config directory location is unchanged: `~/.pwa_manager/`
- Profile directories and all browser profile data (logins, cookies, extensions) are untouched
- Dark mode, nice/ionice, and GPU settings carry over automatically

**What requires a reinstall of each PWA:**
- Launch wrapper scripts (`.sh` files) must be regenerated — this is what the reinstall does
- Browser detection is now smarter; the wrapper is built differently for native vs Flatpak vs Snap
- Wayland/X11 flags are now injected dynamically; old scripts lack these flags
- The default browser is now auto-detected from your system rather than always defaulting to `Edge.`

---

## What's New in v2.0.0

### 1. Intelligent Browser Detection

Appify now auto-detects every installed browser at startup, checking for native binaries, Flatpak packages, and Snap packages. The result is stored in config as `available_browsers`, and the best default is selected automatically.

| | v1.0 | v2.0 |
|---|---|---|
| Browser command | Hard-coded `cmd` in config (e.g. `brave-browser-stable`) | `detect_browser_installation()` probes PATH, Flatpak, and Snap at runtime |
| Flatpak/Snap | Required manual flag in browser config | Installation type is detected and launch command is built accordingly |
| Missing browser | Silently failed or used wrong binary | Install is blocked with a clear error message |

---

### 2. Wayland & X11 Native Support

The launcher wrapper now detects your display server (Wayland or X11) and injects the correct flags for Chromium-based browsers automatically. Firefox receives separate handling for kiosk mode on each session type.

| | v1.0 | v2.0 |
|---|---|---|
| Chromium flags | `--ozone-platform-hint=auto` (guesses at runtime) | Wayland → `--ozone-platform=wayland` + `UseOzonePlatform` flags; X11 → GL flags for Nvidia |
| Firefox kiosk | Always forced `GDK_BACKEND=x11` | Only sets Wayland env vars when actually on Wayland |
| UI visibility | Session type not shown | Shown in title bar and System Info banner |

---

### 3. Default Browser Auto-Detection

v1.0 defaulted every new app to `edge`. v2.0 reads your system default browser via `xdg-settings`, `mimeapps.list`, or `gio mime` and uses that as the starting selection. You can still override it per-app.

---

### 4. Expanded Browser Support

| Browser | v1.0 | v2.0+ |
|---|---|---|
| Firefox | ✅ Native, Flatpak, Snap | ✅ Native, Flatpak, Snap |
| Microsoft Edge | ✅ Native, Flatpak, Snap | ✅ Native, Flatpak, Snap |
| Brave | ✅ Native, Flatpak | ✅ Native, Flatpak, Snap |
| Vivaldi | ✅ Native | ✅ Native, Flatpak, Snap |
| Google Chrome | ❌ Not supported | ✅ Native, Flatpak, Snap |
| Chromium | ❌ Not supported | ✅ Native, Flatpak, Snap |
| Opera | ✅ Partial | ✅ Native, Flatpak, Snap |
| Ungoogled Chromium | ❌ Not supported | ✅ Native only |

---

### 5. Enhanced WebHID / Gamepad Flags

Cloud gaming PWAs now receive three Chromium flags instead of one.

| v1.0 | v2.0+ |
|---|---|
| `--enable-features=WebHID --ozone-platform-hint=auto` | `--enable-features=WebHID --enable-gamepad-button-axis-events --disable-features=WebHidBlocklist` (+ dynamic display flags) |

---

### 6. New Config Fields

These fields are written to `~/.pwa_manager/config.json` automatically on first launch. You do not need to add them manually.

| Field | Example Value | Description |
|---|---|---|
| `session_type` | `"wayland"` | Detected display server: `wayland`, `x11`, or `unknown` |
| `available_browsers` | `{"edge": {...}, "firefox": {...}}` | Map of installed browsers detected at startup |
| `browser_type` | `"native"` (stored in `profile.json`) | Per-PWA install method: `native`, `flatpak`, or `snap` |

---

### 7. New UI Elements

- **System Info Banner** — shows Display Server, Browsers Found count, Default browser, and WebHID portal status at the top of the window
- **Title bar subtitle** — shows the detected session type (e.g. `Appify 2.0.0 • WAYLAND`)
- **Rescan Browsers** — hamburger menu option to re-detect browsers without restarting Appify
- **Restore Default Apps** — hamburger menu option to re-add any missing built-in app entries

---

## What's New in v2.2.x

These features were added after the initial v2.0 release. No migration is needed for any of them — they activate automatically when you update.

### Firefox userChrome.css Support (2.2.0)

A **Firefox Advanced Options** frame appears in the UI whenever Firefox is the selected browser. It contains a Browse button to select a `.css` file, a Clear button to remove the selection, and a label showing the currently chosen file.

When you install with a file selected, it is copied into `<profile>/chrome/userChrome.css` and the required Firefox preference is written to `user.js` automatically. The source path is saved in `profile.json`, so it persists across reinstalls.

> **This is an advanced and fragile feature.** userChrome.css edits depend on Firefox's internal UI structure, which changes between updates. A file that works today may silently break after a Firefox update. This is a Firefox limitation, not an Appify one. The feature is opt-in only — if you do not select a file, nothing changes.

### Nvidia X11 Screen Tearing Fix (2.2.0)

Chromium-based PWAs on X11 now receive `--use-gl=desktop --ignore-gpu-blocklist` in their wrapper scripts. This forces the native OpenGL backend and prevents the EGL paths that cause tearing on Nvidia hardware. Firefox profiles on X11 also receive WebRender preferences in `user.js` for the same reason.

If you installed apps before 2.2.0 and use Nvidia on X11, reinstall them (or use **Regenerate All Wrappers** in 2.2.2+) to pick up these flags.

> **Note:** `--disable-gpu-sandbox` was included in 2.1.4 but removed in 2.2.0. It caused Chromium to display an "unsupported command-line flag" security warning banner on every launch and is not needed for the tearing fix.

### Browse by Category (2.2.2)

A collapsible **Browse by Category** panel sits below the app search. Open it, select a category, and every app in that group is listed with a ✓ next to installed ones. Clicking **Select** on any row puts that app into the main dropdown so you can install, uninstall, clone, or back it up immediately.

The 11 categories are: AI & Search, Productivity, Communication, Social, Streaming, Cloud Gaming, Art & Design, Streaming Tools, Utilities, Shopping, and News & Knowledge.

All built-in apps are tagged. Apps you added before 2.2.2 get their category backfilled automatically on first launch. Custom apps you added yourself have no category by default and will not appear in any category list unless you edit the `"category"` field in `config.json` manually.

### Profile Size Indicator (2.2.2)

The PWA Selection panel now shows the on-disk size of the selected app's profile directory below the dropdown (e.g. **Profile size: 84.2 MB**). The measurement runs in the background, so it never blocks the UI. Apps that have not been installed yet show a dash.

### Regenerate All Wrappers (2.2.2)

Available under the hamburger menu. Rewrites the launcher script and `.desktop` file for every installed app using your current session type and browser detection state. No profile data is touched.

Use this after:
- Switching from X11 to Wayland or vice versa
- Moving a browser from native to Flatpak or Snap (or back)
- Any other OS-level change that affects how browsers are invoked

Previously, the only way to fix stale wrappers was to reinstall each app individually. This replaces that workflow for session and browser method changes.

---

## Migration Steps: Updating v1.0 PWAs to v2.0

> **Note:** Appify 2.0 reads and migrates `config.json` automatically on first launch. No manual JSON editing is needed. Your browser profile data is stored in `~/.pwa_manager/profiles/` and is never touched — your logins, cookies, and installed extensions are safe.

Repeat the following steps for each PWA you have installed in v1.0.

**1. Open Appify 2.0**
Launch Appify. The System Info banner at the top confirms your display server and default browser were detected correctly.

**2. Select the app**
Use the app dropdown to select the PWA you want to update (e.g. `Xbox Cloud Gaming`).

**3. Verify or change the browser**
The Browser dropdown now shows only browsers detected on your system. Select the same browser you used in v1.0, or switch to a preferred one. If your browser is missing, see [[Browser and Installation Problems](https://claude.ai/chat/d073404c-9d0f-4766-bdf4-cc947038ec5f#browser-and-installation-problems)](#browser-and-installation-problems).

**4. Check Kiosk mode**
Re-enable the Kiosk checkbox if the app had it on in v1.0. Cloud gaming apps (`Xbox Cloud Gaming`, `GeForce NOW`, `Amazon Luna`, `Boosteroid`, `AirGPU`) had this enabled by default.

**5. Check Gamepad / WebHID**
Re-enable the Gamepad checkbox for cloud gaming PWAs. This applies the full three-flag WebHID configuration.

**6. Check GPU setting**
Re-enable or disable GPU acceleration to match your v1.0 preference.

**7. Click Install**
Click the **Install** button. A new launch wrapper script is generated for your current session type and browser install method, replacing the old v1.0 script.

**8. Verify the desktop shortcut**
Open your application launcher and confirm the shortcut works. The icon and name are unchanged.

**9. Repeat for remaining PWAs**
Repeat steps 2–8 for each other-installed PWA.

---

## How to Find Your v1.0 App Settings

If you cannot remember how a specific app was configured in v1.0, look it up directly from the files below.

### Main Config File

```
~/.pwa_manager/config.json
```

Each app is stored as a JSON object keyed by its slug. Example entry:

```json
"xbox-cloud-gaming": {
  "name": "Xbox Cloud Gaming",
  "url": "https://www.xbox.com/play",
  "kiosk": true,
  "browser": "edge",
  "gamepad": true
}
```

**Key fields to check:**
- `"browser"` — which browser key was used (e.g. `"edge"`, `"firefox"`, `"brave"`)
- `"kiosk"` — `true`/`false`, whether fullscreen kiosk mode was enabled
- `"gamepad"` — `true`/`false`, whether WebHID gamepad support was enabled
- `"url"` — confirm the URL is correct for custom apps

### Per-App Profile Files

```
~/.pwa_manager/profiles/<app-slug>/profile.json
```

Example:

```json
{
  "browser": "edge",
  "gamepad": true,
  "extensions": []
}
```

After reinstalling in v2.0, `profile.json` will also gain a `browser_type` field (`"native"`, `"flatpak"`, or `"snap"`).

### Global Settings (nice, ionice, GPU)

These are stored at the top level of `config.json` and migrated automatically:

```json
"gpu": true,
"nice": 0,
"ionice": 2
```

---

## Config Behaviour Changes

### Default Browser Field

In v1.0, the `"browser"` field in `config.json` was set once and stayed fixed, defaulting to `"edge"` for new apps. In v2.0, this field is **overwritten every time Appify starts**, reflecting your current system default browser. Per-app browser overrides stored in `profile.json` are unaffected.

### Browser `cmd` Field

In v1.0, the `"cmd"` field stored the resolved binary path. In v2.0, this is determined at runtime by `detect_browser_installation()` and the `cmd` field is no longer used for launching. Old `cmd` values in your `config.json` are harmless but ignored.

### Updated `extra_flags` for Chromium Browsers

| v1.0 | v2.0+ |
|---|---|
| `--enable-features=WebHID --ozone-platform-hint=auto` | `--enable-features=WebHID --enable-gamepad-button-axis-events --disable-features=WebHidBlocklist` |

Old config entries are patched automatically on startup — you get the new flags without losing customisations.

---

## Custom PWAs Added in v1.0

Custom apps added via the **Install Custom** dialogue are stored in `config.json` the same way as preset apps. They will appear in the dropdown in v2.0 and can be reinstalled normally.

**If a custom app is missing from the list:**

1. Open `~/.pwa_manager/config.json` and search for your app name.
2. **If found** — it is in config but not showing. Click the **Refresh** button in the UI.
3. **If not found** — the app was not saved to config in v1.0. Recreate it using **Install Custom**. Your browser profile data is still in `~/.pwa_manager/profiles/<slug>/`, so cookies and logins will be preserved once you reinstall.

---

## Extensions

Extension records are stored in `profile.json` and are carried over automatically — no action needed.

Extensions themselves are installed inside the browser profile directory, which Appify never deletes. If your browser profile data is intact, your extensions will still be present when you launch the reinstalled PWA.

**Extension Manager in v2.0+:**
- Uses `detect_browser_installation()` to determine the correct launch command
- If your browser is a Flatpak, the extension manager launches it with `flatpak run <id>` automatically
- Extension preset URLs are unchanged from v1.0

---

## Full Comparison: v1.0 vs v2.2.2

| Feature | v1.0.x | v2.2.2 |
|---|---|---|
| Browser detection | Hard-coded `cmd` in config | Runtime detection: native / Flatpak / Snap |
| Default browser | Always `edge` for new apps | Auto-detected from system (`xdg-settings`) |
| Wayland support | `ozone-platform-hint=auto` (best-effort) | Full native Wayland flags injected per session type and compositor |
| X11 Nvidia tearing | Not handled | `--use-gl=desktop --ignore-gpu-blocklist` for Chromium; WebRender prefs in Firefox `user.js` |
| Supported browsers | Firefox, Edge, Brave, Vivaldi, Opera | Above + Chrome, Chromium, Ungoogled Chromium |
| Gamepad flags | 1 WebHID flag | 3 WebHID/gamepad flags |
| Config file | `~/.pwa_manager/config.json` | Same path — migrated automatically on startup |
| Profile files | `~/.pwa_manager/profiles/` | Same path — untouched |
| `session_type` in config | Not present | Added automatically on startup |
| `available_browsers` in config | Not present | Added automatically on startup |
| Extension manager | Direct `cmd` launch | `detect_browser_installation()` aware |
| System info banner | Not present | Shows display server, browser count, default, WebHID portal status |
| Rescan Browsers | Not present | Hamburger menu option |
| Backup Manager | Not present | Full backup/restore per app, up to 10 snapshots |
| userChrome.css | Not present | Opt-in, per-app, under Firefox Advanced Options |
| App categories | Not present | 11 categories, collapsible browse panel, ✓ installed markers |
| Profile size display | Not present | Shown below app dropdown, measured asynchronously |
| Regenerate All Wrappers | Not present | Hamburger menu — rewrites all launcher scripts for the current session in one action |
| Missing browser on install | Silent failure or wrong binary | Clear error message, install blocked |

---

## Troubleshooting

### Browser and Installation Problems

**Browser dropdown shows my browser as unavailable**
Your browser may be installed under a different package name. Install the browser first, then click **Rescan Browsers** from the hamburger menu.

**App won't install: `Error: brave is not installed`**
Appify verifies the browser exists before installing. Install the browser, click **Rescan Browsers**, then reinstall the PWA.

**Default browser changed to the wrong one**
Appify reads your system default on every startup. Change the system default via your distro's **Settings → Default Apps**, then restart Appify. Or select your preferred browser in the dropdown before installing each PWA.

**Browser won't update while Appified apps are open**
Close all apps made with Appify and close the main browser instance before updating. If the browser still does not update:
- `sudo apt update && sudo apt upgrade` for native `.deb` installs
- Check the Snap or Flatpak store if installed that way
- For browsers installed as a `.deb` (like Edge), download the newest `.deb` and install it with your package manager or Gdebi

---

### Display and Session Problems

**Wayland apps are blurry or incorrectly scaled**
The wrapper script was generated before Wayland support was added. Use **Regenerate All Wrappers** (hamburger menu, available in v2.2.2+) to rewrite all launcher scripts for your current session. If you are on an older version, reinstall the affected apps individually.

**App opens on the wrong screen or at the wrong scale on a multi-monitor Wayland setup**
Reinstall the app (or use **Regenerate All Wrappers**) while on Wayland — the wrapper needs to be generated from the correct session type to include the right Ozone flags.

**Screen tearing when playing video on X11 with Nvidia**
This was fixed in v2.2.0. Reinstall the affected apps (or use **Regenerate All Wrappers**) to pick up `--use-gl=desktop --ignore-gpu-blocklist` for Chromium browsers. For Firefox, reinstalling regenerates `user.js` with WebRender enabled.

**Appify title bar says `UNKNOWN` for session type**
Neither `WAYLAND_DISPLAY` nor `DISPLAY` environment variables are set in the process context under which Appify is running under. Try launching Appify from your application launcher rather than a terminal. If it is a terminal launch, ensure your session env vars are exported.

---

### Gaming and Controller Problems

**Gaming app has no gamepad input**
Re-check the **WebHID Gamepad** checkbox before clicking Install. Appify applies three gamepad flags to the wrapper — if the checkbox was not checked at install time, those flags are absent. Reinstall with the checkbox enabled.

**Gamepad checkbox shows a warning dialogue about WebHID portal**
The `xdg-desktop-portal` daemon or your desktop environment's backend for it is not running. The warning is informational — you can still install, and the browser flags will be set — but the device-permission dialogue that lets the browser access your controller may not appear. To fix it, install the correct portal backend for your desktop and start the daemon:
```
systemctl --user start xdg-desktop-portal
```
The specific backend package depends on your desktop environment (e.g. `xdg-desktop-portal-kde`, `xdg-desktop-portal-gnome`, `xdg-desktop-portal-hyprland`).

**Controller works in the browser normally but not inside an Appified gaming PWA**
The PWA profile is sandboxed. Make sure the Gamepad checkbox is enabled and reinstall. Also, confirm your xdg-desktop-portal stack is running (see above).

---

### Stale Wrappers and Session Changes

**I switched from X11 to Wayland (or vice versa) and my apps launch incorrectly**
The launcher scripts embedded the old session type at install time. Use **Regenerate All Wrappers** from the hamburger menu (v2.2.2+). It rewrites every installed app's launcher and `.desktop` file for the current session in one action without touching any profile data. On older versions, reinstall each app individually.

**Desktop shortcut launches but browser says 'not found'**
The wrapper script references a browser binary that has moved or been removed (common after switching from native to Flatpak). Use **Regenerate All Wrappers** or reinstall the affected app after clicking **Rescan Browsers**.

**App opens the wrong browser after I changed how it is installed (e.g. native → Flatpak)**
Same cause as above. Click **Rescan Browsers**, then use **Regenerate All Wrappers** or reinstall the app.

---

### Firefox-Specific Problems

**userChrome.css stopped working after a Firefox update**
This is expected behaviour — it is a Firefox limitation, not an Appify bug. Firefox's internal UI structure changes between updates and can break userChrome.css silently. Check the file against the current Firefox version, update it if needed, then reinstall the app in Appify to copy the updated file into the profile.

**userChrome.css is not being applied at all**
Confirm that a file was selected in the **Firefox Advanced Options** frame before installing. The path is saved in `profile.json` as `"userchrome_css_source"` — if that field is missing or empty, no file was copied. Select the file and reinstall.

**Firefox profile launches but opens a blank page instead of the app URL**
The `user.js` file in the profile may be missing or corrupted. Reinstall the app — Appify rewrites `user.js` on every install, which sets `browser.startup.homepage` to the correct URL.

**Firefox kiosk app exits immediately or shows an error window**
On Wayland, Firefox kiosk mode requires `MOZ_ENABLE_WAYLAND=1` to be set. This is handled by the wrapper script — if the script is old, reinstall or use **Regenerate All Wrappers**.

---

### Config and Data Problems

**Custom app missing from the app list**
Open `~/.pwa_manager/config.json` and search for your app name.
- **If found** — the app is in config but not showing. Click **Refresh** in the UI.
- **If not found** — it was not saved to config. Recreate it via **Install Custom**. Your browser profile data is still at `~/.pwa_manager/profiles/<slug>/`, so cookies and logins will be preserved once you reinstall.

**`config.json` has an old `cmd` field for a browser**
This is harmless. Appify ignores `cmd` and detects the browser binary at runtime. No manual editing needed.

**App categories are not showing in the Browse by Category panel**
This requires v2.2.2 or later. If you are on an older version, update Appify. If you are on v2.2.2+, built-in app categories are backfilled automatically on first launch — click **Refresh** if the panel appears empty.

Custom apps you added yourself have no category assigned by default. To add one, open `~/.pwa_manager/config.json`, find the app's entry, and add a `"category"` field with one of the 11 category names.

---

### Running Out of Socket Connections (X11)

If you cannot launch anything and apps fail silently, you may have hit the X11 socket connection limit. This happens when many browser instances and Appified apps are open simultaneously. Run:

```
lsof -U | awk '{print $1}' | sort | uniq -c | sort -nr | head -20
```

Output will look something like this:

```
560 msedge
294 Discord
168 dbus-daem
 81 brave
 69 gamemoded
 36 pipewire
 23 dolphin
 22 xdg-deskt
```

If one process has an unusually large count, close its windows and tabs to free up connections. The fix is to close apps you are not using — Appified apps, browser tabs, and Electron apps all consume X11 socket connections.

---

*Appify Migration Guide — v1.0.x → v2.0.0, updated through v2.2.2*
*https://github.com/bobbycomet/Appify*<html><head></head><body><h1>Appify Migration Guide: v1.0.x → v2.0.0</h1>
<hr>
<h2>Overview</h2>
<p>Appify 2.0.0 is a major release built around intelligent browser detection and native Wayland/X11 support. Your config file is backwards-compatible, and Appify will migrate your data automatically on first launch — but installed PWAs created with v1.0 need to be <strong>reinstalled</strong> so their launch scripts are regenerated using the new detection system.</p>
<p><strong>What stays the same:</strong></p>
<ul>
<li>Your app list, URLs, kiosk flags, and extension records are all preserved</li>
<li>Config directory location is unchanged: <code>~/.pwa_manager/</code></li>
<li>Profile directories and all browser profile data (logins, cookies, extensions) are untouched</li>
<li>Dark mode, nice/ionice, and GPU settings carry over automatically</li>
</ul>
<p><strong>What requires a reinstall of each PWA:</strong></p>
<ul>
<li>Launch wrapper scripts (<code>.sh</code> files) must be regenerated — this is what the reinstall does</li>
<li>Browser detection is now smarter; the wrapper is built differently for native vs Flatpak vs Snap</li>
<li>Wayland/X11 flags are now injected dynamically; old scripts lack these flags</li>
<li>The default browser is now auto-detected from your system rather than always defaulting to <code>edge</code></li>
</ul>
<hr>
<h2>What's New in v2.0.0</h2>
<h3>1. Intelligent Browser Detection</h3>
<p>Appify now auto-detects every installed browser at startup, checking for native binaries, Flatpak packages, and Snap packages. The result is stored in config as <code>available_browsers</code> and the best default is selected automatically.</p>

  | v1.0 | v2.0
-- | -- | --
Browser command | Hard-coded cmd in config (e.g. brave-browser-stable) | detect_browser_installation() probes PATH, Flatpak, and Snap at runtime
Flatpak/Snap | Required manual flag in browser config | Installation type is detected, and launch command is built accordingly
Missing browser | Silently failed or used the wrong binary | Install is blocked with a clear error message


<hr>
<h2>Troubleshooting</h2>
<h3>Browser and Installation Problems</h3>
<p><strong>Browser dropdown shows my browser as unavailable</strong>
Your browser may be installed under a different package name. Install the browser first, then click <strong>Rescan Browsers</strong> from the hamburger menu.</p>
<p><strong>App won't install: <code>Error: brave is not installed</code></strong>
Appify verifies the browser exists before installing. Install the browser, click <strong>Rescan Browsers</strong>, then reinstall the PWA.</p>
<p><strong>Default browser changed to the wrong one</strong>
Appify reads your system default on every startup. Change the system default via your distro's <strong>Settings → Default Apps</strong>, then restart Appify. Or select your preferred browser in the dropdown before installing each PWA.</p>
<p><strong>Browser won't update while Appified apps are open</strong>
Close all apps made with Appify and close the main browser instance before updating. If the browser still does not update:</p>
<ul>
<li><code>sudo apt update &amp;&amp; sudo apt upgrade</code> for native <code>.deb</code> installs</li>
<li>Check the Snap or Flatpak store if installed that way</li>
<li>For browsers installed as a <code>.deb</code> (like Edge), download the newest <code>.deb</code> and install it with your package manager or Gdebi</li>
</ul>
<hr>
<h3>Display and Session Problems</h3>
<p><strong>Wayland apps are blurry or incorrectly scaled</strong>
The wrapper script was generated before Wayland support was added. Use <strong>Regenerate All Wrappers</strong> (hamburger menu, available in v2.2.2+) to rewrite all launcher scripts for your current session. If you are on an older version, reinstall the affected apps individually.</p>
<p><strong>App opens on the wrong screen or at the wrong scale on a multi-monitor Wayland setup</strong>
Reinstall the app (or use <strong>Regenerate All Wrappers</strong>) while on Wayland — the wrapper needs to be generated from the correct session type to include the right Ozone flags.</p>
<p><strong>Screen tearing when playing video on X11 with Nvidia</strong>
This was fixed in v2.2.0. Reinstall the affected apps (or use <strong>Regenerate All Wrappers</strong>) to pick up <code>--use-gl=desktop --ignore-gpu-blocklist</code> for Chromium browsers. For Firefox, reinstalling regenerates <code>user.js</code> with WebRender enabled.</p>
<p><strong>Appify title bar says <code>UNKNOWN</code> for session type</strong>
Neither <code>WAYLAND_DISPLAY</code> nor <code>DISPLAY</code> environment variables are set in the process context Appify is running under. Try launching Appify from your application launcher rather than a terminal. If it is a terminal launch, ensure your session env vars are exported.</p>
<hr>
<h3>Gaming and Controller Problems</h3>
<p><strong>Gaming app has no gamepad input</strong>
Re-check the <strong>WebHID Gamepad</strong> checkbox before clicking Install. Appify applies three gamepad flags to the wrapper — if the checkbox was not checked at install time, those flags are absent. Reinstall with the checkbox enabled.</p>
<p><strong>Gamepad checkbox shows a warning dialog about WebHID portal</strong>
The <code>xdg-desktop-portal</code> daemon or your desktop environment's backend for it is not running. The warning is informational — you can still install, and the browser flags will be set — but the device-permission dialogue that lets the browser access your controller may not appear. To fix it, install the correct portal backend for your desktop and start the daemon:</p>
<pre><code>systemctl --user start xdg-desktop-portal
</code></pre>
<p>The specific backend package depends on your desktop environment (e.g. <code>xdg-desktop-portal-kde</code>, <code>xdg-desktop-portal-gnome</code>, <code>xdg-desktop-portal-hyprland</code>).</p>
<p><strong>Controller works in the browser normally, but not inside an Appified gaming PWA</strong>
The PWA profile is sandboxed. Make sure the Gamepad checkbox is enabled and reinstall. Also, confirm your xdg-desktop-portal stack is running (see above).</p>
<hr>
<h3>Stale Wrappers and Session Changes</h3>
<p><strong>I switched from X11 to Wayland (or vice versa) and my apps launch incorrectly</strong>
The launcher scripts embedded the old session type at install time. Use <strong>Regenerate All Wrappers</strong> from the hamburger menu (v2.2.2+). It rewrites every installed app's launcher and <code>.desktop</code> file for the current session in one action without touching any profile data. On older versions, reinstall each app individually.</p>
<p><strong>Desktop shortcut launches but browser says 'not found'</strong>
The wrapper script references a browser binary that has moved or been removed (common after switching from native to Flatpak). Use <strong>Regenerate All Wrappers</strong> or reinstall the affected app after clicking <strong>Rescan Browsers</strong>.</p>
<p><strong>App opens the wrong browser after I changed how it is installed (e.g. native → Flatpak)</strong>
Same cause as above. Click <strong>Rescan Browsers</strong>, then use <strong>Regenerate All Wrappers</strong> or reinstall the app.</p>
<hr>
<h3>Firefox-Specific Problems</h3>
<p><strong>userChrome.css stopped working after a Firefox update</strong>
This is expected behaviour — it is a Firefox limitation, not an Appify bug. Firefox's internal UI structure changes between updates and can break userChrome.css silently. Check the file against the current Firefox version, update it if needed, then reinstall the app in Appify to copy the updated file into the profile.</p>
<p><strong>userChrome.css is not being applied at all</strong>
Confirm that a file was selected in the <strong>Firefox Advanced Options</strong> frame before installing. The path is saved in <code>profile.json</code> as <code>"userchrome_css_source"</code> — if that field is missing or empty, no file was copied. Select the file and reinstall.</p>
<p><strong>Firefox profile launches but opens a blank page instead of the app URL</strong>
The <code>user.js</code> file in the profile may be missing or corrupted. Reinstall the app — Appify rewrites <code>user.js</code> on every install, which sets <code>browser.startup.homepage</code> to the correct URL.</p>
<p><strong>Firefox kiosk app exits immediately or shows an error window</strong>
On Wayland, Firefox kiosk mode requires <code>MOZ_ENABLE_WAYLAND=1</code> to be set. This is handled by the wrapper script — if the script is old, reinstall or use <strong>Regenerate All Wrappers</strong>.</p>
<hr>
<h3>Config and Data Problems</h3>
<p><strong>Custom app missing from the app list</strong>
Open <code>~/.pwa_manager/config.json</code> and search for your app name.</p>
<ul>
<li><strong>If found</strong> — the app is in config but not showing. Click <strong>Refresh</strong> in the UI.</li>
<li><strong>If not found</strong> — it was not saved to config. Recreate it via <strong>Install Custom</strong>. Your browser profile data is still at <code>~/.pwa_manager/profiles/&lt;slug&gt;/</code>, so cookies and logins will be preserved once you reinstall.</li>
</ul>
<p><strong><code>config.json</code> has an old <code>cmd</code> field for a browser</strong>
This is harmless. Appify ignores <code>cmd</code> and detects the browser binary at runtime. No manual editing needed.</p>
<p><strong>App categories are not showing in the Browse by Category panel</strong>
This requires v2.2.2 or later. If you are on an older version, update Appify. If you are on v2.2.2+, built-in app categories are backfilled automatically on first launch — click <strong>Refresh</strong> if the panel appears empty.</p>
<p>Custom apps you added yourself have no category assigned by default. To add one, open <code>~/.pwa_manager/config.json</code>, find the app's entry, and add a <code>"category"</code> field with one of the 11 category names.</p>
<hr>
<h3>Running Out of Socket Connections (X11)</h3>
<p>If you cannot launch anything and apps fail silently, you may have hit the X11 socket connection limit. This happens when many browser instances and Appified apps are open simultaneously. Run:</p>
<pre><code>lsof -U | awk '{print $1}' | sort | uniq -c | sort -nr | head -20
</code></pre>
<p>Output will look something like this:</p>
<pre><code>560 msedge
294 Discord
168 dbus-daem
 81 brave
 69 gamemoded
 36 pipewire
 23 dolphin
 22 xdg-deskt
</code></pre>
<p>If one process has an unusually large count, close its windows and tabs to free up connections. The fix is to close apps you are not using — Appified apps, browser tabs, and Electron apps all consume X11 socket connections.</p>
<hr>
<p><em>Appify Migration Guide — v1.0.x → v2.0.0, updated through v2.2.2</em>
<em>https://github.com/bobbycomet/Appify</em></p></body></html># Appify Migration Guide: v1.0.x → v2.0.0

---

## Overview

Appify 2.0.0 is a major release built around intelligent browser detection and native Wayland/X11 support. Your config file is backwards-compatible, and Appify will migrate your data automatically on first launch — but installed PWAs created with v1.0 need to be **reinstalled** so their launch scripts are regenerated using the new detection system.

**What stays the same:**
- Your app list, URLs, kiosk flags, and extension records are all preserved
- Config directory location is unchanged: `~/.pwa_manager/`
- Profile directories and all browser profile data (logins, cookies, extensions) are untouched
- Dark mode, nice/ionice, and GPU settings carry over automatically

**What requires a reinstall of each PWA:**
- Launch wrapper scripts (`.sh` files) must be regenerated — this is what the reinstall does
- Browser detection is now smarter; the wrapper is built differently for native vs Flatpak vs Snap
- Wayland/X11 flags are now injected dynamically; old scripts lack these flags
- The default browser is now auto-detected from your system rather than always defaulting to `Edge.`

---

## What's New in v2.0.0

### 1. Intelligent Browser Detection

Appify now auto-detects every installed browser at startup, checking for native binaries, Flatpak packages, and Snap packages. The result is stored in config as `available_browsers`, and the best default is selected automatically.

| | v1.0 | v2.0 |
|---|---|---|
| Browser command | Hard-coded `cmd` in config (e.g. `brave-browser-stable`) | `detect_browser_installation()` probes PATH, Flatpak, and Snap at runtime |
| Flatpak/Snap | Required manual flag in browser config | Installation type is detected and launch command is built accordingly |
| Missing browser | Silently failed or used wrong binary | Install is blocked with a clear error message |

---

### 2. Wayland & X11 Native Support

The launcher wrapper now detects your display server (Wayland or X11) and injects the correct flags for Chromium-based browsers automatically. Firefox receives separate handling for kiosk mode on each session type.

| | v1.0 | v2.0 |
|---|---|---|
| Chromium flags | `--ozone-platform-hint=auto` (guesses at runtime) | Wayland → `--ozone-platform=wayland` + `UseOzonePlatform` flags; X11 → GL flags for Nvidia |
| Firefox kiosk | Always forced `GDK_BACKEND=x11` | Only sets Wayland env vars when actually on Wayland |
| UI visibility | Session type not shown | Shown in title bar and System Info banner |

---

### 3. Default Browser Auto-Detection

v1.0 defaulted every new app to `edge`. v2.0 reads your system default browser via `xdg-settings`, `mimeapps.list`, or `gio mime` and uses that as the starting selection. You can still override it per-app.

---

### 4. Expanded Browser Support

| Browser | v1.0 | v2.0+ |
|---|---|---|
| Firefox | ✅ Native, Flatpak, Snap | ✅ Native, Flatpak, Snap |
| Microsoft Edge | ✅ Native, Flatpak, Snap | ✅ Native, Flatpak, Snap |
| Brave | ✅ Native, Flatpak | ✅ Native, Flatpak, Snap |
| Vivaldi | ✅ Native | ✅ Native, Flatpak, Snap |
| Google Chrome | ❌ Not supported | ✅ Native, Flatpak, Snap |
| Chromium | ❌ Not supported | ✅ Native, Flatpak, Snap |
| Opera | ✅ Partial | ✅ Native, Flatpak, Snap |
| Ungoogled Chromium | ❌ Not supported | ✅ Native only |

---

### 5. Enhanced WebHID / Gamepad Flags

Cloud gaming PWAs now receive three Chromium flags instead of one.

| v1.0 | v2.0+ |
|---|---|
| `--enable-features=WebHID --ozone-platform-hint=auto` | `--enable-features=WebHID --enable-gamepad-button-axis-events --disable-features=WebHidBlocklist` (+ dynamic display flags) |

---

### 6. New Config Fields

These fields are written to `~/.pwa_manager/config.json` automatically on first launch. You do not need to add them manually.

| Field | Example Value | Description |
|---|---|---|
| `session_type` | `"wayland"` | Detected display server: `wayland`, `x11`, or `unknown` |
| `available_browsers` | `{"edge": {...}, "firefox": {...}}` | Map of installed browsers detected at startup |
| `browser_type` | `"native"` (stored in `profile.json`) | Per-PWA install method: `native`, `flatpak`, or `snap` |

---

### 7. New UI Elements

- **System Info Banner** — shows Display Server, Browsers Found count, Default browser, and WebHID portal status at the top of the window
- **Title bar subtitle** — shows the detected session type (e.g. `Appify 2.0.0 • WAYLAND`)
- **Rescan Browsers** — hamburger menu option to re-detect browsers without restarting Appify
- **Restore Default Apps** — hamburger menu option to re-add any missing built-in app entries

---

## What's New in v2.2.x

These features were added after the initial v2.0 release. No migration is needed for any of them — they activate automatically when you update.

### Firefox userChrome.css Support (2.2.0)

A **Firefox Advanced Options** frame appears in the UI whenever Firefox is the selected browser. It contains a Browse button to select a `.css` file, a Clear button to remove the selection, and a label showing the currently chosen file.

When you install with a file selected, it is copied into `<profile>/chrome/userChrome.css` and the required Firefox preference is written to `user.js` automatically. The source path is saved in `profile.json`, so it persists across reinstalls.

> **This is an advanced and fragile feature.** userChrome.css edits depend on Firefox's internal UI structure, which changes between updates. A file that works today may silently break after a Firefox update. This is a Firefox limitation, not an Appify one. The feature is opt-in only — if you do not select a file, nothing changes.

### Nvidia X11 Screen Tearing Fix (2.2.0)

Chromium-based PWAs on X11 now receive `--use-gl=desktop --ignore-gpu-blocklist` in their wrapper scripts. This forces the native OpenGL backend and prevents the EGL paths that cause tearing on Nvidia hardware. Firefox profiles on X11 also receive WebRender preferences in `user.js` for the same reason.

If you installed apps before 2.2.0 and use Nvidia on X11, reinstall them (or use **Regenerate All Wrappers** in 2.2.2+) to pick up these flags.

> **Note:** `--disable-gpu-sandbox` was included in 2.1.4 but removed in 2.2.0. It caused Chromium to display an "unsupported command-line flag" security warning banner on every launch and is not needed for the tearing fix.

### Browse by Category (2.2.2)

A collapsible **Browse by Category** panel sits below the app search. Open it, select a category, and every app in that group is listed with a ✓ next to installed ones. Clicking **Select** on any row puts that app into the main dropdown so you can install, uninstall, clone, or back it up immediately.

The 11 categories are: AI & Search, Productivity, Communication, Social, Streaming, Cloud Gaming, Art & Design, Streaming Tools, Utilities, Shopping, and News & Knowledge.

All built-in apps are tagged. Apps you added before 2.2.2 get their category backfilled automatically on first launch. Custom apps you added yourself have no category by default and will not appear in any category list unless you edit the `"category"` field in `config.json` manually.

### Profile Size Indicator (2.2.2)

The PWA Selection panel now shows the on-disk size of the selected app's profile directory below the dropdown (e.g. **Profile size: 84.2 MB**). The measurement runs in the background, so it never blocks the UI. Apps that have not been installed yet show a dash.

### Regenerate All Wrappers (2.2.2)

Available under the hamburger menu. Rewrites the launcher script and `.desktop` file for every installed app using your current session type and browser detection state. No profile data is touched.

Use this after:
- Switching from X11 to Wayland or vice versa
- Moving a browser from native to Flatpak or Snap (or back)
- Any other OS-level change that affects how browsers are invoked

Previously, the only way to fix stale wrappers was to reinstall each app individually. This replaces that workflow for session and browser method changes.

---

## Migration Steps: Updating v1.0 PWAs to v2.0

> **Note:** Appify 2.0 reads and migrates `config.json` automatically on first launch. No manual JSON editing is needed. Your browser profile data is stored in `~/.pwa_manager/profiles/` and is never touched — your logins, cookies, and installed extensions are safe.

Repeat the following steps for each PWA you have installed in v1.0.

**1. Open Appify 2.0**
Launch Appify. The System Info banner at the top confirms your display server and default browser were detected correctly.

**2. Select the app**
Use the app dropdown to select the PWA you want to update (e.g. `Xbox Cloud Gaming`).

**3. Verify or change the browser**
The Browser dropdown now shows only browsers detected on your system. Select the same browser you used in v1.0, or switch to a preferred one. If your browser is missing, see [[Browser and Installation Problems](https://claude.ai/chat/d073404c-9d0f-4766-bdf4-cc947038ec5f#browser-and-installation-problems)](#browser-and-installation-problems).

**4. Check Kiosk mode**
Re-enable the Kiosk checkbox if the app had it on in v1.0. Cloud gaming apps (`Xbox Cloud Gaming`, `GeForce NOW`, `Amazon Luna`, `Boosteroid`, `AirGPU`) had this enabled by default.

**5. Check Gamepad / WebHID**
Re-enable the Gamepad checkbox for cloud gaming PWAs. This applies the full three-flag WebHID configuration.

**6. Check GPU setting**
Re-enable or disable GPU acceleration to match your v1.0 preference.

**7. Click Install**
Click the **Install** button. A new launch wrapper script is generated for your current session type and browser install method, replacing the old v1.0 script.

**8. Verify the desktop shortcut**
Open your application launcher and confirm the shortcut works. The icon and name are unchanged.

**9. Repeat for remaining PWAs**
Repeat steps 2–8 for each other-installed PWA.

---

## How to Find Your v1.0 App Settings

If you cannot remember how a specific app was configured in v1.0, look it up directly from the files below.

### Main Config File

```
~/.pwa_manager/config.json
```

Each app is stored as a JSON object keyed by its slug. Example entry:

```json
"xbox-cloud-gaming": {
  "name": "Xbox Cloud Gaming",
  "url": "https://www.xbox.com/play",
  "kiosk": true,
  "browser": "edge",
  "gamepad": true
}
```

**Key fields to check:**
- `"browser"` — which browser key was used (e.g. `"edge"`, `"firefox"`, `"brave"`)
- `"kiosk"` — `true`/`false`, whether fullscreen kiosk mode was enabled
- `"gamepad"` — `true`/`false`, whether WebHID gamepad support was enabled
- `"url"` — confirm the URL is correct for custom apps

### Per-App Profile Files

```
~/.pwa_manager/profiles/<app-slug>/profile.json
```

Example:

```json
{
  "browser": "edge",
  "gamepad": true,
  "extensions": []
}
```

After reinstalling in v2.0, `profile.json` will also gain a `browser_type` field (`"native"`, `"flatpak"`, or `"snap"`).

### Global Settings (nice, ionice, GPU)

These are stored at the top level of `config.json` and migrated automatically:

```json
"gpu": true,
"nice": 0,
"ionice": 2
```

---

## Config Behaviour Changes

### Default Browser Field

In v1.0, the `"browser"` field in `config.json` was set once and stayed fixed, defaulting to `"edge"` for new apps. In v2.0, this field is **overwritten every time Appify starts**, reflecting your current system default browser. Per-app browser overrides stored in `profile.json` are unaffected.

### Browser `cmd` Field

In v1.0, the `"cmd"` field stored the resolved binary path. In v2.0, this is determined at runtime by `detect_browser_installation()` and the `cmd` field is no longer used for launching. Old `cmd` values in your `config.json` are harmless but ignored.

### Updated `extra_flags` for Chromium Browsers

| v1.0 | v2.0+ |
|---|---|
| `--enable-features=WebHID --ozone-platform-hint=auto` | `--enable-features=WebHID --enable-gamepad-button-axis-events --disable-features=WebHidBlocklist` |

Old config entries are patched automatically on startup — you get the new flags without losing customisations.

---

## Custom PWAs Added in v1.0

Custom apps added via the **Install Custom** dialogue are stored in `config.json` the same way as preset apps. They will appear in the dropdown in v2.0 and can be reinstalled normally.

**If a custom app is missing from the list:**

1. Open `~/.pwa_manager/config.json` and search for your app name.
2. **If found** — it is in config but not showing. Click the **Refresh** button in the UI.
3. **If not found** — the app was not saved to config in v1.0. Recreate it using **Install Custom**. Your browser profile data is still in `~/.pwa_manager/profiles/<slug>/`, so cookies and logins will be preserved once you reinstall.

---

## Extensions

Extension records are stored in `profile.json` and are carried over automatically — no action needed.

Extensions themselves are installed inside the browser profile directory, which Appify never deletes. If your browser profile data is intact, your extensions will still be present when you launch the reinstalled PWA.

**Extension Manager in v2.0+:**
- Uses `detect_browser_installation()` to determine the correct launch command
- If your browser is a Flatpak, the extension manager launches it with `flatpak run <id>` automatically
- Extension preset URLs are unchanged from v1.0

---

## Full Comparison: v1.0 vs v2.2.2

| Feature | v1.0.x | v2.2.2 |
|---|---|---|
| Browser detection | Hard-coded `cmd` in config | Runtime detection: native / Flatpak / Snap |
| Default browser | Always `edge` for new apps | Auto-detected from system (`xdg-settings`) |
| Wayland support | `ozone-platform-hint=auto` (best-effort) | Full native Wayland flags injected per session type and compositor |
| X11 Nvidia tearing | Not handled | `--use-gl=desktop --ignore-gpu-blocklist` for Chromium; WebRender prefs in Firefox `user.js` |
| Supported browsers | Firefox, Edge, Brave, Vivaldi, Opera | Above + Chrome, Chromium, Ungoogled Chromium |
| Gamepad flags | 1 WebHID flag | 3 WebHID/gamepad flags |
| Config file | `~/.pwa_manager/config.json` | Same path — migrated automatically on startup |
| Profile files | `~/.pwa_manager/profiles/` | Same path — untouched |
| `session_type` in config | Not present | Added automatically on startup |
| `available_browsers` in config | Not present | Added automatically on startup |
| Extension manager | Direct `cmd` launch | `detect_browser_installation()` aware |
| System info banner | Not present | Shows display server, browser count, default, WebHID portal status |
| Rescan Browsers | Not present | Hamburger menu option |
| Backup Manager | Not present | Full backup/restore per app, up to 10 snapshots |
| userChrome.css | Not present | Opt-in, per-app, under Firefox Advanced Options |
| App categories | Not present | 11 categories, collapsible browse panel, ✓ installed markers |
| Profile size display | Not present | Shown below app dropdown, measured asynchronously |
| Regenerate All Wrappers | Not present | Hamburger menu — rewrites all launcher scripts for the current session in one action |
| Missing browser on install | Silent failure or wrong binary | Clear error message, install blocked |

---

## Troubleshooting

### Browser and Installation Problems

**Browser dropdown shows my browser as unavailable**
Your browser may be installed under a different package name. Install the browser first, then click **Rescan Browsers** from the hamburger menu.

**App won't install: `Error: brave is not installed`**
Appify verifies the browser exists before installing. Install the browser, click **Rescan Browsers**, then reinstall the PWA.

**Default browser changed to the wrong one**
Appify reads your system default on every startup. Change the system default via your distro's **Settings → Default Apps**, then restart Appify. Or select your preferred browser in the dropdown before installing each PWA.

**Browser won't update while Appified apps are open**
Close all apps made with Appify and close the main browser instance before updating. If the browser still does not update:
- `sudo apt update && sudo apt upgrade` for native `.deb` installs
- Check the Snap or Flatpak store if installed that way
- For browsers installed as a `.deb` (like Edge), download the newest `.deb` and install it with your package manager or Gdebi

---

### Display and Session Problems

**Wayland apps are blurry or incorrectly scaled**
The wrapper script was generated before Wayland support was added. Use **Regenerate All Wrappers** (hamburger menu, available in v2.2.2+) to rewrite all launcher scripts for your current session. If you are on an older version, reinstall the affected apps individually.

**App opens on the wrong screen or at the wrong scale on a multi-monitor Wayland setup**
Reinstall the app (or use **Regenerate All Wrappers**) while on Wayland — the wrapper needs to be generated from the correct session type to include the right Ozone flags.

**Screen tearing when playing video on X11 with Nvidia**
This was fixed in v2.2.0. Reinstall the affected apps (or use **Regenerate All Wrappers**) to pick up `--use-gl=desktop --ignore-gpu-blocklist` for Chromium browsers. For Firefox, reinstalling regenerates `user.js` with WebRender enabled.

**Appify title bar says `UNKNOWN` for session type**
Neither `WAYLAND_DISPLAY` nor `DISPLAY` environment variables are set in the process context under which Appify is running. Try launching Appify from your application launcher rather than a terminal. If it is a terminal launch, ensure your session env vars are exported.

---

### Gaming and Controller Problems

**Gaming app has no gamepad input**
Re-check the **WebHID Gamepad** checkbox before clicking Install. Appify applies three gamepad flags to the wrapper — if the checkbox was not checked at install time, those flags are absent. Reinstall with the checkbox enabled.

**Gamepad checkbox shows a warning dialogue about WebHID portal**
The `xdg-desktop-portal` daemon or your desktop environment's backend for it is not running. The warning is informational — you can still install, and the browser flags will be set — but the device-permission dialogue that lets the browser access your controller may not appear. To fix it, install the correct portal backend for your desktop and start the daemon:
```
systemctl --user start xdg-desktop-portal
```
The specific backend package depends on your desktop environment (e.g. `xdg-desktop-portal-kde`, `xdg-desktop-portal-gnome`, `xdg-desktop-portal-hyprland`).

**Controller works in the browser normally, but not inside an Appified gaming PWA**
The PWA profile is sandboxed. Make sure the Gamepad checkbox is enabled and reinstall. Also, confirm your xdg-desktop-portal stack is running (see above).

---

### Stale Wrappers and Session Changes

**I switched from X11 to Wayland (or vice versa) and my apps launch incorrectly**
The launcher scripts embedded the old session type at install time. Use **Regenerate All Wrappers** from the hamburger menu (v2.2.2+). It rewrites every installed app's launcher and `.desktop` file for the current session in one action without touching any profile data. On older versions, reinstall each app individually.

**Desktop shortcut launches but browser says 'not found'**
The wrapper script references a browser binary that has moved or been removed (common after switching from native to Flatpak). Use **Regenerate All Wrappers** or reinstall the affected app after clicking **Rescan Browsers**.

**App opens the wrong browser after I changed how it is installed (e.g. native → Flatpak)**
Same cause as above. Click **Rescan Browsers**, then use **Regenerate All Wrappers** or reinstall the app.

---

### Firefox-Specific Problems

**userChrome.css stopped working after a Firefox update**
This is expected behaviour — it is a Firefox limitation, not an Appify bug. Firefox's internal UI structure changes between updates and can break userChrome.css silently. Check the file against the current Firefox version, update it if needed, then reinstall the app in Appify to copy the updated file into the profile.

**userChrome.css is not being applied at all**
Confirm that a file was selected in the **Firefox Advanced Options** frame before installing. The path is saved in `profile.json` as `"userchrome_css_source"` — if that field is missing or empty, no file was copied. Select the file and reinstall.

**Firefox profile launches but opens a blank page instead of the app URL**
The `user.js` file in the profile may be missing or corrupted. Reinstall the app — Appify rewrites `user.js` on every install, which sets `browser.startup.homepage` to the correct URL.

**Firefox kiosk app exits immediately or shows an error window**
On Wayland, Firefox kiosk mode requires `MOZ_ENABLE_WAYLAND=1` to be set. This is handled by the wrapper script — if the script is old, reinstall or use **Regenerate All Wrappers**.

---

### Config and Data Problems

**Custom app missing from the app list**
Open `~/.pwa_manager/config.json` and search for your app name.
- **If found** — the app is in config but not showing. Click **Refresh** in the UI.
- **If not found** — it was not saved to config. Recreate it via **Install Custom**. Your browser profile data is still at `~/.pwa_manager/profiles/<slug>/`, so cookies and logins will be preserved once you reinstall.

**`config.json` has an old `cmd` field for a browser**
This is harmless. Appify ignores `cmd` and detects the browser binary at runtime. No manual editing needed.

**App categories are not showing in the Browse by Category panel**
This requires v2.2.2 or later. If you are on an older version, update Appify. If you are on v2.2.2+, built-in app categories are backfilled automatically on first launch — click **Refresh** if the panel appears empty.

Custom apps you added yourself have no category assigned by default. To add one, open `~/.pwa_manager/config.json`, find the app's entry, and add a `"category"` field with one of the 11 category names.

---

### Running Out of Socket Connections (X11)

If you cannot launch anything and apps fail silently, you may have hit the X11 socket connection limit. This happens when many browser instances and Appified apps are open simultaneously. Run:

```
lsof -U | awk '{print $1}' | sort | uniq -c | sort -nr | head -20
```

Output will look something like this:

```
560 msedge
294 Discord
168 dbus-daem
 81 brave
 69 gamemoded
 36 pipewire
 23 dolphin
 22 xdg-deskt
```

If one process has an unusually large count, close its windows and tabs to free up connections. The fix is to close apps you are not using — Appified apps, browser tabs, and Electron apps all consume X11 socket connections.

---

*Appify Migration Guide — v1.0.x → v2.0.0, updated through v2.2.2*
*https://github.com/bobbycomet/Appify*