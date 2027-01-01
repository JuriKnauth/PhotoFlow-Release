# PhotoFlow 1.3.13

Release date: **2027-01-01** (Europe/Berlin)

Signed bugfix on **1.3.11**: idle launch on gift and Program Files installs, plus per-monitor DPI overlay layout from the **1.3.12** tree bump (no separate signed **1.3.12** zip).

- **File:** `PhotoFlow-1.3.13-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.13/PhotoFlow-1.3.13-win-x64.zip

## Highlights

**Idle launch on the TV.** Task Scheduler starts (`--idle-launch`) auto-confirm a full library scan so the slideshow is not blocked by the heavy-op confirm dialog. Grace cancel and boot-splash abort write a line to **error.log**.

**Register idle launch.** Gift and Program Files folders include **`scripts\Register-IdleLaunch.cmd`** (optional minutes, `-Remove`). Unregister succeeds when the scheduled task is already gone. The generated `idle-launch.cmd` starts PhotoFlow with the correct working directory.

**Per-monitor DPI.** Modal tab body caps and F10 menu height estimates include monitor DPI so Help, Options, and History panels scroll instead of clipping. Moving the window across monitors re-runs overlay layout.

**Inherits 1.3.11:** F10 main menu layout on TV / high DPI during background rescan; Help and Options scroll tabs resync after UI scale or overlay font changes.

**Since 1.3.10–1.2.x:** In-app **Run updater**, standalone updater, check for updates, History, duplicates, boot splashes, guest filtering.

**Since 1.1.x and 1.0.0:** PFLO binary stores, search, playlists, signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.13-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.13/PhotoFlow-1.3.13-win-x64.zip`
