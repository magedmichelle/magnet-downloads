# Changelog

All dates are 2026. Newest first.

## v1.0, 17 December

The first public release, with the fixes found in the last week of testing.

### Added

- VLC compatibility option for Facebook. Facebook videos recorded at a variable frame rate stuttered in VLC. With the box ticked, the program takes the HD H.264 stream instead.
- Conversion of AV1 video to H.264 after the download, for players that cannot open AV1.
- Split option: a long video can be cut into parts after the download, every N minutes the user types. Off by default; with it off a video always stays one file. The cut uses stream copy, so it is fast, and parts fall on the nearest keyframe.
- Settings persistence: quality, file naming, link file, VLC compatibility, shut down and always on top are saved in `settings.txt` and restored on the next start.
- The merged file is written with the index at the front, so players start it smoothly.

### Fixed

- A link could stay in the list after a successful download when the link was long. The log line wrapped and the program could not match it.
- Settings were written but not read back in some cases, so choices were lost between sessions.
- The Help window said the history file sits beside the program, and that Install downloads FFmpeg. Both corrected.

### Changed

- Settings, links and history live in `%APPDATA%\MAG.NET Downloads`. An older copy that kept them beside the program has them copied across on first run.

## v1.0, 13 December

First build published on GitHub: `MAG.NET.Downloads.exe`, 154,112 bytes.

### Added

- Version check. At startup the program reads `version.txt` from the repository and can block a version that is too old.
- Build as a single executable with PS2EXE, no console window.
- YouTube search window, with Add selected.
- Duplicate prompt: skip, download again, or cancel, when a link is already in the history.
- Deno runtime installed with the engine, because YouTube needs a JavaScript runtime for some formats. Added on 15 December.
- Uninstall: removes the engine and the runtime.

## Development history

The program was built in daily steps from 5 December. This is a summary of the internal builds, in order.

| Date | What changed |
| --- | --- |
| 5 Dec | First working version: install, one link, download. Then the window, the name MAG.NET Downloads, the link file beside each video, and the About credits. |
| 6 Dec | Install compares the installed engine with the latest on GitHub. Update button. Backups of each build kept beside the program. |
| 7 Dec | New layout: buttons in a panel, big green Download, console folded behind Details. History. Help. Arabic and English. Pause renamed to Stop. Naming by video title. Copyright notice. |
| 8 Dec | Move a link up or down in the list. |
| 9 Dec | Panel polish: bold text, Open folder button, equal spacing. Auto-update of the engine. Shut down when finished, with a cancel button. Notify when done, with a sound picker. Spanish added. |
| 10 to 11 Dec | Console clipping fix, buttons that arrange themselves by text length, TikTok support, permanent copyright line at the bottom, GitHub link in About. |
| 12 Dec | Settings moved to AppData. First exe build. Version check. YouTube search. Duplicate prompt. |
| 13 Dec | First public release on GitHub. |
| 15 Dec | Deno runtime added for YouTube. |
| 16 to 17 Dec | Settings persistence, link list fix, VLC compatibility for Facebook, faststart, AV1 conversion. |
