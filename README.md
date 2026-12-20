<p align="center"><img src="icon.png" width="96" alt="ScreenSplit icon"></p>

# ScreenSplit

A speedrun timer with an autosplitter that **watches the screen**. There are no game hooks, memory reading or scripts. You show it what to look for (a "Level clear" banner, a loading screen, a line of text) and it splits, starts, resets and removes loads by itself, in any game.

<p align="center">
  <img src="images/timer.png" width="220" alt="The ScreenSplit timer mid-run: splits with deltas, game time, info tiles including the world record, and a green status pill showing the autosplitter sees the game">
  &nbsp;
  <img src="images/editor-test.png" width="520" alt="The autosplit profile editor: a live preview of the game with the regions it watches, and a test run log of the start, splits and load removal">
</p>

## Download

**[⬇ Latest release](https://github.com/Ozmao/screensplit-releases/releases/latest)**

### Windows

Download `ScreenSplit.exe`.

- A single file with nothing to install. It needs Windows 10 (version 2004 or newer) or Windows 11, 64-bit.
- **It updates itself** from version 0.8.0 on. When a new version is out, the timer offers it, and one click installs it and restarts. It never asks during a run. If you have an older version, download the latest one here once.
- The exe isn't code-signed yet, so Windows SmartScreen may warn the first time. Click **More info → Run anyway**.
- Settings are kept in `%APPDATA%\ScreenSplit`, and your games and splits in `Documents\ScreenSplit`.

### Linux (new)

Pick the package for your distro. Splits, autosplitters and `.screensplit` files are the same as on Windows.

- **Debian / Ubuntu:** download the `.deb`, then run `sudo apt install ./ScreenSplit_*_amd64.deb`.
- **Fedora:** download the `.rpm`, then run `sudo dnf install ./ScreenSplit-*.x86_64.rpm`.
- **Anything else (Arch, CachyOS…):** download the `.AppImage`, make it executable (`chmod +x`) and run it. For text conditions, also install Tesseract's English data (`sudo pacman -S tesseract-data-eng` on Arch). It needs glibc 2.39 or newer.
- **It updates itself** from version 0.9.1 on, like the Windows version. The AppImage replaces itself; the `.deb` and `.rpm` ask for your password once, through the system dialog, to install the new package. If you have 0.9.0, install the latest package over it once.
- On Wayland, apps can't grab keys, so bind your split key in your compositor to `screensplit ctl startorsplit`. The other commands are `reset`, `undo`, `skip` and `togglepause`. With the AppImage, use its path instead of `screensplit`. Controller buttons work anywhere.
- For a game that only runs on Wayland, pick the whole monitor as the capture and play fullscreen or borderless.
- The newest Linux packages are in [0.9.6](https://github.com/Ozmao/screensplit-releases/releases/tag/v0.9.6); later releases are Windows only for now.
- The Linux version hasn't been tried on many real setups yet. Please [report](https://github.com/Ozmao/screensplit-releases/issues) anything that doesn't work.

## What it does

- **Screen-based autosplitting:** match an image, read text (OCR) or detect loading screens (as many kinds as the game has), with several possible reasons per split. Image matching checks the picture's shape as well as its colours, so dark scenes and fades don't pass for a load screen. Splits are timed from the frame where the change appeared.
- **Finds load screens for you:** black screens and frozen pictures need no picture at all, and **Find load screens** watches you play and suggests what to pause on.
- **Split by hand, set it up later:** when you split by hand, the last 2 seconds are kept so you can pick the right frame in the editor afterwards.
- **Works when anti-cheat gets in the way:** if a game's window can't be captured, watch the whole screen instead.
- **Easy setup:** freeze the last 10 seconds and scrub back to grab the exact frame, get a suggested threshold, and use a test run that logs every split and why.
- **A full timer:** PB, golds, sum of best, attempt history, Real Time and Game Time (or both at once).
- **Shareable autosplitters:** one `.screensplit` file holds a game's whole autosplitter. Double-click it and it's ready to run.
- **Compare against** PB, best segments, average segments or your latest run, with info tiles under the timer (best possible time, current pace, possible time save and more).
- **Crash recovery:** if the PC or the timer crashes mid-run, continue the run on the next start.
- **Analysis:** averages, consistency and resets for every segment, charts of your runs, and a summary after each run.
- **OBS overlay you lay out yourself:** a browser source with a live preview window in ScreenSplit; drag the elements into place and right-click them for more.
- **speedrun.com:** compare against the world record and see the category's rules next to the game.
- **Works with LiveSplit:** import your `.lss` splits, or export back to `.lss`.
- **Hotkeys on keyboard or controller:** Xbox, PlayStation, Switch Pro and most others work while the game has focus.
- **Sounds:** optional sound files for the start, gold, ahead and behind splits, the finish and a new PB.
- **Make it yours:** nine timer window styles (cards, glass, minimal, compact, classic, neon, retro, outline and focus), show or hide each part of the window, and put your own picture behind it.
- **Just a timer when you want one:** turn splits off and it's a small window with only the clock.
- **Stream-ready:** the oz-ui themes, plus a chroma-key mode for OBS. Set the text size, colour and a solid outline so the timer stays readable even under a strong chroma key.

## A closer look

**Setting up an autosplit.** Drag a box over what to look for and capture it. The live score and a suggested threshold show whether it will work.

<p align="center"><img src="images/editor-image.png" width="760" alt="An image condition on a game's title logo: the region outlined on the live preview, its captured reference, threshold, live score 1.000 and the suggested threshold"></p>

**Reading text.** Text conditions use the OCR built into Windows (Tesseract on Linux), and show you what it reads.

<p align="center"><img src="images/editor-text.png" width="760" alt="A text condition on a LEVEL COMPLETE banner, with the cleaned-up image the OCR sees and its reading"></p>

**Your OBS overlay.** Lay it out in ScreenSplit and add it to OBS as a browser source.

<p align="center">
  <img src="images/overlay-editor.png" width="380" alt="The OBS overlay layout window with the elements placed on a 1920 by 1080 canvas">
  <img src="images/overlay.png" width="380" alt="The overlay on top of a game, as OBS shows it">
</p>

**Analysis.** Every segment's PB, gold, average and consistency, and charts of your runs.

<p align="center">
  <img src="images/analysis.png" width="380" alt="Analysis of each segment with a chart of every time one segment was run">
  <img src="images/analysis-runs.png" width="380" alt="Finished runs and the PB over time, and one run broken down segment by segment">
</p>

<sub>The game in the autosplit screenshots is a made-up demo, Block Quest. The run is a sample Celeste Any% file, with the world record live from speedrun.com.</sub>

## Getting started

Read **[HOW-TO-AUTOSPLIT.md](HOW-TO-AUTOSPLIT.md)** to set a game up from scratch, with a screenshot for each step. A copy is attached to every release too; read it here to see the pictures.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Ozmao/screensplit-releases/issues).
