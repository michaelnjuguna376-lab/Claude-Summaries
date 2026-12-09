# dashcam-edit: current state

_Last updated: 2026-12-09_

MOVE dashcam SD-card pipeline: hyperlapse drives, route overlays and DaVinci Resolve day timelines.

- **Project folder:** `C:\Users\User\Videos\MOVE_Edit`, with the user guide `INSTRUCTIONS.md`.
- **Source:** the dashcam SD card, usually at `D:` (FAT32, full).
  - First card: 1,653 clips, about 18 h of footage, drives from 28 Nov to 8 Dec 2026, 43 sessions.
- **Automation:**
  - Startup shortcut "MOVE Dashcam Watcher" runs `pipeline\sd_watcher.ps1`, which runs `run_pipeline.sh`.
  - Claude plugin `dashcam-kit@local-workflows` (in `C:\Users\User\claude-plugins\plugins\dashcam-kit`) adds a SessionStart status hook, a PostToolUse hook that re-renders overlays after `routes.csv` edits, and the skills `dashcam-edit` and `dashcam-routes`.
- **Resolve:** DaVinci Resolve 21 free. The launcher is in `%APPDATA%\...\Fusion\Scripts\Utility\MOVE_Build_Project.lua`.
- **Tools:** ffmpeg 9.1 (winget Gyan.FFmpeg), Git Bash, Edge headless for the titles.
- **Camera clock:** about 5 h 45 min ahead of local time (estimated from sunsets; not confirmed).

## Open items
- [ ] First card: the hyperlapse render was still running on 9 Dec, expected to finish around 01:30. After that, start the watcher (it runs generate and overlays), then verify.
- [ ] User: run Workspace > Scripts > MOVE_Build_Project in Resolve, then check `scripts\last_build_log.txt`. The FCPXML import, CDL, TILT sign and alpha-mode settings have not yet been checked in Resolve.
- [ ] User: fill in the from/to towns in `routes.csv`, or provide a Google Timeline export to confirm the clock offset.
- [ ] Optional: back up the SD card's originals before the camera records over them.
