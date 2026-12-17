# MAG.NET Downloads: User Guide

This guide covers everything the program does, in the order you meet it.

## 1. Before you start

- Windows 10 or 11, 64-bit.
- An internet connection.
- No installation and no admin rights are needed for the program itself.

## 2. The first run: Install

The first time you open the program, the Install button is showing.

1. Press **Install**.
2. Wait. The program downloads the engine (`yt-dlp.exe`), downloads a small JavaScript runtime that YouTube needs, and installs FFmpeg with winget.
3. When it finishes, the button changes to **Uninstall** and the status line says Ready.

If FFmpeg is already installed on the PC, the program keeps it. If the engine is already there, the program checks GitHub for a newer version and only replaces it when yours is older. If there is no internet, it keeps what is installed.

Once the button reads Uninstall, everything is ready. You do not need to press it again.

## 3. Adding links

1. Paste a link in the box at the top.
2. Press **Add**, or press Enter.
3. Repeat for every video you want.

The list under the box holds the links in the order they will download.

Buttons beside the list:

- **Remove** deletes the selected link.
- **Reset** clears the whole list and the saved list file.
- **▲** and **▼** move the selected link up or down.

The list is saved as you go, so if you close the program and open it again, the links are still there.

### Links the program accepts

- YouTube: `youtube.com/watch?v=...`, `youtu.be/...`, Shorts, live, and playlist links
- Facebook: `facebook.com/reel/...`, `facebook.com/watch/?v=...`, `facebook.com/videos/...`, `fb.watch/...`
- Instagram: `instagram.com/reel/...`, `instagram.com/p/...`, `instagram.com/tv/...`
- TikTok: `tiktok.com/@name/video/...`, and the short `vt.tiktok.com` and `vm.tiktok.com` links

Two messages can appear when a link is refused:

- "That is the site page, not a video link." You pasted the page, not the video. Open the video and copy its link.
- "That site is not supported." Only the four sites above are accepted.

Private videos, and anything that needs a login, are not supported. The program downloads public links only.

## 4. Choosing the quality

Use the **Quality** list:

- **Best quality**: the best the site offers.
- **1080p** and **720p**: capped at that height.
- **Audio only**: saves an MP3 file, no video.

For the video options, the program prefers H.264 and AAC, because those play everywhere. It also avoids AV1, and converts a file to H.264 after the download if AV1 was the only stream the site had.

## 5. Choosing the folder

The **Save to** box shows where files go. The default is `C:\Users\<you>\Downloads\Video`.

Press **Change** to pick another folder. The program remembers the last folder you used.

**Open folder** opens the save folder in Windows Explorer.

## 6. Downloading

1. Press **Download**.
2. The bar shows the progress, the percentage, the size and the speed.
3. A link leaves the list when its download finishes.
4. When the list is empty, the program is done.

**Stop** stops the download. A stopped link starts again from the beginning when you press Download again, because YouTube sends a video in pieces. The exception is a single MP4 file, which continues from where it stopped.

If a link in the list was downloaded before, the program asks before it starts:

- **Yes**: skip those links and download the rest.
- **No**: download them again.
- **Cancel**: stop and change nothing.

## 7. File names

By default each file is named with the video number, for example `iYNfxdGVPtA.mp4`, and a small link file with the same name sits next to it, so you can always find the source of the video.

Two checkboxes change that:

- **Name the file by the video title**: uses the title, cut at 80 characters, with the video number at the end. Characters Windows does not allow are removed, and Facebook titles are cleaned of the view and reaction counts at the front. If a title cannot be used, the program saves the file by number instead.
- **Save the link file**: untick it if you do not want the small link files.

Both choices are remembered.

## 8. VLC compatibility (Facebook)

Some Facebook videos are recorded at a variable frame rate. VLC can stutter at the start of those files, while other players play them fine.

Tick **VLC compatibility (Facebook)** before you download. For Facebook links, the program then takes the HD H.264 stream that VLC plays without trouble.

The box affects Facebook links only. YouTube, Instagram and TikTok downloads are unchanged. Leave it ticked if you watch your videos in VLC.

## 9. Shut down the PC when finished

Tick **Shut down the PC when finished** and the program turns the PC off after the last link in the list.

- You get a 60 second countdown.
- **Cancel shutdown**, the red button, stops it.
- The box is read at the moment the last download ends, so you can tick or untick it while the list is running.
- The box is unticked every time the program starts, so an old tick can never surprise you.

## 10. Notify me when done

Tick **Notify me when done** to hear a sound when the last download finishes. A balloon appears from the tray icon at the same time.

**Notify sound** opens a list of the Windows system sounds. Pick one and press Play to hear it. Your choice is saved.

## 11. History

**History** opens the list of downloads: date, link, status (Done or Failed) and file name.

- **Open link** opens the video page in your browser.
- **Copy link** puts the link on the clipboard.
- **Download again** puts the link back in the list.
- **Clear history** deletes the whole history, after asking.

The history starts empty on a new PC. It is kept in `history.txt` in your AppData folder (see section 18).

## 12. Search YouTube

**Search** opens a small window that searches YouTube for a word.

1. Type a word and press **Search**.
2. The results show the name and the length of each video.
3. Tick the ones you want.
4. Press **Add selected**. The links go into the main list.

## 13. Details

**Details** shows the engine log, the technical output behind the download. It opens by itself when something fails.

The log is the first place to look when a download does not work. Press **Hide details** to fold it away again.

## 14. Always on top and Start with Windows

- **Always on top** keeps the window above other windows.
- **Start with Windows** opens the program when Windows starts, without a console window.

Both are remembered. Always on top is saved with the rest of your settings. Start with Windows is saved as a shortcut in your Startup folder.

## 15. Languages

Three small buttons at the top right switch the whole interface:

- **ع**: Arabic
- **E**: English
- **ES**: Spanish

The choice is saved and used the next time you open the program. The Arabic interface keeps the left to right layout.

## 16. Update yt-dlp, and auto-update

Sites change, and the engine has to keep up.

- **Update yt-dlp** checks for a newer engine and installs it now.
- **Auto-update yt-dlp** does the same by itself, once a day, in the background, without stopping you. It is on by default. It updates the engine only, not the program.

The program itself is updated by downloading a new version from the releases page.

## 17. Uninstall

When the engine is installed, the Install button reads **Uninstall**. Press it to remove the engine and the JavaScript runtime from the PC. The program asks first.

This removes the engine only. Your videos, history and settings stay where they are.

## 18. Where your settings are kept

Everything lives in one folder:

```
%APPDATA%\MAG.NET Downloads
```

| File | What it holds |
| --- | --- |
| `settings.txt` | quality, file naming, link file, VLC compatibility, shut down, always on top |
| `lang.txt` | the chosen language |
| `autoupdate.txt` | the auto-update choice |
| `lastcheck.txt` | the date of the last auto-update check |
| `notify.txt` | the notify choice and the chosen sound |
| `links.txt` | the links still in the list |
| `folder.txt` | the last save folder |
| `history.txt` | the download history |

To reset the program completely, close it and delete that folder. The next start creates a fresh one.

If you used an older copy that kept these files beside the program, the program copies them into the new folder the first time it runs.

## 19. When something goes wrong

| What you see | What to do |
| --- | --- |
| "This version is old and no longer supported." | Download the newest version from the releases page. |
| "Add a link first." | The list is empty. Paste a link and press Add. |
| "Failed. Check the link." | Press Details and read the last lines. The link may be private, or the site may have changed. |
| Download stops right away, every time | Press Install once, so the engine and FFmpeg are up to date. |
| The video stutters in VLC | Tick VLC compatibility (Facebook) and download it again. |
| Windows says "Windows protected your PC" | Press More info, then Run anyway. The program is not code-signed. |
| Arabic letters look wrong in Details | A known issue. The video itself is not affected. |
| The window does not appear | Look for the icon near the clock, and double click it. |

If a download still fails, the log in Details is the useful thing to keep, and the link you tried.
