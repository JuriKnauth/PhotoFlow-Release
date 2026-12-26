# PhotoFlow 1.3.7

Release date: **2026-12-27** (Europe/Berlin)

Signed bugfix on **1.3.6**: manual update checks from Help, plus quieter metadata reads carried forward from **1.3.6**.

- **File:** `PhotoFlow-1.3.7-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.7/PhotoFlow-1.3.7-win-x64.zip

## Highlights

**Check for updates.** On **Help, About**, use **Check for updates** to compare your build to the public release manifest. When a newer signed zip is available, PhotoFlow opens the download page. A short toast appears while the check runs (**en/de**). Offline or network errors show a failure message without blocking the app.

**Since 1.3.6:** Metadata reads skip AppleDouble `._*` sidecars, non-media paths, and corrupt headers before MetadataExtractor; corrupt images return empty metadata with a one-time trace line instead of noisy exceptions.

**Since 1.3.5:** Startup heavy-scan confirm fix; skip AppleDouble at scan; hub folders and roaming PFLO defaults; Options reshuffle, trim missing files, close-only **config.json**, and faster open/shutdown; idle Task Scheduler registration.

**Since 1.3.4:** **Shift+M** / **Shift+O** couch audio hotkeys with toasts; overlay startup prefs survive cold relaunch.

**Since 1.3.3:** Quieter slideshow neighbor prefetch around videos; README guidance for Windows HEIC/HEIF codecs.

**Since 1.3.2:** History and Options tab loading toasts, Deleted History freeze fix, hybrid duplicate preview and lazy tabs, local caching, and UI work off the main thread.

**Since 1.3.0–1.3.1:** Plain History tab titles, duplicate and History i18n fixes, lazy History overlays, duplicates preview cap, playlist trim and deferred remove, faster modal cold start.

**Since 1.2.x:** Duplicate clusters and export stack, boot and shutdown splashes, playback session save, guest playlist filtering, and History playlist stats.

**Since 1.1.x and 1.0.0:** PFLO binary stores, large-library performance, index-backed random modes, lossless JPEG rotate, search-thumb prune cap, index metadata backup (`.pfmeta.json`), color and tag search, playlists, theater mode, and signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.7-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.7/PhotoFlow-1.3.7-win-x64.zip`