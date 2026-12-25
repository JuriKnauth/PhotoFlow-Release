# PhotoFlow 1.3.4

Release date: **2026-12-25** (Europe/Berlin)

Signed bugfix on **1.3.3**: couch audio hotkeys with toasts, plus overlay startup preferences that survive cold relaunch.

- **File:** `PhotoFlow-1.3.4-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.4/PhotoFlow-1.3.4-win-x64.zip

## Highlights

**Audio from the couch.** **Shift+M** toggles mute for video and Live Photo audio with a short toast. **Shift+O** cycles how other Windows apps behave during playback (off, mute others, duck others), also with **en/de** toasts.

**Startup overlay prefs.** Cold start no longer overwrites **info overlay at start**, **photo quiz**, **playback position**, or **guest mode** when the app saves modal tab housekeeping. **Shift+I smart info** and overlay settings stay consistent after exit and relaunch.

**Since 1.3.3:** Quieter slideshow neighbor prefetch around videos; README guidance for Windows HEIC/HEIF codecs.

**Since 1.3.2:** History and Options tab loading toasts, Deleted History freeze fix, hybrid duplicate preview and lazy tabs, local caching, and UI work off the main thread.

**Since 1.3.0–1.3.1:** Plain History tab titles, duplicate and History i18n fixes, lazy History overlays, duplicates preview cap, playlist trim and deferred remove, faster modal cold start.

**Since 1.2.x:** Duplicate clusters and export stack, boot and shutdown splashes, playback session save, guest playlist filtering, and History playlist stats.

**Since 1.1.x and 1.0.0:** PFLO binary stores, large-library performance, index-backed random modes, lossless JPEG rotate, search-thumb prune cap, index metadata backup (`.pfmeta.json`), color and tag search, playlists, theater mode, and signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.4-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.4/PhotoFlow-1.3.4-win-x64.zip`