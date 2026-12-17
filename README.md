# MAG.NET Downloads

Download videos from YouTube, Facebook, Instagram and TikTok as MP4.
A simple Windows app for yt-dlp, with a link list and a download history.

<img width="865" height="546" alt="MAG.NET Downloads main window" src="https://github.com/user-attachments/assets/ec9fbcda-fc62-47a9-8f84-a620c4719f46" />

<img width="424" height="419" alt="About window" src="https://github.com/user-attachments/assets/6e05d41b-94de-4071-b82f-d83a83f36469" />

**Status:** Stable - v1.0

## Features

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

Get the latest version here:
https://github.com/magedmichelle/magnet-downloads/releases/latest

## How to use

1. Download `MAG.NET.Downloads.exe`.
2. Run it and press Install once. The program downloads the engine and installs FFmpeg.
3. Paste a link, press Add, pick the quality and the folder, then press Download.

## System requirements

- Windows 10 or 11 (64-bit)
- Windows PowerShell 5.1, which comes with Windows
- Internet connection
- Winget for the FFmpeg install

## Windows warning

Windows may show "Windows protected your PC" because the app is not code-signed. Click "More info", then "Run anyway".

Download the file only from the releases page above, and compare its SHA-256 with the one on the release page before running it.

## Documentation

- [Release notes](Documentation/RELEASE_NOTES.md)
- [Changelog](Documentation/CHANGELOG.md)
- [Known issues](Documentation/KNOWN_ISSUES.md)
- [License](Documentation/LICENSE.md)

## Third-party

This app bundles nothing. It downloads yt-dlp (Unlicense) from its official GitHub releases, and installs FFmpeg (GPL) with winget when you press Install.

## Note

Download only videos you have the right to download.

Developed by Maged Micheal | MAG.NET
