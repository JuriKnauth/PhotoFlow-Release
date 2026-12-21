# PhotoFlow 1.1.2

Release date: **2026-12-21** (Europe/Berlin)

Signed bugfix build on **1.1.1**: lossless JPEG rotation keeps full frames and motion-photo video tails, and search thumbnail caches are pruned on index rebuild or reset with a 12k cap per library.

- **File:** `PhotoFlow-1.1.2-win-x64.zip`
- **Download URL:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.1.2/PhotoFlow-1.1.2-win-x64.zip

## Highlights

**Lossless JPEG rotate.** **C** / **Shift+C** on `.jpg`/`.jpeg` uses libjpeg-turbo lossless transforms without re-encoding at lower quality. Images are not trimmed to a smaller crop. Motion-photo MP4 tails stay attached.

**Search thumbs.** After a search index rebuild or reset, stale files under each library's `search-thumbs` folder are removed. The cache keeps at most **12,000** thumbnails per library.

**Build fix.** Local scratch folders no longer break the default SDK compile glob.

**Everything from 1.1.1, 1.1.0, and 1.0.0 still applies:** **state.pfs** playback state, guest filter compaction, empty-library **Pictures** default, scan confirm, PFLO binary stores, large-library performance, color and tag search, playlists, guest filters, work and index metadata backup, theater mode, and signed Windows install (publisher **PhotoFlow-Public**).

## Package

- **File:** `PhotoFlow-1.1.2-win-x64.zip` (self-contained win-x64, signed, about 131 MB)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path (when published):** `releases/download/v1.1.2/PhotoFlow-1.1.2-win-x64.zip`