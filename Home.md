<html><head></head><body><h1>Appify Migration Guide: v1.0.x → v2.0.0</h1>
<hr>
<h2>Overview</h2>
<p>Appify 2.0.0 is a major release built around intelligent browser detection and native Wayland/X11 support. Your config file is backward-compatible and Appify will migrate your data automatically on first launch — but installed PWAs created with v1.0 need to be <strong>reinstalled</strong> so their launch scripts are regenerated using the new detection system.</p>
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
Flatpak/Snap | Required manual flag in browser config | Installation type is detected and launch command is built accordingly
Missing browser | Silently failed or used wrong binary | Install is blocked with a clear error message


<hr>
<h2>Troubleshooting</h2>
<p><strong>Browser dropdown shows my browser as unavailable</strong>
Your browser may be installed under a different package name. Install the browser first, then click <strong>Rescan Browsers</strong> from the hamburger menu.</p>
<p><strong>Desktop shortcut launches but browser says 'not found'</strong>
The old v1.0 wrapper script is still in place. Reinstall the app in Appify 2.0 to replace it.</p>
<p><strong>App won't install: <code>Error: brave is not installed</code></strong>
Appify 2.0 verifies the browser exists before installing. Install the browser, click Rescan Browsers, then reinstall the PWA.</p>
<p><strong>Wayland apps are blurry or wrongly scaled after update</strong>
Reinstall the PWA. The old wrapper lacked <code>--ozone-platform=wayland</code>; the new one adds it automatically.</p>
<p><strong>Gaming app has no gamepad input after reinstall</strong>
Re-check the <strong>Gamepad</strong> checkbox before clicking Install. The new v2.0 script uses stronger WebHID flags.</p>
<p><strong>Default browser changed to the wrong browser</strong>
v2.0 reads your system default on every startup. Change the system default via your distro's Settings &gt; Default Apps, then restart Appify. Or simply select your preferred browser in the dropdown before installing each PWA.</p>
<p><strong>Custom app missing from the v2.0 app list</strong>
Open <code>~/.pwa_manager/config.json</code> and confirm the entry is present. If yes, click Refresh. If no, reinstall it via <strong>Install Custom</strong> — your profile data at <code>~/.pwa_manager/profiles/&lt;slug&gt;/</code> is still intact.</p>
<p><strong><code>config.json</code> has an old <code>cmd</code> field for a browser</strong>
This is harmless. v2.0 ignores <code>cmd</code> and detects the binary at runtime. No manual editing needed.</p>
<hr>
<p><em>Appify Migration Guide — v1.0.x → v2.0.0</em>
<em>https://github.com/bobbycomet/Appify</em></p></body></html># Appify Migration Guide: v1.0.x → v2.0.0

---

## Overview

Appify 2.0.0 is a major release built around intelligent browser detection and native Wayland/X11 support. Your config file is backward-compatible and Appify will migrate your data automatically on first launch — but installed PWAs created with v1.0 need to be **reinstalled** so their launch scripts are regenerated using the new detection system.

**What stays the same:**
- Your app list, URLs, kiosk flags, and extension records are all preserved
- Config directory location is unchanged: `~/.pwa_manager/`
- Profile directories and all browser profile data (logins, cookies, extensions) are untouched
- Dark mode, nice/ionice, and GPU settings carry over automatically

**What requires a reinstall of each PWA:**
- Launch wrapper scripts (`.sh` files) must be regenerated — this is what the reinstall does
- Browser detection is now smarter; the wrapper is built differently for native vs Flatpak vs Snap
- Wayland/X11 flags are now injected dynamically; old scripts lack these flags
- The default browser is now auto-detected from your system rather than always defaulting to `edge`

---

## What's New in v2.0.0

### 1. Intelligent Browser Detection

Appify now auto-detects every installed browser at startup, checking for native binaries, Flatpak packages, and Snap packages. The result is stored in config as `available_browsers` and the best default is selected automatically.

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
| Chromium flags | `--ozone-platform-hint=auto` (guesses at runtime) | Wayland → `--ozone-platform=wayland` + `UseOzonePlatform` flags; X11 → no flags needed |
| Firefox kiosk | Always forced `GDK_BACKEND=x11` | Only sets `GDK_BACKEND=x11` when actually on X11 |
| UI visibility | Session type not shown | Shown in title bar and System Info banner |

---

### 3. Default Browser Auto-Detection

v1.0 defaulted every new app to `edge`. v2.0 reads your system default browser via `xdg-settings`, `mimeapps.list`, or `gio mime` and uses that as the starting selection. You can still override it per-app.

---

### 4. Expanded Browser Support

Two new browsers are now fully supported. Ungoogled Chromium (native only) is also added.

| Browser | v1.0 | v2.0 |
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

| v1.0 | v2.0 |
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

- **System Info Banner** — shows Display Server, Browsers Found count, and Default browser at the top of the window
- **Title bar subtitle** — now shows the detected session type (e.g. `Appify 2.0.0 • WAYLAND`)
- **Rescan Browsers** — hamburger menu option to re-detect browsers without restarting Appify
- **Restore Default Apps** — hamburger menu option to re-add any missing built-in app entries

---

## Migration Steps: Updating v1.0 PWAs to v2.0

> **Note:** Appify 2.0 reads and migrates `config.json` automatically on first launch. No manual JSON editing is needed. Your browser profile data is stored in `~/.pwa_manager/profiles/` and is never touched — your logins, cookies, and installed extensions are safe.

Repeat the following steps for each PWA you had installed in v1.0.

**1. Open Appify 2.0**
Launch `Appify2_0_0.py`. The System Info banner at the top confirms your display server and default browser were detected correctly.

**2. Select the app**
Use the app dropdown to select the PWA you want to update (e.g. `Xbox Cloud Gaming`).

**3. Verify or change the browser**
The Browser dropdown now shows only browsers detected on your system. Select the same browser you used in v1.0, or switch to a preferred one. If your browser is missing, see [[Troubleshooting](https://claude.ai/chat/7882c3b8-d27a-4ecb-abba-128d3552680c#troubleshooting)](#troubleshooting).

**4. Check Kiosk mode**
Re-enable the Kiosk checkbox if the app had it on in v1.0. Gaming apps (`Xbox Cloud Gaming`, `GeForce NOW`, `Amazon Luna`, `Boosteroid`, `AirGPU`) had this enabled by default.

**5. Check Gamepad / WebHID**
Re-enable the Gamepad checkbox for cloud gaming PWAs. This now applies the full three-flag WebHID configuration.

**6. Check GPU setting**
Re-enable or disable GPU acceleration to match your v1.0 preference.

**7. Click Install**
Click the **Install** button. A new launch wrapper script is generated for your current session type and browser install method, replacing the old v1.0 script.

**8. Verify the desktop shortcut**
Open your application launcher and confirm the shortcut works. The icon and name are unchanged.

**9. Repeat for remaining PWAs**
Repeat steps 2–8 for each other installed PWA.

---

## How to Find Your v1.0 App Settings

If you can't remember how a specific app was configured in v1.0, look them up directly from the files below.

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

---

### Per-App Profile Files

Each PWA also has its own `profile.json` for browser and extension overrides:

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

---

### Global Settings (nice, ionice, GPU)

These are stored at the top level of `config.json` and migrated automatically:

```json
"gpu": true,
"nice": 0,
"ionice": 2
```

In the UI these correspond to the GPU checkbox, Nice spinner, and I/O Nice spinner. They apply globally to all app launches.

---

## Config Behaviour Changes

### Default Browser Field

In v1.0 the `"browser"` field in `config.json` was set once and stayed fixed (defaulting to `"edge"` for new apps). In v2.0 this field is **overwritten every time Appify starts**, reflecting your current system default browser. Per-app browser overrides stored in `profile.json` are unaffected.

### Browser `cmd` Field

In v1.0 the `"cmd"` field in each browser's config block stored the resolved binary path (e.g. `"brave-browser-stable"`). In v2.0 this is determined at runtime by `detect_browser_installation()` and the `cmd` field is no longer used for launching. Old `cmd` values in your `config.json` are harmless but ignored for new installs.

### Updated `extra_flags` for Chromium Browsers

The `extra_flags` for Edge, Brave, Vivaldi, Chrome, Chromium, and Ungoogled Chromium have been updated. Old config entries are patched automatically — you will get the new flags without losing any customisations.

| v1.0 | v2.0 |
|---|---|
| `--enable-features=WebHID --ozone-platform-hint=auto` | `--enable-features=WebHID --enable-gamepad-button-axis-events --disable-features=WebHidBlocklist` |

---

## Custom PWAs Added in v1.0

Custom apps added via the **Install Custom** dialog are stored in `config.json` the same way as preset apps. They will appear in the dropdown in v2.0 and can be reinstalled normally.

**If a custom app is missing from the list:**

1. Open `~/.pwa_manager/config.json` and search for your app name.
2. **If found** — it is in config but not showing. Click the **Refresh** button in the UI.
3. **If not found** — the app was not saved to config in v1.0. Recreate it using **Install Custom**. Your browser profile data is still in `~/.pwa_manager/profiles/<slug>/`, so cookies and logins will be preserved once you reinstall.

---

## Extensions

Extension records are stored in `profile.json` and are carried over automatically — no action needed.

Extensions themselves are installed inside the browser profile directory, which Appify never deletes. If your browser profile data is intact (it is), your extensions will still be present when you launch the reinstalled PWA.

**Extension Manager in v2.0:**
- Now uses `detect_browser_installation()` to determine the correct launch command
- If your browser is a Flatpak, the extension manager launches it with `flatpak run <id>` automatically
- Extension preset URLs are unchanged from v1.0

---

## Full Comparison: v1.0 vs v2.0

| Feature | v1.0.x | v2.0.0 |
|---|---|---|
| Browser detection | Hard-coded `cmd` in config | Runtime detection: native / Flatpak / Snap |
| Default browser | Always `edge` for new apps | Auto-detected from system (`xdg-settings`) |
| Wayland support | `ozone-platform-hint=auto` (best-effort) | Full native Wayland flags injected per session |
| Supported browsers | Firefox, Edge, Brave, Vivaldi, Opera | Above + Chrome, Chromium, Ungoogled Chromium |
| Gamepad flags | 1 WebHID flag | 3 WebHID/gamepad flags |
| Config file | `~/.pwa_manager/config.json` | Same path — migrated automatically on startup |
| Profile files | `~/.pwa_manager/profiles/` | Same path — untouched |
| `session_type` in config | Not present | Added automatically on startup |
| `available_browsers` in config | Not present | Added automatically on startup |
| Extension manager | Direct `cmd` launch | `detect_browser_installation()` aware |
| System info banner | Not present | Shows display server, browser count, default |
| Rescan Browsers option | Not present | Hamburger menu option |
| Missing browser on install | Silent failure or wrong binary | Clear error message, install blocked |

---

## Troubleshooting
**Browser updates and Appified app updates**
If your browser says it can't update, close all apps made with Appify, close the main browser, and let it update. 
If your browser still does not update:
- sudo apt update && sudo apt upgrade
- Check the package manager if it is a snap or Flatpak, and update it there
- If your browser was installed with a .deb like Edge, download the newest .deb, and install it with your package manager or gdebi if you have it

**Browser dropdown shows my browser as unavailable**
Your browser may be installed under a different package name. Install the browser first, then click **Rescan Browsers** from the hamburger menu.

**Desktop shortcut launches but browser says 'not found'**
The old v1.0 wrapper script is still in place. Reinstall the app in Appify 2.0 to replace it.

**App won't install: `Error: brave is not installed`**
Appify 2.0 verifies the browser exists before installing. Install the browser, click Rescan Browsers, then reinstall the PWA.

**Wayland apps are blurry or wrongly scaled after update**
Reinstall the PWA. The old wrapper lacked `--ozone-platform=wayland`; the new one adds it automatically.

**Gaming app has no gamepad input after reinstall**
Re-check the **Gamepad** checkbox before clicking Install. The new v2.0 script uses stronger WebHID flags.

**Default browser changed to the wrong browser**
v2.0 reads your system default on every startup. Change the system default via your distro's Settings > Default Apps, then restart Appify. Or simply select your preferred browser in the dropdown before installing each PWA.

**Custom app missing from the v2.0 app list**
Open `~/.pwa_manager/config.json` and confirm the entry is present. If yes, click Refresh. If no, reinstall it via **Install Custom** — your profile data at `~/.pwa_manager/profiles/<slug>/` is still intact.

**`config.json` has an old `cmd` field for a browser**
This is harmless. v2.0 ignores `cmd` and detects the binary at runtime. No manual editing needed.

>**IMPORTANT:** If you realize you can't launch anything, run this command below. Appify makes PWAs from the browser as an engine, so you may have hit the X11 limit. Try closing tabs and Appified apps.

```
lsof -U | awk '{print $1}' | sort | uniq -c | sort -nr | head -20
```

It might give you something like this: 
```
    560 msedge
    294 Discord
    168 dbus-daem
     81 brave
     69 gamemoded
     36 pipewire-
     36 pipewire
     23 dolphin
     22 xdg-deskt
     22 ksmserver
     16 evolution
     15 kded5
     13 DiscoverN
     12 plasmashe
     12 kwin_x11
     10 wireplumb
      9 konsole
      9 kalendara
      9 blueman-a
      8 python

```


---

*Appify Migration Guide — v1.0.x → v2.0.0*
*https://github.com/bobbycomet/Appify*