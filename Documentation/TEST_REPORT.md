# Test Report

Version tested: v1.0
Tester: Maged Micheal
Method: manual testing on real Windows machines. There are no automated tests.

This report lists what was actually checked. Anything that was not checked is listed at the end, and it is not claimed as working.

## Machines used

| Machine | Notes |
| --- | --- |
| Desktop PC | Main test machine. Windows, 64-bit. |
| Laptop | Second machine, used to confirm the program is not tied to one PC. |

The exact Windows version and build number were not recorded on either machine.

## What was tested

### Install and engine

| Test | Result |
| --- | --- |
| First run, press Install | Passed. Created the folders, downloaded `yt-dlp.exe`, installed FFmpeg, added the engine folder to PATH. |
| Install with the engine already present | Passed. Compared the local version with the latest on GitHub and left the file alone when it was the same. |
| Install with no internet | Passed. Reported that it could not check, and kept the installed file. |
| Install button changes to Uninstall | Passed. |
| Uninstall removes the engine | Passed. The program asked first, then removed the engine and the runtime. |

### Downloading

| Test | Result |
| --- | --- |
| YouTube link, Best quality | Passed. Video and audio merged into one MP4 and played in VLC. |
| YouTube link, 1080p | Passed. The merged file used the H.264 stream. |
| Facebook reel link | Passed. Downloaded as MP4, and the link file (`.url`) was created beside the video. |
| Link file beside the video | Passed. The `.url` file opens the source page. |
| Link removed from the list after a finished download | Passed, after the fix of 16 December. |
| Stop during a download | Passed. The link stayed in the list and restarted from the beginning when downloaded again. |
| Unsupported link (site page, other site) | Passed. The program refused it with the right message. |

### VLC compatibility (Facebook)

A Facebook reel was downloaded and stuttered at the start in VLC. The same file played normally in the Windows player, so the file itself was sound.

| Test | Result |
| --- | --- |
| Facebook video without the option, played in VLC | Stuttered at the start. |
| Same file in the Windows player | Played normally. |
| Facebook video with VLC compatibility ticked | Passed. Downloaded the HD H.264 stream, and it played in VLC without the stutter. |
| Option ticked, YouTube link | Passed. No effect on YouTube, as intended. |

The file properties that pointed to the cause: 1080x1920, 29.76 frames per second (a variable frame rate), audio at 22050 Hz.

### Settings

| Test | Result |
| --- | --- |
| Change quality, file naming, link file, VLC compatibility, always on top, then restart | Passed. Every choice came back as it was left. |
| Language choice survives a restart | Passed. |
| Save folder survives a restart | Passed. |
| Notify choice and sound survive a restart | Passed. |

### Other features

These were used while building and testing the program. They were not run as formal pass or fail checks, and no failure was seen in them.

| Test | Result |
| --- | --- |
| History: date, link, status, open, copy, clear | Passed. |
| Shut down the PC when finished | Passed. Tested the shutdown itself and the Cancel shutdown button. |
| Notify when done: sound and tray balloon | Passed. |
| Arabic interface | Passed. The whole interface switched, and the choice was saved. |
| English interface | Passed. |
| Spanish interface | Switched correctly. The wording was not reviewed by a native Spanish speaker. |
| Search YouTube window | Passed, after a fix to an empty result list found in testing. Results list the name and the length, and Add selected puts the links in the list. |
| Details log | Passed. Opens by itself on an error. |
| Tray icon: open, program folder, exit | Passed. |
| Start with Windows | Passed. Created the shortcut, and removed it when unticked. |
| Always on top | Passed. |

### Release build

| Test | Result |
| --- | --- |
| Converted `.ps1` to `MAG.NET.Downloads.exe` with PS2EXE | Passed. The exe starts with no console window and downloads like the script. |
| Version check reads `version.txt` | Passed. With a minimum version above the running one, the program shows the message and the link to the releases page. |
| First public release published | Done on 13 December 2026, file `MAG.NET.Downloads.exe`, 154,112 bytes. |

## What was not tested

These were not verified, and should not be treated as working:

- TikTok download. TikTok links are accepted, but no successful download was confirmed.
- Instagram download. No confirmed test was recorded.
- The duplicate prompt (skip, download again, cancel). It is in the build, but its paths were not confirmed in testing.
- Windows 10 and Windows 11 as separate cases. Both machines run Windows, but the versions were not recorded.
- 32-bit Windows.
- A Windows account without administrator rights.
- Playlists with a large number of videos.
- Auto-update running unattended across several days.
- The program on a fresh Windows install with no PowerShell use before.
- Behaviour on a metered or very slow connection.
- Long file names and unusual characters in the save path.
- The Arabic text in the Details console. It is still known to garble.

## How the results were checked

Downloads were opened and played. File properties (resolution, frame rate, audio) were read from the Windows file properties dialog. The console output of the engine was read in the Details window. Version numbers were read from the engine itself with `yt-dlp --version`.

## Reproducing

Use a Windows 10 or 11 64-bit PC, press Install, and run one link from each site at each quality. The VLC test needs VLC installed, and a Facebook video recorded at a variable frame rate.
