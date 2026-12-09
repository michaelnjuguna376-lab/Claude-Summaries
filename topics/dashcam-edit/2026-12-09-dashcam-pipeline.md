---
date: 2026-12-09
topic: dashcam-edit
title: Dashcam SD-card pipeline, Resolve project builder and route overlays
status: in-progress
---

# Dashcam SD-card pipeline, Resolve project builder and route overlays

## Goal
Edit the dashcam footage in D:\MOVE using the best edits and transitions available, and deliver it as a DaVinci Resolve project. The user later added:
- show departure → destination in bold white, at the start of each drive and while it plays, like a lap indicator;
- use a modern font and theme for all text and graphics;
- write instructions, add the hooks and plugins needed, and run everything automatically whenever the SD card is inserted.

## What was done
- Installed ffmpeg 9.1 with winget. Probed all 1,653 clips for duration and brightness.
- Built the pipeline in `C:\Users\User\Videos\MOVE_Edit\pipeline\`:
  - `config.sh`, `probe_clip.sh`, `encode_drive.sh` (every 8th frame, 30 fps, about 8.6× speed, muted);
  - `generate.sh` (FCPXML per day with 1 s Cross Dissolves, `move_data.lua`, `routes.csv`, `work/drives.txt`);
  - `overlays.sh` (Edge renders `graphics/template.html`, ffmpeg animates it into ProRes 4444 with alpha);
  - `run_pipeline.sh` (lock, status.json, toasts), `notify.ps1`, `sd_watcher.ps1`, `install_autostart.ps1`, `refresh_overlays.cmd`.
- Resolve script `scripts\MOVE_Build_Project.lua` runs from Workspace > Scripts. It:
  - creates the project at 1080p30, with one bin per day;
  - imports the FCPXML timelines, falling back to building them through the API without dissolves;
  - applies a 1.5× zoom with TILT -260 and the day/night CDL grade with clip colours;
  - puts the overlays on V2 and adds a marker per drive.
- Plugin `dashcam-kit` added to the local-workflows marketplace and installed (SessionStart status hook, PostToolUse overlay re-render on `routes.csv` edits, skills `dashcam-edit` and `dashcam-routes`).
- Startup shortcut "MOVE Dashcam Watcher" created with -NoStart. The watcher is not running yet, so it doesn't overlap the first render.
- `INSTRUCTIONS.md` user guide written in MOVE_Edit.

## Result / verification
- **Crop and grade:** previewed with ffmpeg on day and night frames. The dashboard is hidden and the haze removed.
- **Overlay:** tested end to end on drive 261204221950 (224 frames, matching the hyperlapse exactly). Composited frames checked: the card fades in, then the HUD shows the moving bar and the percentage.
- **Hooks:** pipe-tested. SessionStart gives valid JSON. PostToolUse stays silent for files other than `routes.csv`.
- **Not verified:** anything inside Resolve (FCPXML import with dissolves, SetCDL, Tilt sign, alpha mode, V2 placement), because the free edition blocks outside scripting. The full-card watcher run is also not verified yet.

## Decisions
- **Hyperlapse pre-render:** chosen instead of retiming 18 h in Resolve, so editing stays light in the free edition.
- **Overlays:** ProRes 4444 at qscale 31 (about 6.7 GB/h). QuickTime Animation was smaller, but Resolve on Windows may not read it.
- **No MCP server:** none is needed. The trigger is a Windows WMI watcher because Claude hooks can't see hardware events.
- **No GPS:** the camera records none. Towns come from `routes.csv`, filled by the user, or a Google Timeline export. Geocoding needs the user's consent.
- **Camera clock:** set as 5 h 45 min ahead (`CLOCK_AHEAD_MIN=345`). Days end at 04:00 local.
- **Short drives:** drives under 90 hyperlapse frames are left off the timelines.

## Open items / next steps
- [ ] Claude: when the render finishes, run `install_autostart.ps1` (starts the watcher, which runs the pipeline on D:) and verify the overlays and data for every day.
- [ ] User: run the Resolve script and send `scripts\last_build_log.txt` or screenshots if anything looks off.
- [ ] User: fill in the from/to towns in `routes.csv`.

## Pointers
- `C:\Users\User\Videos\MOVE_Edit\INSTRUCTIONS.md`, `pipeline\`, `scripts\MOVE_Build_Project.lua`, `routes.csv`
- `C:\Users\User\claude-plugins\plugins\dashcam-kit\`

## Update, later on 9 Dec: Google Timeline routes
- The user provided an Android Timeline export (raw signals only, with no place names). It was parsed locally, and positions went to `MOVE_Edit\work\timeline_positions.tsv`. It stays on this PC and is not in this repo.
- **Clock offset:** measured as 360 min (the best match of phone movement to drive intervals) and set in `config.sh`. `routes.csv` was regenerated with the corrected times.
- **Names:** with the user's consent, 16 distinct endpoints, rounded to about 100 m, were looked up via OpenStreetMap Nominatim; nothing else was sent.
  - Departures and arrivals are pre-filled through `work\route_seed.tsv`, with confidence in the new `routes.csv` `note` column. The user chose to fill "likely" guesses too.
  - About 10 drives (1, 7 and 8 Dec) have no phone data and still need names.
- **Fixed bug:** `generate.sh` never read `routes.csv` (a process-substitution filename didn't match the awk FILENAME test). It now uses `work\routes_clean.csv`.
- **Overlays:** a missing town now falls back to that end's local time.
