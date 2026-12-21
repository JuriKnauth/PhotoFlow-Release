# PhotoFlow 1.1.1

Release date: **2026-12-21** (Europe/Berlin)

Signed gift build after **1.1.0** and **1.0.0**: playback state moves to compact **state.pfs**, guest filter stashes shrink, a full reset can leave an empty library with **Pictures** as default, heavy scans ask before they run, duplicate rapid clicks on heavy controls are ignored, and closing **Options** no longer flashes the main menu.

- **File:** `PhotoFlow-1.1.1-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.1.1/PhotoFlow-1.1.1-win-x64.zip

## Highlights

**Playback state (state.pfs).** Shuffle, mode, stash, and related fields live in a PFLO **`state.pfs`** file beside your library with automatic migration from legacy JSON.

**Guest filters.** Guest-safe and full-library slideshow filter toggles store in a compact form inside **`state.pfs`**.

**Fresh library.** After a full catalog wipe, startup can defer the first scan, default new installs to your **Pictures** folder, and keep launch playback predictable.

**Heavy actions.** Library rescan and search rebuild show a confirm dialog with an estimate before work starts. The same heavy button cannot fire twice in quick succession.

**Couch polish.** Closing **Options** (and similar child panels) reopens the **F10** menu without a visible close-then-open flash.

**Everything from 1.1.0 and 1.0.0 still applies:** PFLO binary stores, large-library performance, index-backed random modes, color and tag search, playlists, guest filters, work and index metadata backup, theater mode, and signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.1.1-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path (when published):** `releases/download/v1.1.1/PhotoFlow-1.1.1-win-x64.zip`