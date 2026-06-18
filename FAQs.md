# Appify – Frequently Asked Questions (FAQ)

## What is Appify?

Appify is a Linux desktop utility that turns any website into a **real, isolated desktop app** using your **already-installed browser**. Each app runs in its own browser profile with its own cookies, logins, storage, and extensions — without Electron, Flatpak sandboxing, or duplicated runtimes.

---

## Is Appify an "advanced" tool?

**To use: no.**

Appify is fully GUI-driven and follows a simple flow:

1. Pick a site (or paste a URL)
2. Choose a browser
3. (Optional) Add extensions
4. Click Install

Installs typically complete in **under one second**.

**Internally: yes.** Appify handles browser detection, profile isolation, Wayland/X11 differences, security hardening, and performance tuning automatically, so users never have to.

---

## How is this different from Chrome/Edge "Install as App"?

Browser PWAs are mostly shortcuts that reuse your **main browser profile**.

Appify creates:

- A **separate browser profile per app**
- **Per-app extensions** (e.g., BTTV only for Twitch)
- **Independent taskbar icons and windows**
- **No shared cookies, history, or telemetry**

This results in true isolation and cleaner workflows.

---

## One-sentence summary

**Appify makes web apps behave like real Linux applications by isolating them correctly, launching them instantly, and staying out of the user's way.**

---

## Will my data be safe?

Yes. All Appify data is stored locally in your home directory at `~/.appify/` (or `~/.pwa_manager/` if you have not yet migrated — see below). Each PWA runs in its own isolated browser profile. Any data is contained entirely within that local profile. No other PWAs — and not even your main browser — can see or access it.

---

## What is the `.appify` directory? I used to have `.pwa_manager`.

In version 2.2.3, Appify's data directory was renamed from `~/.pwa_manager` to `~/.appify`. The migration is **not automatic**. When you first launch 2.2.3, a dialog will ask you to confirm before anything is renamed.

You can also trigger the migration at any time from **hamburger menu → Migrate to .appify**. If you choose Later, Appify keeps working from `~/.pwa_manager` until you decide to migrate. Nothing is deleted automatically.

After migration, some browser extensions may appear disabled. This is a browser limitation caused by the path change, not an Appify bug. Open the extension manager in the affected app's browser and click Repair on any that need it. Ad blockers are most commonly affected.

You may have the ~/.pwa_manager left in your home directory after migrating; just delete it after you confirm the migration is complete. If you have double the apps, one is likely the old ~/.pwa_manager, just look in properties (or edit application), go to the application tab, you will see a box for program. In the program box, you will see the launch command for the .sh file. If you see the .pwa_manager, replace it with .appify, and it will merge with the newer one, so there will only be one .desktop file.

Example: '/home/user/.pwa_manager/scripts/pwa-launch-youtube.sh' change it to '/home/user/.appify/scripts/pwa-launch-youtube.sh'

If you have any other migration issues, go to the Discord and tag me.

---

## What PWAs can be made?

Any website. There are no site restrictions or domain limitations. If it runs in a browser, Appify can appify it.

---

## Does Appify bundle a browser?

No. Appify **never ships or downloads a browser**. It only uses browsers already installed on your system (native, Flatpak, or Snap), such as:

- Firefox
- Chromium
- Chrome
- Edge
- Brave
- Vivaldi
- Opera
- Ungoogled Chromium

This avoids duplicated runtimes and keeps security updates under distro control. If the browser updates, the app updates.

---

## Does Appify use Electron?

No. Appify does not wrap websites in Electron or ship its own Chromium build. All apps run in your real browser with native Wayland/X11 support.

---

## Issues with Flatpaks due to Flatpak sandboxing

**Flatpak Firefox is not recognizing my controller** — Flatpak issue, not Appify's. It cannot be worked around in Appify.

**Flatpak does not show the app icon** — Flatpak issue, not Appify's. It cannot be worked around.

**I get weird screen tears** — If you are using Nvidia and X11, open Nvidia X Server Settings (with sudo), go to X Server Display Configuration, click Advanced, check Force Full Composition Pipeline, then Save to X Configuration File and Apply. This is an X11 issue that cannot be fully worked around in software for all cases.

---

## WebHID issue

**Xbox Xcloud is not seeing my controller** — Use native Firefox; no WebHID is needed. Chromium browsers and XCloud do not work well together with WebHID. This is an Xbox issue, not Appify's.

---

## Is Appify safe to use?

Yes. Appify is designed with a conservative security posture:

- Profile directories are created with **`0700` permissions**
- Config files are written atomically with **`0600` permissions**
- URLs are validated (`http/https` only; `file:`, `data:`, `javascript:` blocked)
- Shell arguments are sanitized and quoted
- Downloaded icons are size-limited, and magic-byte validated
- Backup and import archives are path-traversal checked before any extraction

Appify runs entirely in **user space** and does not require elevated privileges.

---

## Does Appify run background services or daemons?

No. Appify does not install services, daemons, or background processes. It only runs when you launch the Appify GUI or when you start an installed app.

---

## What happens if I uninstall Appify?

Uninstalling Appify removes the application, but **does not delete your app profiles by default**. If you reinstall Appify later, your apps can pick up exactly where they left off. You may manually delete `~/.appify/` if desired.

---

## Can I back up my apps?

Yes, in two ways.

**Per-app backup** backs up a single app's profile, launcher script, icon, and desktop file to `~/.appify/.backup/<app-name>/`. Appify keeps up to 10 timestamped snapshots per app and prunes the oldest when the limit is exceeded. Before backing up, Appify checks for recorded extensions and shows a warning — see below.

**Export All Data** (hamburger menu → Export All Data…, available in v2.2.3+) zips your entire `~/.appify/` directory into a single portable file. This is the recommended method for moving your setup to a new machine. Before the file chooser opens, Appify warns you that extensions cannot be included — see below.

---

## Why don't extensions get backed up or exported?

Browsers store extension data in internal locations tied to the specific browser installation and profile path. Including them in archives risks corruption, freezes, and crashes — and on a different machine, the paths will not match anyway.

This is a browser limitation, not an Appify design choice.

**For per-app backups:** Appify 2.2.2+ detects recorded extensions before backing up and shows a warning dialog listing them by name. You can cancel, remove the extensions, then back up cleanly, or proceed knowing the backup may be unstable.

**For Export All Data:** Appify 2.2.3+ shows a warning before the file chooser opens: "Extensions cannot be exported due to browser limitations. It is recommended to uninstall them before continuing. You will need to reinstall them on the destination machine." You choose Yes to proceed or No to cancel. If you have the apps pinned in the taskbar, remove them before continuing. 

---

## How do I move my entire Appify setup to a new machine?

1. On the source machine: hamburger menu → **Export All Data...**
2. Follow the extension warning — uninstall extensions from app profiles first if you want a clean transfer
3. Choose a save location and export
4. Copy the zip to the new machine
5. On the new machine: hamburger menu → **Import All Data…**
6. Read the warning dialog and click **Choose File…**
7. Select the zip — Appify backs up any existing data first, extracts, and regenerates all launcher scripts for the new machine's session and browsers
8. Reinstall extensions in each app on the new machine

---

## Can I manually add extensions?

Yes. You have two options:

- **Add Custom**: Add an extension via a direct link and assign it a name. This method is tracked by Appify and included in management features.
- **Open Store**: Opens the full tabbed browser UI for that specific PWA instance. You can install extensions directly from the browser's extension store.

Extensions added via **Open Store** are **not** tracked by Appify. If you want Appify to manage and track extensions, use **Add Custom**.

---

## Why did my GUI freeze and force-quit, and now my backup folder has an incomplete backup?

This happens when extensions are present in the profile during backup. Extensions are third-party tools and do not reliably store their state within the browser profile, which can cause the browser to hang when its profile directory is being archived.

Starting in v2.2.2, Appify detects recorded extensions before backing up and warns you with a dialog listing them by name. Cancel the backup, remove the extensions from the browser profile, then back up cleanly. This is because of browser behavior, not Appify.

---

## Does Appify support Wayland?

Yes. Appify detects your compositor (GNOME, KDE, Sway, Hyprland, COSMIC, etc.) and applies the correct Wayland flags automatically. Firefox and Chromium-based browsers receive compositor-appropriate handling.

---

## Is Appify compatible with X11?

Yes. Appify works on both **Wayland and X11** sessions and automatically adapts at runtime.

---

## Does Appify work with controllers and cloud gaming?

Yes. Appify supports WebHID, Gamepad APIs, Kiosk mode, GPU acceleration, and performance tuning (nice / ionice). It includes presets for major cloud gaming platforms.

---

## How fast is Appify?

Typical install times are **well under one second**. The slowest measured install during testing was approximately **0.68 seconds**, thanks to ghost profiles and zero runtime downloads.

---

## Does Appify collect telemetry?

No. Appify does not collect analytics, usage data, or telemetry. Any telemetry comes solely from the browser you choose to run.

---

## Is Appify open source?

Yes. Appify is open source and available on GitHub. Users are encouraged to audit the code, file issues, and contribute.

---

## Why isn't Appify available as a Flatpak?

Flatpak sandboxing interferes with browser detection, extension installation, profile isolation, Wayland/X11 switching, and WebHID and controller support. For these reasons, Appify ships as a native application.

---

## Will Appify support Windows?

A Windows port is in development. The isolation model and browser orchestration are being adapted for Windows environments.

---

## Who is Appify for?

Appify is ideal for Linux users who want real web apps, streamers and VTubers, cloud gamers, developers managing multiple accounts, privacy-conscious users, and Wayland users who want things to just work.

---

## Where can I get help or contribute?

- **GitHub Issues:** bug reports and feature requests
- **Discord:** community support and discussion
- **Patreon / Ko-fi:** early builds and project support

---

## Why is my Discord PWA not sending system notifications?

You need to enable notifications inside the **instance browser settings**, not your main browser.

1. Use **Open Store** to open the tabbed browser view for that PWA instance
2. Go to the browser's settings
3. Enable **System Notifications** (or equivalent)
4. Fully close **both** the tabbed instance and the PWA instance

The setting will only apply after both are closed and relaunched.

---

## Why is YouTube saying "Content unavailable"?

This is not caused by Appify. YouTube actively fights ad blockers and content-modifying extensions. To diagnose, check whether the video plays with extensions disabled, or press **F5** to refresh. If the issue is extension-related, wait for the extension to update. Appify does not control or modify extension behavior.

---

## How much disk space do PWAs created by Appify use?

It depends entirely on what the site does and which extensions are installed.

During testing, Appify PWAs ranged from:
- ~27 MB (e.g. Gmail with no extensions)
- Up to ~1.8 GB (e.g., Twitch or Kick with ~3 extensions)

This range is normal for fully isolated browser profiles. 17 apps in total — including heavy hitters like YouTube, Kick, two anime sites, and Twitch, all active, came out to approximately 6.8 GB combined. That is for all 17 apps together, not individually.

**Why this is considered normal:** Appify PWAs are real browser instances with real profiles, not shortcuts or wrappers. Disk usage reflects cached media, IndexedDB and localStorage, WASM modules, and extension data. Appify intentionally avoids profile deduplication hacks, shared cache tricks, or unsafe extension copying — those approaches risk data corruption, crashes, or privacy leaks.

You can now see the exact profile size for any installed app directly below the app dropdown in the main window.

---

## What is the RAM usage?

Google Docs uses only 300–500 MB, depending on whether you have add-ons.

YouTube took up 1–1.2 GB of RAM with 2 extensions (SponsorBlock, Pie AdBlock). Twitch took up 1.3–1.5 GB of RAM with 4 extensions (Pie AdBlock, 7TV, BetterTTV, FrankerFaceZ). This is on par with average browser tab behavior. Extension scripts are the primary driver of RAM growth.

---

## Compared to Electron wrappers

No 100–300 MB duplicated runtime per app, lower total footprint for multiple sites. Some Electron apps can use up to 4 GB of RAM alone. Appify apps are real browser profiles, not bundled Chromium instances.

---