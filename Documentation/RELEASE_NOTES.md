# MAG.NET Downloads v1.0

First public release.
17 December 2026

A simple Windows window for yt-dlp. Paste a link, press Add, press Download, and the video lands in the folder you chose as an MP4 file.

## What is in this release

- YouTube, Facebook, Instagram and TikTok links, saved as MP4
- Audio only option, saved as MP3
- A link list you can add to, reorder, remove and reset, saved between sessions
- Quality choice: Best quality, 1080p, 720p, Audio only
- YouTube search inside the program
- Download history with date, link and status, plus open and copy link
- Arabic, English and Spanish interface
- Your settings are remembered: quality, file naming, link file, VLC compatibility, shut down, always on top
- Auto-update for the yt-dlp engine, checked once a day
- VLC compatibility option for Facebook videos that stutter
- Split a long video into parts after the download, in whole minutes you choose; off by default
- Optional shut down when the list finishes, notification sound, always on top, start with Windows, tray icon
- No installation, and nothing is bundled: the engine and FFmpeg are fetched from their official sources on the first Install

## Download

`MAG.NET.Downloads.exe`

## Verify the file

```
Get-FileHash -Algorithm SHA256 -Path ".\MAG.NET.Downloads.exe"
```

SHA-256:

```
6B9BA49AC900F07B825946016524D1DEC39514A9D06174826B5FE5B5054D3634
```

## Install and first run

1. Download `MAG.NET.Downloads.exe`.
2. Run it. Windows may show "Windows protected your PC" because the file is not code-signed. Press More info, then Run anyway.
3. Press Install once. The program downloads the engine and installs FFmpeg.
4. Paste a link, press Add, pick the quality and folder, press Download.

## Requirements

- Windows 10 or 11, 64-bit
- Windows PowerShell 5.1, which comes with Windows
- An internet connection
- winget for the FFmpeg install

## Changes since the first v1.0 build of 13 December

- Settings are now saved and restored between sessions: quality, file naming, link file, VLC compatibility, shut down, always on top.
- Fixed: a link could stay in the list after a successful download when the link was long.
- Added the VLC compatibility option for Facebook, after a Facebook video was traced to a variable frame rate that VLC struggles with. The option takes the HD H.264 stream.
- The merged file is written with the index at the front, and AV1 video is converted to H.264 after the download.
- Added the split option: a long video is cut into parts of the number of minutes you set, without re-encoding, so it is quick. The last part is shorter.
- The Help window now says where settings and history are kept, and what Install really downloads.

## Known issues

- Arabic text can appear garbled in the Details console. The video is not affected.
- Some Facebook videos stutter in VLC unless VLC compatibility is ticked.
- TikTok support is new and was not confirmed by a successful test.
- The file is not code-signed.

The full list is in `Documentation/KNOWN_ISSUES.md`.

## License

Free to use, including at work and in a business. Not for sale, and modified copies may not be shared. See `Documentation/LICENSE.md`.

## Note

Download only videos you own or have permission to download.

Developed by Maged Micheal, MAG.NET IT Software Troubleshooting.
