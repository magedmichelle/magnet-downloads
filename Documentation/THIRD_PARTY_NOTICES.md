# Third-Party Notices

MAG.NET Downloads is a window. The work of downloading is done by other programs, and the program does not bundle any of them. Each one is downloaded from its own official source, or installed by your own package manager, when you press Install.

## Components

| Component | What it does | License | Where it comes from |
| --- | --- | --- | --- |
| yt-dlp | The download engine. It reads the page and fetches the video. | Unlicense (public domain) | `github.com/yt-dlp/yt-dlp/releases`, file `yt-dlp.exe` |
| Deno | A JavaScript runtime. YouTube needs it for some formats. | MIT | `github.com/denoland/deno/releases` |
| FFmpeg | Merges video and audio, and converts files that need it. | GPL build as packaged by Gyan | winget package `Gyan.FFmpeg` |
| Windows PowerShell and .NET Framework | The platform the program runs on. | Part of Windows, from Microsoft | Already on your PC |

## What this means for you

- None of these components is included in the program file. You get them from their own publishers, under their own licenses.
- yt-dlp is in the public domain, so it can be used and shared freely.
- FFmpeg is installed as a separate package by winget. Its license is between you and that package, and it is not modified or redistributed by this program.
- If you redistribute FFmpeg yourself, read its license first.

## Trademarks and sites

YouTube, Facebook, Instagram and TikTok are trademarks of their owners. This program is not affiliated with, endorsed by, or supported by any of them. It only uses the public pages those sites serve.

## Copyright reminder

Download only videos you own or have permission to download. You are responsible for respecting copyright and the terms of use of each website.

## Links

- yt-dlp: https://github.com/yt-dlp/yt-dlp
- Deno: https://github.com/denoland/deno
- FFmpeg: https://ffmpeg.org
- Gyan FFmpeg builds: https://www.gyan.dev/ffmpeg/builds/
