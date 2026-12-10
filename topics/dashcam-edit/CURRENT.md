# dashcam-edit: current state

_Last updated: 2026-12-10_

MOVE dashcam SD-card pipeline: hyperlapse drives, route overlays and DaVinci Resolve day timelines.

- **Project folder:** `C:\Users\User\Videos\MOVE_Edit`, with the user guide `INSTRUCTIONS.md`.
- **Source:** the dashcam SD card, usually at `D:` (FAT32, full).
  - First card: 1,653 clips, about 18 h of footage, drives from 28 Nov to 8 Dec 2026, 43 sessions.
- **Automation:**
  - Startup shortcut "MOVE Dashcam Watcher" runs `pipeline\sd_watcher.ps1`, which runs `run_pipeline.sh`.
  - Claude plugin `dashcam-kit@local-workflows` (in `C:\Users\User\claude-plugins\plugins\dashcam-kit`) adds a SessionStart status hook, a PostToolUse hook that re-renders overlays after `routes.csv` edits, and the skills `dashcam-edit` and `dashcam-routes`.
- **Resolve:** DaVinci Resolve 21 free. The launcher is in `%APPDATA%\...\Fusion\Scripts\Utility\MOVE_Build_Project.lua`.
- **Tools:** ffmpeg 9.1 (winget Gyan.FFmpeg), Git Bash, Edge headless for the titles.
- **Camera clock:** 6 h ahead of local time (`CLOCK_AHEAD_MIN=360`), measured against the Google Timeline export; sunsets agree.

## Open items
- [x] First card processed (10 Dec 10:27): 43 hyperlapse clips (15 GB), 38 route overlays (13 GB), 9 day timelines. All lengths and files verified.
- [x] Resolve build history: run 1 failed (no dofile: launcher made self-contained). Run 2 crashed (ImportMedia results include plain numbers: now filtered with `objs()`). Runs 3 and 4 below.
- Details: [2026-12-10 handoff](2026-12-10-resolve-launcher-music.md).
- [x] Run 3 (13:45, project "MOVE Dashcam 28 Nov - 8 Dec 2026 (4)"): no script error, and all 9 FCPXML imports started, according to ResolveDebug.txt. Menu scripts have no `io` either, so `last_build_log.txt` is never written and the output is only in Workspace > Console. 17 "Failed to read frame 0:0" warnings are thumbnail timeouts. Still need a screenshot to confirm V2 overlays, A1 music, dissolves, framing and grade. Projects (1) to (3) may still exist.
- [x] The run 3 screenshot (01 Dec) showed V1 drives, A1 music (16:39:22, correct) and markers OK, but **no V2 track**: the route titles were never placed (AddTrack or AppendToTimeline failed silently). Fix: generate.sh now writes each overlay into the FCPXML as a connected clip (`lane="1"`, `offset` = the parent piece's source start), and the builder imports the overlays before the timeline (`sourceClipsFolders = {bin, ovBin}`). The API placement only runs if V2 is empty. All 9 FCPXML parse; overlay durations equal the .mov frame counts.
- [x] Run 4 (14:30, project "MOVE Dashcam 28 Nov - 8 Dec 2026", old ones deleted): no script errors, 9 FCPXML imported, 05 Dec has 11 V1 clips plus A1 music (35:43:29). The viewer shows the ROYSAMBU → KAJIADO HUD composited with transparency, the dashboard hidden by the zoom. **The connected-clip overlay approach works.** V2 was not visible in the track panel in the screenshot (probably scrolled); dissolves not yet seen up close.
- [ ] Optional next: name the 21 unnamed drives, adjust TILT if there is too much sky.
- Exports: the user exports from the Deliver page to `OneDrive\Documentos\Exports` (05 Dec: 1080p30, 7.5 Mbps, fine; YouTube "SD" was just processing). Advised: 4K upload at 45 Mbps, and a folder outside OneDrive.
- [x] Photos: `pipeline/photos.sh <folder> <name> [secs] [label]` turns photos into framed cards (right side, theme style, fades) in one ProRes 4444 alpha clip. The 40 photos from `OneDrive\Documentos\Gallery\Pics Axe` for 04 Dec are in `overlays/photos_20261204.mov` (4800 frames, 4 s each, meant for 1:30, inside drive 8 which runs 1:25 to 6:35). Composited preview checked.
- [ ] User: place it with F12 at 01:01:30:00 on the 04 Dec timeline, then re-export 04 Dec (the 4K export in progress does not include the photos).
- [ ] User: name the drives the phone did not track (1, 7, 8 Dec and parts of 4 Dec) in `routes.csv`, and check the "likely" ones (see the note column). Other drives were pre-filled from Google Timeline.
- [ ] Optional: back up the SD card's originals before the camera records over them.
- Music: 25 songs → one crossfaded, loudness-matched soundtrack per day (`pipeline/music.sh` → `music_beds/`), placed on A1 by the Resolve script.
