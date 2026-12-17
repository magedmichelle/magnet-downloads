# Privacy

MAG.NET Downloads runs on your PC. It has no account, no sign-up, and no server of its own.

## What the program collects

Nothing. It does not send information about you, your PC, your downloads or your usage to the author, and it contains no analytics, no tracking and no crash reporting.

## What is stored on your PC

Everything the program keeps is in one folder:

```
%APPDATA%\MAG.NET Downloads
```

| File | Contents |
| --- | --- |
| `settings.txt` | your quality, file naming, link file, VLC compatibility, shut down and always on top choices |
| `lang.txt` | your language |
| `autoupdate.txt` | whether auto-update is on |
| `lastcheck.txt` | the date of the last auto-update check |
| `notify.txt` | whether the finish sound is on, and which sound |
| `links.txt` | the links currently in the list |
| `folder.txt` | the last folder you saved to |
| `history.txt` | date, link, status and file name of each download |

Your videos are saved to the folder you choose, and nowhere else.

None of these files leave your PC. You can delete them at any time. Delete the folder, or use Clear history inside the program, and the information is gone.

## Network connections the program makes

The program needs the internet to do its job. These are the only connections it makes on its own:

| When | Where | Why |
| --- | --- | --- |
| At startup | `raw.githubusercontent.com/magedmichelle/magnet-downloads` | Reads a small `version.txt` file that says which version is the oldest one still supported. It has a 4 second timeout, and if it cannot be reached the program starts normally. |
| When you press Install, or once a day with auto-update | `api.github.com` and `github.com/yt-dlp/yt-dlp/releases` | Checks the latest engine version and downloads `yt-dlp.exe`. |
| When you press Install | `github.com/denoland/deno/releases` | Downloads the JavaScript runtime that YouTube needs. |
| When you press Install | winget | Installs FFmpeg through the Windows package manager. |
| When you press Download or Search | The site of the link, through the engine | Fetches the video, or the search results. |

These are ordinary web requests, the same as a browser makes. GitHub and the video site can see your IP address, as any website can. Nothing is added to these requests to identify you.

## Cookies and logins

The program does not use cookies, does not ask for a login, and does not store passwords. It downloads public links only. Videos that need an account cannot be downloaded.

## Children

The program is not directed at children and collects no information from anyone.

## Changes

If a future version changes anything on this page, the change will be listed in the release notes.

## Contact

magedmichelle@gmail.com
