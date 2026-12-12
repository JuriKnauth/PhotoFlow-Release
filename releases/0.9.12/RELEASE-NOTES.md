# PhotoFlow 0.9.12

Release date: 2026-12-11 (Europe/Berlin)

Faster return visits to your library, clearer help for when a full rescan is optional, and smoother theater and backup workflows. Same offline library and signed Windows zip as before.

## Highlights

- **Library cache:** Startup can resume from `catalog-cache.json` when your library folders still match, even if `state.json` is missing. Saved config keeps **absolute** library paths so the cache key stays stable.
- **Help and README:** Docs now describe **Rescan library** as an opt-in action instead of implying a full scan every launch.
- **Theater:** Typing in the search panel no longer steals theater hotkeys while the panel is open.
- **Work backup:** Multi-select import runs as an ordered queue with progress toasts so you know where you are.
- **Help:** In-app **Get Started** intro and highlights in English and German.
- **Options:** Theater fullscreen toggle and a cleaner search color row layout.

## Package

- **File:** `PhotoFlow-0.9.12-win-x64.zip` (self-contained win-x64, signed)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install