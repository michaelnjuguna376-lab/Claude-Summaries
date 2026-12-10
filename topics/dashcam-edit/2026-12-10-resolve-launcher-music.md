---
date: 2026-12-10
topic: dashcam-edit
title: Resolve launcher fix and per-day music soundtracks
status: in-progress
---

# Resolve launcher fix and per-day music soundtracks

## Goal
Make the Resolve build script actually run (the first run produced no log), and add the songs the user put in `hyperlapse\New folder` as the soundtrack.

## What was done
- Diagnosed the failed run from `%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\logs\ResolveDebug.txt`: `attempt to call global 'dofile' (a nil value)`, because Resolve menu scripts have no dofile.
- New `pipeline/make_launcher.sh` writes one self-contained `Scripts/Utility/MOVE_Build_Project.lua` with `move_data.lua` pasted in.
- `scripts/MOVE_Build_Project.lua`:
  - `io` is now optional (`fileExists`; if the log file can't be written, the Console has it).
  - Adds a Music sub-bin per day and puts `music_beds/YYYYMMDD.wav` on A1 at the start of the timeline.
- New `pipeline/music.sh` (settings in config.sh: MUSIC_DIR, MUSIC_XFADE=3, MUSIC_LUFS=-16, MUSIC_SEED=7):
  - Seeded shuffle, 3 s acrossfade, loudnorm, trimmed to the day's frames/30, fades.
  - Songs carry on across days.
  - A `.key` per day means only changed days are rebuilt.
- `run_pipeline.sh` (both modes) runs music.sh and make_launcher.sh after the overlays.
- INSTRUCTIONS.md now has Music and Resolve script menu sections, also copied to this topic.

## Result / verification
- The launcher parses with fuscript `loadfile` and contains no dofile call.
- All 25 songs were used; the 9 soundtracks match their timeline lengths exactly. 5 Dec measures -15.6 LUFS integrated, -1.5 dBFS peak.
- Building the soundtracks takes about 7 min.
- **Not verified:** the build inside Resolve (import, dissolves, CDL, TILT, overlay alpha, music on A1). Waiting for the user to re-run it.

## Decisions
- Music is pre-mixed per day with ffmpeg rather than many clips placed in Resolve: crossfades and loudness come out reliably, and there is one item per timeline.
- WAV rather than AAC for the soundtracks, so Resolve imports them without question (about 1.4 GB in total).
- The music folder stays where the user put it (`hyperlapse\New folder`) and is configurable.

## Gotchas
- MSYS does not convert `/c/...` paths containing `[ ]` for native exes, so 4 songs were silently dropped at first. Use `cygpath -m`.

## Open items
- [ ] User re-runs Workspace > Scripts > MOVE_Build_Project and sends the log or Console text plus a timeline screenshot.
- [ ] Name the 21 drives without towns in routes.csv.
- [ ] Copyright: commercial songs will be claimed or muted if uploaded to social platforms (the user has been told).

## Update: second Resolve run crashed
- The run made the project and imported the 28 Nov clips, then crashed: `MOVE_Build_Project.lua:141: attempt to index local 'c' (a number value)` (found in ResolveDebug.txt). The table ImportMedia returns in Resolve 21 holds plain numbers as well as MediaPoolItems.
- Fix: `objs()` keeps only userdata or table values and is used for every API list (clips, overlays, music, timeline items, count). `say()` now rewrites `last_build_log.txt` after every line, so a crash still leaves the log. The launcher was rebuilt and parses.
- Three incomplete projects exist from the failed runs: "MOVE Dashcam 28 Nov - 8 Dec 2026", "(2)" and "(3)". The user was asked to delete them before re-running.
