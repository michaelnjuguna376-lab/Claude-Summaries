# MOVE dashcam: how the automatic edit works

Insert the dashcam's SD card. The PC turns every drive on it into a sped-up, colour-fixed clip with a route title and a progress "lap" label. It then gets a DaVinci Resolve project ready, with one timeline per driving day. You only do two things yourself: fill in the town names, and click one menu item in Resolve.

## Day-to-day use

1. **Insert the SD card.** A notification says *Dashcam card detected*. Leave the card in. A full card (about 18 hours of driving) takes around 2–3 hours, and the card is only read, never changed.
2. **Wait for *Dashcam footage ready*.** Drives already processed from an earlier card are skipped.
3. **Name the routes (optional but recommended).** Open `routes.csv` (Excel or Notepad). Fill in the `from` and `to` columns for each drive, for example `Westlands` and `Thika`. Don't use commas inside a name. You can also ask Claude Code: *"fill in the dashcam routes: drive 261205152813 was Nairobi to Nakuru"*. Editing the file through Claude re-renders the titles automatically. If you edit it yourself, double-click `pipeline\refresh_overlays.cmd` afterwards. Until a drive has names, its title shows the start and end times instead.
4. **Build in Resolve.** Open DaVinci Resolve, then go to **Workspace > Scripts > MOVE_Build_Project**. It creates a new project named after the dates, for example *MOVE Dashcam 28 Nov – 8 Dec 2026*. Each run makes a new project and never overwrites an old one.
5. **Finish and export.** Trim anything you don't want, add music on an audio track, then go to **Deliver > YouTube 1080p** (or similar) and click **Render**.

## What you get in Resolve

- **One timeline per driving day.** Drives after midnight count as the evening before.
- **Track V1 (Drive):** each drive as a hyperlapse at about 8.6× speed, muted. There's a 1-second cross dissolve between drives.
  - **Dashboard hidden:** 1.5× zoom aligned to the top of the frame.
  - **Colour:** a day grade (removes windscreen haze, more contrast and colour) or a night grade (brightened). The grade switches automatically where the light changes during a drive. Yellow clips use the day grade; navy clips use the night grade.
- **Track V2 (Route overlay):** at the start of each drive, a bold white title card shows *FROM → TO*, the date, start time and length. It then becomes a small top-left label showing *DRIVE n/N*, the route, a live percentage and a green progress bar. Turn track V2 off to hide all text.
- **Blue markers** at each drive start, with the route and the local times.
- **Media pool:** one bin per day, with the drive clips and a *Route overlays* sub-bin.

Short stop-start recordings (under about 25 seconds of real time) stay in the media pool but are left off the timelines.

## Adjusting the look

- **Zoom, position and grades:** edit the top of `scripts\MOVE_Build_Project.lua` (`ZOOM`, `TILT`, `GRADES`), then run the menu item again. If the sky is cut off instead of the dashboard, change `TILT` from `-260` to `260`.
- **Speed, clock and thresholds:** edit `pipeline\config.sh`.
  - `STEP=8` sets the speed.
  - `CLOCK_AHEAD_MIN=360` covers the camera clock running 6 h fast (measured from your Google Timeline). Set it to `0` once you correct the camera's clock.
  - `NIGHT_LUMA` sets the day/night split.
- **Title design:** `graphics\template.html` uses the Bahnschrift font, white text and a green accent `#3DDC97`.

## Folders

| Folder | What's in it |
|---|---|
| `hyperlapse\` | One muted clip per drive (about 15 GB per full card) |
| `overlays\` | Transparent ProRes 4444 route titles (about 13 GB per full card) |
| `timelines\` | FCPXML day timelines that Resolve imports |
| `scripts\` | The Resolve build script and its generated data |
| `routes.csv` | Drive list with start/end times. You fill in from/to |
| `logs\` | One log per run, plus `watcher.log` |
| `status.json` | Last state of the pipeline (read by Claude Code at session start) |
| `pipeline\` | The scripts. Entry point: `run_pipeline.sh` |

The original footage stays on the SD card only. Copy the card somewhere safe before the camera records over it if you want to keep full-quality originals.

## Automatic start

`pipeline\install_autostart.ps1` put a shortcut named *MOVE Dashcam Watcher* in your Startup folder. It runs `sd_watcher.ps1` hidden at every logon. The watcher recognises the dashcam card by `VREC_MOV_MNG.DAT` plus the `MOVE01` folder and ignores any other drive.

- **Stop it permanently:** `powershell -ExecutionPolicy Bypass -File pipeline\install_autostart.ps1 -Remove`
- **Run by hand** (for example, if the card was already in during a restart): in Git Bash, `pipeline/run_pipeline.sh D:`

## Requirements

All of these are already installed on this PC:
- ffmpeg (winget package `Gyan.FFmpeg`)
- Git for Windows (provides bash)
- Microsoft Edge (renders the titles)
- DaVinci Resolve 21 (free edition)

The free Resolve does not allow outside control, which is why step 4 is a menu click.

## Sleep and long runs
A full card takes several hours. While the pipeline runs, `pipeline\keep_awake.ps1` keeps Windows from sleeping. It stops as soon as the run finishes, because the lock folder `work\.lock` is removed. The screen can still turn off. Closing the lid may still sleep the laptop, depending on your power settings.

## Music
Songs in `hyperlapse\New folder` (set `MUSIC_DIR` in `pipeline\config.sh` to change the folder) become one soundtrack per day:
- Shuffled in a fixed order, with 3 s crossfades.
- Levelled to -16 LUFS.
- Cut to the day's exact length, with a fade at the start and end.

Songs continue from one day to the next. A song repeats only after every song has played once.

The soundtracks are built into `music_beds\` and go on audio track A1 when the Resolve script runs. To change the music, add or remove songs and run `pipeline\refresh_overlays.cmd`; only the days that change are rebuilt. To change the order, change `MUSIC_SEED`.

Commercial songs are fine for personal viewing. On YouTube, Instagram or TikTok they are usually detected, then muted or claimed.

## Resolve script menu
Resolve's script menu doesn't provide `dofile`. So `pipeline\make_launcher.sh` builds one self-contained script with the drive data pasted in, and saves it to Resolve's Scripts\Utility folder. The pipeline runs it after every update. If the script fails, Workspace > Console shows the error.

## Adding photos to a day
`bash pipeline/photos.sh "<photo folder>" <name> [seconds per photo] [label]` renders the photos as framed cards on the right of the frame, in file-name order, with fades. The result is one transparent clip, `overlays\photos_<name>.mov`.

To place it in Resolve:
1. Import the clip into the media pool.
2. Put the playhead at the time you want (for 1 min 30 s, type 01:01:30:00, because timelines start at 01:00:00:00).
3. Select the clip and press **F12** (Place on Top). It goes on a new track above the titles.
4. If it shows a black background, right-click the clip, choose Clip Attributes, and set Alpha mode to Straight.

Example: the 40 photos from `Gallery\Pics Axe` on 04 Dec, 4 s each, are `overlays\photos_20261204.mov` (2:40, about 800 MB).
