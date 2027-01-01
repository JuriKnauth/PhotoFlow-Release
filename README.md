# PhotoFlow

**Newest signed build:** **1.3.13** (January 2027)  
**This repository:** https://github.com/JuriKnauth/PhotoFlow-Release  
**Download:** https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.13/PhotoFlow-1.3.13-win-x64.zip

Signed Windows builds and release notes live here. Application source and issues: [github.com/juriknauth/PhotoFlow](https://github.com/juriknauth/PhotoFlow).

## What is PhotoFlow?

PhotoFlow is a fullscreen photo slideshow for Windows, built for the couch and the TV. Use a keyboard, a media remote, or the on-screen menus to browse folders on your PC or NAS. There is no account, no upload step, and no cloud: your library stays on your machine.

Theater mode fills the screen with your photos, keeps the cursor out of the way, and is meant for an HTPC or a PC hooked to the living-room display. Organize favorites, tags, and guest-safe filters, build playlists, and search by color or text without sending images anywhere.

**Downloads:** [1.3.13](releases/1.3.13/) (January 2027). Previous signed builds: [1.3.11](releases/1.3.11/), [1.3.10](releases/1.3.10/), [1.3.8](releases/1.3.8/), [1.3.7](releases/1.3.7/), [1.3.5](releases/1.3.5/), [1.3.4](releases/1.3.4/), [1.3.3](releases/1.3.3/), [1.3.2](releases/1.3.2/), [1.1.2](releases/1.1.2/), [1.1.1](releases/1.1.1/), [1.0.0](releases/1.0.0/), [0.9.17](releases/0.9.17/), [0.9.16](releases/0.9.16/), [0.9.15](releases/0.9.15/), [0.9.14](releases/0.9.14/), [0.9.13](releases/0.9.13/), [0.9.12](releases/0.9.12/), [0.9.11](releases/0.9.11/), [0.9.10](releases/0.9.10/). Zip files are large GitHub Release assets (about 130 MB each); checksums and notes are always in this repo under `releases/<version>/`.

## What you can do

- **Slideshow your way:** Random or sorted playback, pause on a photo, zoom and pan, interval on the fly, and resume where you left off.
- **Theater and multi-monitor:** Pick which display runs the slideshow; other screens can stay black, mirror the show, or show the desktop.
- **Search (F7):** Filter by tags, dates, ratings, and text. Dominant-color search: pick a swatch or type `#RRGGBB`, set color tolerance, and sort by closest match (rebuild the search index after upgrading to fill the Colors index).
- **Tag playlists (P):** Open the playlist picker, choose a tag, and play every photo with that label; guest and rating filters still apply.
- **Playlists and smart lists:** Saved searches and custom lists from the main menu; overlap with the main library when you are done.
- **Organize from the couch:** Favorites, stage delete, **keep** (hide from main rotation), rotate and save JPEGs, guest SFW/NSFW labels, and history panels (Shift+H).
- **Work backup and replay:** Export your edits to a small `.pfwork.json` file and import on another copy of the same library (Options, Backup); review pending changes before applying.
- **Index metadata backup (1.0.0):** Export or import offline place names, dates, location cache, and optional stats as `.pfmeta.json` (Options, Backup), with preview before apply.
- **OLED and TV care:** Optional screen burn protection gently pulses to black during long pauses or holds.
- **Idle launch:** Start fullscreen after idle time via Windows Task Scheduler (fresh random shuffle; good for a photo frame PC).
- **Motion:** Paired Live Photo clips, GIF, and standalone video when you want movement, not only stills.
- **Plain help by default:** Press **F1** or **H** for tabbed in-app help; turn on **Advanced help** in Options when you want field names and technical detail.
- **Signed Windows build:** Code-signed for easier install on family PCs (see **Install** below if SmartScreen prompts).

## Getting started

1. Download and verify the zip (sections below).
2. Extract the archive and run **Install-Gift.cmd**, or launch **PhotoFlow\PhotoFlow.exe** directly from the extracted folder.
3. On first run, open **Options** and set your photo library folder (or edit `%AppData%\PhotoFlow\config.json` after the app has started once).
4. Press **F1** or **H** for **Start here** help, **P** for playlists, **F7** for search.

## Download for Windows

### 1.3.13 (current signed build)

- **Windows 10 or 11 (64-bit):** [PhotoFlow-1.3.13-win-x64.zip](https://github.com/JuriKnauth/PhotoFlow-Release/releases/download/v1.3.13/PhotoFlow-1.3.13-win-x64.zip) (about 131 MB, self-contained, no separate .NET install)
- **Release notes:** [releases/1.3.13/RELEASE-NOTES.md](releases/1.3.13/RELEASE-NOTES.md)
- **All releases:** [github.com/JuriKnauth/PhotoFlow-Release/releases](https://github.com/JuriKnauth/PhotoFlow-Release/releases)

#### Verify the 1.3.13 download

The expected SHA-256 for `PhotoFlow-1.3.13-win-x64.zip` is in [releases/1.3.13/SHA256SUMS.txt](releases/1.3.13/SHA256SUMS.txt). From PowerShell in the folder where you saved the zip:

```powershell
Get-FileHash .\PhotoFlow-1.3.13-win-x64.zip -Algorithm SHA256
```

Compare the hash to the line in `SHA256SUMS.txt` (the long hex string before the filename).

## Install

1. Download the zip and extract it anywhere you like, for example `Downloads\PhotoFlow-1.1.1` or `Downloads\PhotoFlow-1.0.0`.
2. Run **Install-Gift.cmd** at the top of the extracted folder. It copies PhotoFlow to `%LocalAppData%\Programs\PhotoFlow` and adds a Desktop shortcut. You can also run **PhotoFlow\PhotoFlow.exe** directly without installing.
3. On first launch, set your photo library path in **Options**, or edit `%AppData%\PhotoFlow\config.json` after the app has started once.

This build is **code-signed** (Azure Trusted Signing, publisher **PhotoFlow-Public**). Windows SmartScreen may still show a short "Windows protected your PC" the first time someone downloads from a new link. Choose **More info**, then **Run anyway**, or use the signed install steps above.

**Requirements:** Windows 10 or 11, 64-bit.

## Updates

When a newer version appears on [GitHub Releases](https://github.com/JuriKnauth/PhotoFlow-Release/releases), download that zip, verify the matching `releases/<version>/SHA256SUMS.txt` in this repo, and extract over your install folder or run **Install-Gift.cmd** again. From **1.3.10**, use **Help → About → Check for updates → Run updater**, or double-click **`PhotoFlow\scripts\Update-PhotoFlow.cmd`** inside your install folder. Settings live in `%AppData%\PhotoFlow\`, not inside the install directory.

## Source and support

Application source and issue tracking: [github.com/juriknauth/PhotoFlow](https://github.com/juriknauth/PhotoFlow)

## License

Terms for using and sharing this build: [LICENSE.md](LICENSE.md). In the installed app, open **Help**, then the **Legal** tab for privacy and support links.