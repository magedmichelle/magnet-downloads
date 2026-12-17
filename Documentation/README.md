# MAG.NET Downloads

Download videos from YouTube, Facebook, Instagram and TikTok as MP4.
A simple Windows window for yt-dlp, with a link list and a download history.

**Status:** Stable, v1.0

## Screenshots

![Main window](Screenshots/main-window.png)

![About window](Screenshots/about.png)

The image files sit in the `Screenshots` folder of the program folder, with the names used above.

## What it does

MAG.NET Downloads is a window for the yt-dlp engine. You paste a link, press Add, and the program downloads the video to the folder you choose. No commands, no black console.

## Features

- YouTube, Facebook, Instagram and TikTok links, saved as MP4.
- Audio only option, saved as MP3.
- Add as many links as you want, move them up or down, and run the list.
- Quality choice: Best quality, 1080p, 720p, Audio only.
- Search YouTube from inside the program and add what you find.
- History of every download with date, link and status, plus open and copy link.
- Arabic, English and Spanish interface.
- Remembers your choices between sessions: quality, file naming, link file, VLC compatibility, shut down, always on top.
- Auto-update keeps the yt-dlp engine current, checked once a day.
- VLC compatibility option for Facebook videos that stutter in VLC.
- Optional: shut down the PC when the list finishes, a notification sound, always on top, start with Windows, tray icon.
- The program itself needs no installation. Settings and history live in your AppData folder, so the program is not fully portable.

## Download

Get the latest version from the releases page:

https://github.com/magedmichelle/magnet-downloads/releases/latest

## How to use

1. Download `MAG.NET.Downloads.exe`.
2. Run it. Press Install once. The program downloads the engine and installs FFmpeg.
3. Paste a link, then press Add, or press Enter.
4. Pick the quality and the folder, then press Download.

The full walkthrough is in [USER_GUIDE.md](USER_GUIDE.md).

## System requirements

- Windows 10 or 11, 64-bit
- Windows PowerShell 5.1, which comes with Windows
- An internet connection, for the first install and for downloading videos
- winget, for the FFmpeg install. Windows 10 and 11 normally include it. If it is missing, install FFmpeg yourself and add it to PATH.

## Windows warning

Windows may show "Windows protected your PC" because the program is not code-signed. Press More info, then Run anyway.

Download the file only from the releases page above, and compare its SHA-256 with the one on the release page before you run it:

```
Get-FileHash -Algorithm SHA256 -Path ".\MAG.NET.Downloads.exe"
```

## Third-party

The program bundles nothing. It downloads yt-dlp (Unlicense) and Deno (MIT) from their official GitHub releases, and installs FFmpeg (GPL build) with winget when you press Install. Details are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

Free to use, including at work and in a business. Not for sale, and modified copies may not be shared. See [LICENSE.md](LICENSE.md).

## Note

Download only videos you own or have permission to download.

Developed by Maged Micheal, MAG.NET IT Software Troubleshooting.

- GitHub: https://github.com/magedmichelle
- Facebook: https://www.facebook.com/maged.micheal.nakhla
- Email: magedmichelle@gmail.com
