# PhotoFlow 0.9.13

Release date: 2026-12-11 (Europe/Berlin)

Smoother startup after upgrades, a friendlier History panel, and a tag playlist picker that stays useful even when the search index is catching up.

## Highlights

- **Startup and library:** Catalog cache and playback survive exe updates; startup resumes from cache when `state.json` drifts but folders still match, with clearer scan logging.
- **Loading:** One animated loading toast while library scan or search panel work runs in the background.
- **History:** **This photo** tab scroll and clipping fixes; **Insert** opens **This photo**; **Stats** tab order polish; stronger filters on **Manual edits**; play-by-tag shortcuts from History.
- **Tag playlists (P):** Per-tag rows show assignment counts even when the search index lags `tags.json`; system Play rows reordered; **Deleted** playlist removed from the picker.
- **Backup:** **Archive journal** by cutoff date exports a dated `.pfwork` slice.
- **F10 menu:** Gutterless scroll so content is not cropped beside the scrollbar.
- **New installs:** **Info overlay**, **smart info**, and **Always start playing** on by default.
- **Help:** **Getting started** steps in **Start here** (EN/DE); missing strings fixed; help intro no longer shows a raw localization key.
- **About:** Brand header alignment in Help **About**.

## Package

- **File:** `PhotoFlow-0.9.13-win-x64.zip` (self-contained win-x64, signed)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install