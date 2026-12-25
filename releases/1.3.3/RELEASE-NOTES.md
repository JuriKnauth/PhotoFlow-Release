# PhotoFlow 1.3.3

Release date: **2026-12-25** (Europe/Berlin)

Signed bugfix on **1.3.2**: quieter slideshow neighbor prefetch around videos, plus README guidance for Windows HEIC/HEIF codecs.

- **File:** `PhotoFlow-1.3.3-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.3/PhotoFlow-1.3.3-win-x64.zip

## Highlights

**Slideshow neighbor prefetch.** Prefetch no longer tries to decode still previews for **video** neighbors, so debug logs stay quiet and the app does not waste work on paths that cannot yield a WIC still.

**Windows HEIC/HEIF.** The public README explains which codecs PhotoFlow uses, how to install Microsoft's HEIF extensions, and what to expect when thumbnails or decode still fail.

**Since 1.3.2:** History and Options tab loading toasts, Deleted History freeze fix, hybrid duplicate preview and lazy tabs, local caching, and UI work off the main thread.

**Since 1.3.0–1.3.1:** Plain History tab titles, duplicate and History i18n fixes, lazy History overlays, duplicates preview cap, playlist trim and deferred remove, faster modal cold start.

**Since 1.2.x:** Duplicate clusters and export stack, boot and shutdown splashes, playback session save, guest playlist filtering, and History playlist stats.

**Since 1.1.x and 1.0.0:** PFLO binary stores, large-library performance, index-backed random modes, lossless JPEG rotate, search-thumb prune cap, index metadata backup (`.pfmeta.json`), color and tag search, playlists, theater mode, and signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.3.3-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path:** `releases/download/v1.3.3/PhotoFlow-1.3.3-win-x64.zip`