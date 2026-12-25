# PhotoFlow 1.3.2

Release date: **2026-12-24** (Europe/Berlin)

Signed bugfix and responsiveness build on **1.3.1**: History and Options stay responsive on large libraries, with lazy tabs, hybrid previews, local caching, and background threading.

- **File:** `PhotoFlow-1.3.2-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.2/PhotoFlow-1.3.2-win-x64.zip

## Highlights

**History and Options tabs.** A loading toast appears when you switch tabs so the window does not look frozen while data loads.

**Deleted History.** Organizer prune and flush work runs off the UI thread so opening **Deleted** and other heavy History paths no longer freezes the app.

**Duplicates and workload.** **Duplicates** and related tabs show a **hybrid preview** (first 50 clusters) with **Load all** when you need the full set. Tabs build **lazily** on first visit instead of at panel open.

**Performance.** **Local caching** on hot paths (search HUD, playback sort dates, lazy hydration) and **background threading** for Stats folder scans, Stars filter refresh, and Options tab bodies cut repeated work on large libraries.

**Since 1.3.1:** History tab titles use plain labels (no live counts in the tab chrome), plus duplicate and History i18n fixes.

**Since 1.3.0:** Lazy History tabs, duplicates preview cap, playlist trim and deferred remove, faster modal cold start.

**Since 1.2.x and 1.1.x:** Duplicate cluster export, boot and shutdown splashes, playback session save, PFLO binary stores, lossless JPEG rotate, search-thumb prune cap, and everything from **1.0.0** (index metadata backup, color and tag search, playlists, signed Windows install, publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.2-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.2/PhotoFlow-1.3.2-win-x64.zip`