# Changelog

User-facing history for signed builds in this repository ( **1.0.0** through **1.3.13** ). Per-release detail: `releases/<version>/RELEASE-NOTES.md`.

## 1.3.13 (2027-01-01)

Idle launch auto-confirms library scan; **Register-IdleLaunch.cmd** in the gift zip; per-monitor DPI overlay layout. Inherits **1.3.11** TV / high-DPI F10 menu fixes. Detail: [releases/1.3.13/RELEASE-NOTES.md](releases/1.3.13/RELEASE-NOTES.md).

## 1.3.11 (2026-12-30)

**F10** main menu layout on TV / high DPI during background rescan; Help and Options scroll tabs resync after UI scale or overlay font changes. Inherits **1.3.10** in-app updater and gift zip scripts. Detail: [releases/1.3.11/RELEASE-NOTES.md](releases/1.3.11/RELEASE-NOTES.md).

## 1.3.10 (2026-12-29)

In-app **Run updater**; gift zip ships **Update-PhotoFlow** under `scripts\`; Help Legal trusted-sources note; operational error toasts also log to **error.log**. Inherits **1.3.8** standalone updater and **1.3.7** check-for-updates. Detail: [releases/1.3.10/RELEASE-NOTES.md](releases/1.3.10/RELEASE-NOTES.md).

## 1.3.8 (2026-12-28)

Standalone **Update-PhotoFlow** script (`.cmd` + `.ps1`) for handout upgrades; inherits **1.3.7** **Check for updates** and **1.3.6** safe metadata reads. Detail: [releases/1.3.8/RELEASE-NOTES.md](releases/1.3.8/RELEASE-NOTES.md).

## 1.3.7 (2026-12-27)

Help **About** **Check for updates** (PhotoFlow-Release `latest.json`); inherits **1.3.6** safe metadata reads. Detail: [releases/1.3.7/RELEASE-NOTES.md](releases/1.3.7/RELEASE-NOTES.md).

## 1.3.5 (2026-12-26)

Startup heavy-scan confirm fix; skip AppleDouble `._*` at scan; hub folders and roaming PFLO defaults; Options reshuffle/trim/close-only config and faster open/shutdown; idle Task Scheduler registration for spaced paths. Detail: [releases/1.3.5/RELEASE-NOTES.md](releases/1.3.5/RELEASE-NOTES.md).

## 1.3.4 (2026-12-25)

**Shift+M** / **Shift+O** mute and duck hotkeys with toasts; cold start no longer clobbers overlay startup prefs (info overlay, quiz, position, guest, smart info). Detail: [releases/1.3.4/RELEASE-NOTES.md](releases/1.3.4/RELEASE-NOTES.md).

## 1.3.3 (2026-12-25)

Slideshow neighbor prefetch skips still decode for video neighbors (quieter logs, less wasted work). Public README adds Windows HEIC/HEIF codec installation guidance. Detail: [releases/1.3.3/RELEASE-NOTES.md](releases/1.3.3/RELEASE-NOTES.md).

## 1.3.2 (2026-12-24)

History and Options tab loading toasts, Deleted History freeze fix, hybrid duplicate preview and lazy tabs, local caching, UI background threading. Detail: [releases/1.3.2/RELEASE-NOTES.md](releases/1.3.2/RELEASE-NOTES.md).

## 1.3.1 (2026-12-23)

History overlay tab headers use plain titles (counts stay inside tabs). Duplicate and History **en/de** strings that were missing from the UI catalog. Integration build; signed zip published with the **1.3.2** line on GitHub.

## 1.3.0 (2026-12-23)

History overlay builds only the tab you open first; **Duplicates** shows up to 50 clusters with **Load all**; custom playlists trim at star-downgrade boundaries; **Shift+−** remove defers until the cycle boundary; modal overlays open on the default tab after restart. Integration build; signed zip published with the **1.3.2** line on GitHub.

## 1.2.2 (2026-12-23)

**History > This playlist** usage stats; guest mode (**G**) filters star and user playlists consistently; boot splash close guard during startup quit. Integration build.

## 1.2.1 (2026-12-23)

Boot and shutdown splashes as normal windows; star playlist playback memory across restarts; **Random (least seen)** in custom playlists; clearer built-in scan skip folders; second instance focuses the running window. Integration build.

## 1.2.0 (2026-12-23)

**History > Duplicates** (byte-hash clusters, compare, linked view counts); playlist **Export** and editable scan excludes; smart info sync across exact copies; QA kit **duplicates** tree. Integration build.

## 1.1.2 (2026-12-21)

Lossless JPEG rotate (full frame, motion photos), search-thumbs prune after index rebuild or reset, 12k cap. Detail: [releases/1.1.2/RELEASE-NOTES.md](releases/1.1.2/RELEASE-NOTES.md).

## 1.1.1 (2026-12-21)

Playback state in **state.pfs**, compact guest filters, empty-library **Pictures** default, confirm before heavy scans, debounced heavy buttons, Options close without F10 flash. Detail: [releases/1.1.1/RELEASE-NOTES.md](releases/1.1.1/RELEASE-NOTES.md).

## 1.1.0 (2026-12-21)

PFLO binary sidecars with migration from legacy JSON; ~200k-library scale (lazy History **Stars**, index-backed random modes, catalog path cache); couch loading toasts and ripple polish; trip-pick star import. Integration tryout; signed gifts from **1.1.1** onward in this repo.

## 1.0.0 (2026-12-19)

Index metadata backup (`.pfmeta.json`), Backup tab labels, Search (F7) polish, offline index places aligned with History Stats. Detail: [releases/1.0.0/RELEASE-NOTES.md](releases/1.0.0/RELEASE-NOTES.md).

---

## Earlier signed builds (0.9.x)

These predate the **1.0.0** public label but remain in `releases/` for checksums and notes.

## 0.9.16 (2026-12-13)

F10 main menu close button moved to top chrome row (no overlap with Search).

## 0.9.15 (2026-12-13)

Overlay dismiss, pause/resume across panels, F10 Esc during scan, fractional interval, HUD and motion badge polish.

## 0.9.14 (2026-12-12)

Guest mode catalog and playback, scan toast dedupe, tag and History bulk edits.

## 0.9.13 (2026-12-11)

Startup resume, History UX, tag **P** picker, defaults and F10 menu polish.

## 0.9.12 (2026-12-11)

Library cache resume, multi-backup import queue, theater and options polish.

## 0.9.11 (2026-12-10)

Search rebuild UX, tag playlists, color wheel; Alt+Enter; toast fixes.

## 0.9.10 (2026-12-08)

Dominant-color search (F7), Colors index schema v7, smart playlist session for saved color searches.