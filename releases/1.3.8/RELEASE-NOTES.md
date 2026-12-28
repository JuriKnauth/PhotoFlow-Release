# PhotoFlow 1.3.8

Release date: **2026-12-28** (Europe/Berlin)

Signed bugfix on **1.3.7**: standalone updater scripts for gift and handout installs, plus everything from **1.3.7** manual update checks and **1.3.6** metadata reads.

- **File:** `PhotoFlow-1.3.8-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.8/PhotoFlow-1.3.8-win-x64.zip

## Highlights

**Standalone updater (source repo).** For users who received an older zip from family, the private source tree and release handouts include **`Update-PhotoFlow.cmd`** and **`Update-PhotoFlow.ps1`** under `scripts/public/`. Double-click the `.cmd` file to download the latest signed build from this repository, verify SHA-256, and replace the install folder—no developer setup required.

**Check for updates (in app).** **1.3.7** added **Help, About → Check for updates** against `latest.json` here (**en/de**).

**Since 1.3.6:** Metadata reads skip AppleDouble `._*` sidecars, non-media paths, and corrupt headers before MetadataExtractor.

**Since 1.3.5–1.3.4:** Startup confirm fix, Options perf, idle launcher, mute/duck hotkeys, overlay prefs survive relaunch.

**Since 1.3.3–1.2.x:** Prefetch, History lazy tabs, duplicates stack, boot splashes, guest filtering, theater mode.

**Since 1.1.x and 1.0.0:** PFLO binary stores, search, playlists, signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.8-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.8/PhotoFlow-1.3.8-win-x64.zip`