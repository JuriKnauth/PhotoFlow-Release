# PhotoFlow 1.3.5

Release date: **2026-12-26** (Europe/Berlin)

Signed bugfix on **1.3.4**: startup scan confirmation, library hygiene, Options responsiveness, and idle Task Scheduler registration.

- **File:** `PhotoFlow-1.3.5-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.5/PhotoFlow-1.3.5-win-x64.zip

## Highlights

**Startup and scan.** Confirming a heavy library scan before the main window is shown no longer crashes. Scans skip AppleDouble `._*` sidecar files so they do not clutter the catalog or logs.

**Library hubs and roaming.** **Favorites**, **ToDelete**, and **Export** hub folders are created when you set up a library. If roaming PFLO store files are missing, the app loads safe empty defaults instead of failing.

**Options performance.** Fewer refresh loops while playback is running. When **Start with random** is on, you can **reshuffle random remaining** from Options. **Trim missing files** removes catalog entries that point at deleted files without a full rescan. **config.json** is written on close only, with debounced interval save, and opening or quitting Options is faster.

**Idle launch.** Task Scheduler registration for idle fullscreen slideshow works with spaced install paths and long command lines.

**Since 1.3.4:** **Shift+M** / **Shift+O** couch audio hotkeys with toasts; overlay startup prefs survive cold relaunch.

**Since 1.3.3:** Quieter slideshow neighbor prefetch around videos; README guidance for Windows HEIC/HEIF codecs.

**Since 1.3.2:** History and Options tab loading toasts, Deleted History freeze fix, hybrid duplicate preview and lazy tabs, local caching, and UI work off the main thread.

**Since 1.3.0–1.3.1:** Plain History tab titles, duplicate and History i18n fixes, lazy History overlays, duplicates preview cap, playlist trim and deferred remove, faster modal cold start.

**Since 1.2.x:** Duplicate clusters and export stack, boot and shutdown splashes, playback session save, guest playlist filtering, and History playlist stats.

**Since 1.1.x and 1.0.0:** PFLO binary stores, large-library performance, index-backed random modes, lossless JPEG rotate, search-thumb prune cap, index metadata backup (`.pfmeta.json`), color and tag search, playlists, theater mode, and signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.5-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.5/PhotoFlow-1.3.5-win-x64.zip`