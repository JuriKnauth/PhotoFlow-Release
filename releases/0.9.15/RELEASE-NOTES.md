# PhotoFlow 0.9.15

Release date: 2026-12-13 (Europe/Berlin)

Overlay and main-menu behavior is easier to escape, slideshow timing pauses cleanly while panels are open, and a handful of couch polish fixes round out **0.9.14**.

## Highlights

- **Click outside to dismiss:** Tapping the dimmed area around the main menu (**F10**) or most overlays closes them the same way **Esc** does, so you are not stuck hunting for a close control.
- **F10 during scan:** **Esc** closes the main menu even while the library catalog is scanning; menu letter shortcuts are handled before global hotkeys.
- **Pause while panels are open:** Opening search, options, help, or similar overlays pauses the slideshow clock and picks up where it left off when you close them.
- **Finer timing:** Slideshow interval accepts fractional seconds (for example `0,5` or `0.5`); the saved config always stores a dot decimal.
- **Photo info:** Smart and classic HUD lines no longer duplicate the same facts on one slide.
- **Motion badge:** The on-slide play marker matches whether a motion clip file is actually present on disk.
- **Optional debug toasts:** A new Options toggle can mirror **error.log** warnings on screen when toast feedback is on—leave it off unless you are diagnosing something.

## Package

- **File:** `PhotoFlow-0.9.15-win-x64.zip` (self-contained win-x64, signed)
- **Integrity:** Compare the zip to `SHA256SUMS.txt` in this folder before you install
- **GitHub asset path (when published):** `releases/download/v0.9.15/PhotoFlow-0.9.15-win-x64.zip`