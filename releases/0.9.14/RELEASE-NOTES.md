# PhotoFlow 0.9.14

Release date: 2026-12-12 (Europe/Berlin)

Guest mode and family-safe playback behave more predictably, with cleaner toasts and stronger tag and History tools for everyday couch use.

## Highlights

- **Guest mode:** Turning guest on or off in Options or with **G** no longer sticks the wrong mode or forces a full library rescan. The full catalog stays cached while guest and normal slideshow paths stay in sync after **Rescan library**.
- **Guest playback:** Back stack and random remaining are kept **per guest vs full** filter. Switching modes does not mix NSFW paths into guest history. Entering guest on an NSFW photo shows a blank slide until you advance; turning guest off restores the previous full-library photo.
- **Toasts:** One animated loading line for library scan (no duplicate scan row stacked on the loading toast).
- **Tag playlists:** Unrated tagged files default to **SFW** for guest filtering; playback unions search index and `tags.json`; clearer empty-playlist toasts when guest hides everything.
- **History:** Bulk **SFW**, **NSFW**, and **Keep** toggles for tag actions; bulk rating helpers on History tabs.

## Package

- **File:** `PhotoFlow-0.9.14-win-x64.zip` (self-contained win-x64, signed)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install