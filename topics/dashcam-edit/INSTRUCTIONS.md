# dashcam-edit: how to work on it

These are the standing instructions. Facts that change are in [CURRENT.md](CURRENT.md), and the history is in the dated handoffs.

## Start
- Run `/handoff-kit:resume dashcam-edit`.
- Project folder: `C:\Users\User\Videos\MOVE_Edit`. Read its `INSTRUCTIONS.md` (the user guide).
- Check status in `status.json` and the newest `logs\run_*.log`.
- The `dashcam-kit` plugin skills `dashcam-edit` and `dashcam-routes` hold the operating details.

## Rules
- Never write to the SD card. It's FAT32, kept full by loop recording, and is the only copy of the footage.
- The camera has no GPS. Get town names from the user or a Google Timeline export. Ask before sending any coordinates to a geocoding service.
- All on-screen text and graphics use the modern theme: Bahnschrift, bold white, accent `#3DDC97`, frosted dark panels (the user asked for this).
- Resolve is the free edition, so it can't be scripted from outside. The user runs **Workspace > Scripts > MOVE_Build_Project**.
- Don't restart a long render that's in progress. The pipeline lock is `work\.lock`, and unfinished encodes are named `*.part.mp4`.

## Build / deploy / run
- Automatic: the Startup shortcut runs `pipeline\sd_watcher.ps1`, which runs `pipeline/run_pipeline.sh <drive>` when the dashcam card is inserted.
- By hand: `bash /c/Users/User/Videos/MOVE_Edit/pipeline/run_pipeline.sh D:`. After editing route names, add `--overlays-only`.
- Settings: `pipeline\config.sh` (clock offset, speed, thresholds). Look: the top of `scripts\MOVE_Build_Project.lua`.

## Verify
- The number of `hyperlapse\*.mp4` files equals the number of sessions in `work\clips.txt`, apart from failures listed in the run log.
- Each overlay's frame count equals its drive's `len` in `scripts\move_data.lua`.
- After the user runs the Resolve script, read `scripts\last_build_log.txt`. Each day should be "via FCPXML (with dissolves)" with all route overlays placed.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `dashcam-edit`).
