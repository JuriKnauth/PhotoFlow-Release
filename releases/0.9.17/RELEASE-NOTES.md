# PhotoFlow 0.9.17

Release date: 2026-12-16 (Europe/Berlin)

Bugfix / feature build on the **0.9.x** line (not **1.0.0**): smarter place and date metadata in the search index, History **Stats** polish, and a safer HUD location upgrade while you view a photo.

## Highlights

- **History, Stats (en/de):** Library analytics for **Photos by date**, **Photos by place**, and **file types**; clearer place rollups and date coverage including **Unknown date**.
- **Search index, places:** **Resolve place names** in the place breakdown (offline geonames and cache only; no bulk HTTP). **Search, Rebuild index** can still use online geocode when that option is on.
- **Search index, dates:** **Resolve dates** in the date breakdown refreshes index dates from EXIF, filename, and folder rules (offline).
- **HUD, location:** Weak place labels on the current photo can upgrade once via HTTP when **Geocode locations** is on; existing strong offline names stay put.
- **History, file types:** **Test** on an extension rotates through samples; video probe aligned with common MP4 cases.
- **UI copy:** Normalized en/de strings (no em dash or Unicode arrow glyphs in labels).

## Package

- **File:** `PhotoFlow-0.9.17-win-x64.zip` (self-contained win-x64, signed)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path (when published):** `releases/download/v0.9.17/PhotoFlow-0.9.17-win-x64.zip`