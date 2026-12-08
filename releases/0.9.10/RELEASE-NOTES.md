# PhotoFlow 0.9.10

Release date: 2026-12-08 (Europe/Berlin)

## Highlights

- **Dominant-color search:** In **Search (F7)**, filter photos by color. Pick a swatch or type **#RRGGBB**, set delta E tolerance, and combine with tags and other filters. When a color filter is active, sort by **Closest color**.
- **Colors index:** Search rebuild includes a **Colors** phase (no AI required). Index schema **v7** stores per-photo palettes in `{library}\.photoflow\search-index.db`. **Rebuild the search index** after upgrading to populate Colors.
- **Smart playlists:** Saved color searches (and other saved searches) keep filter state in the session like other smart playlists.

## Package

- **File:** `PhotoFlow-0.9.10-win-x64.zip` (self-contained win-x64, signed)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install