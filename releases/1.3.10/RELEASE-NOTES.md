# PhotoFlow 1.3.10

Release date: **2026-12-29** (Europe/Berlin)

Signed bugfix on **1.3.8**: in-app **Run updater**, updater scripts inside the gift zip, Help Legal trusted-sources note, and quieter **error.log** when operational toasts fire.

- **File:** `PhotoFlow-1.3.10-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.10/PhotoFlow-1.3.10-win-x64.zip

## Highlights

**Run updater (in app).** **Help → About → Check for updates** still compares your build to `latest.json`. When a newer release exists, choose **Run updater** to start the shipped script, exit PhotoFlow, download the signed zip, verify SHA-256, and replace files. **Download** in the browser still works (**en/de**).

**Updater scripts in the package.** Every signed zip includes **`PhotoFlow\scripts\Update-PhotoFlow.cmd`** and **`.ps1`** next to **PhotoFlow.exe** (alongside idle-launch scripts). Handout users can double-click the `.cmd` without a separate source checkout.

**Help, Legal.** Sixth note: only add libraries and open media from sources you trust.

**Since 1.3.8–1.3.6:** Standalone updater in source tree, in-app update check, safer metadata reads.

**Since 1.3.5–1.2.x:** Startup, Options, idle launcher, History, duplicates, boot splashes, guest filtering.

**Since 1.1.x and 1.0.0:** PFLO binary stores, search, playlists, signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.10-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.10/PhotoFlow-1.3.10-win-x64.zip`