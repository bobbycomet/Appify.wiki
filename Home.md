Welcome to the Appify wiki!

Let's talk about Appify's security.

# ~/.pwa_manager

The **`~/.pwa_manager`** directory is the central data storage location for **Appify**, a Linux tool for creating and managing isolated Progressive Web Apps (PWAs). This hidden folder (located in the user's home directory) ensures complete **profile isolation** and **data persistence** for each PWA, making Appify far more powerful than basic web shortcut tools.

## Purpose
- Stores fully isolated browser profiles for every PWA created with Appify.
- Contains all user-specific data: logins, passwords, cookies, site settings, extensions (with their configurations), cached data, LocalStorage, IndexedDB, and more.
- Enables true multi-account usage, persistent sessions, and seamless data recovery.
- Acts as a portable backup: Copy the entire folder to migrate all PWAs, profiles, and data to a new system.

## Key Features and Behavior
- **Isolation**: Each PWA runs in its own dedicated browser profile, preventing cross-contamination between apps (e.g., separate logins for multiple Gmail or Twitch accounts).
- **Persistence**: Uninstalling a PWA via Appify removes only the desktop shortcut and launcher — the profile data remains intact. Reinstalling the same PWA instantly restores everything (logins, extensions, settings).
- **Cloning**: When cloning an app, the new instance references its own isolated profile (with copied settings like browser choice and extension list), allowing independent data storage.
- **Full Deletion**: Use the "Delete App" option in Appify and select "Delete Profile" to permanently remove the profile and all associated data.
- **Backup/Migration**: To transfer PWAs to another computer, simply copy `~/.pwa_manager` (enable "Show Hidden Files" in your file manager) and paste it into the home directory on the new system.

## Directory Structure
```
~/.pwa_manager/
├── config.json                  # Global Appify configuration (default browser, GPU settings, nice/ionice values, dark mode, etc.)
├── launch.log                   # Debug log for launcher scripts (records executed commands)
├── profiles/                    # Core directory containing one subfolder per PWA
│   └── <slugified-app-name>/    # e.g., gmail, youtube, twitch (slugified version of the app name)
│       ├── profile.json         # Per-PWA metadata (chosen browser, installed extensions list)
│       ├── installed.marker     # Marker file indicating the PWA is installed
│       └── <browser-profile-data>/  # Full browser profile contents (varies by browser)
│           ├── Cookies          # SQLite database for cookies
│           ├── Login Data       # SQLite database for saved passwords/logins
│           ├── Preferences      # JSON file with site settings and preferences
│           ├── Extensions/      # Installed extensions and their data
│           ├── Cache/           # Cached website files
│           ├── Local Storage/   # LocalStorage data
│           └── ...              # Other standard browser profile files (History, Bookmarks if applicable, etc.)
└── scripts/                     # Generated launcher wrapper scripts
    └── pwa-launch-<slug>.sh     # Bash wrappers for launching each PWA with correct flags/profile
```

**Note**: The exact contents inside each profile subfolder mirror a standard Chromium (for Edge/Brave/Vivaldi) or Firefox profile, including encrypted SQLite databases for sensitive data.

## Privacy and Security
- Passwords and sensitive data are stored using the underlying browser's encryption (e.g., tied to your OS keyring or master password in Firefox).
- Profiles are user-local and not shared system-wide.

## Related Files (Outside ~/.pwa_manager)
- `~/.local/share/applications/pwa-<slug>-manager.desktop` → Desktop launchers.
- `~/.local/share/icons/hicolor/512x512/apps/<slug>.png` → Downloaded app icons.

Appify's use of `~/.pwa_manager` provides **native-app-level isolation and persistence** for web apps on Linux, making it ideal for productivity, streaming, cloud gaming, and multi-account workflows.