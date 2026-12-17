# Known Issues

Version: v1.0
Last updated: 17 December 2026

## Open

### 1. Arabic text can appear garbled in the Details console

Arabic text in the engine log can show as broken or reversed characters. The video file itself is not affected, and the rest of the Arabic interface is correct.

Two attempts to fix the log encoding made downloads hang, and both were rolled back. The next idea is to have the engine write to a temporary file and read that file back.

Severity: cosmetic.

### 2. Some Facebook videos stutter at the start in VLC

Videos recorded at a variable frame rate, which is common on Facebook, can stutter in VLC for the first seconds. The same file plays normally in the Windows player.

Workaround: tick VLC compatibility (Facebook) before downloading. The program then takes the HD H.264 stream, which VLC plays without trouble.

Severity: minor, with a workaround in the program.

### 3. TikTok support is new and unconfirmed

TikTok links are accepted and passed to the engine, but no successful TikTok download was confirmed during testing. If one fails, the Details log will say why.

Severity: unverified feature.

### 4. Windows warns that the program is not code-signed

The file is not signed with a code-signing certificate, so Windows SmartScreen shows "Windows protected your PC" the first time it runs.

Workaround: press More info, then Run anyway. Compare the SHA-256 with the one on the release page first.

Severity: expected, no fix without a certificate.

### 5. Some antivirus products may flag the program

The program is a small executable built around a PowerShell script. Some antivirus engines treat that pattern with suspicion. No report has been received for this release.

Workaround: add an exception for the file if you trust it. Download only from the release page.

Severity: unknown until reported.

### 6. The Arabic interface keeps a left to right layout

Arabic text is translated correctly, but the window layout stays left to right. A right to left layout was considered and deferred, because it changes the position of every control.

Severity: cosmetic.

### 7. Private and login-only videos are not supported

Only public links work. Videos that need an account, a login, or cookies cannot be downloaded.

Severity: by design for this version.

### 8. Stop restarts a link from the beginning

YouTube sends a video in separate pieces, so a stopped link starts over. A single MP4 file continues from where it stopped.

Severity: minor, engine behaviour.

### 9. The version check needs the internet

At startup the program reads a small file online to learn the oldest supported version. If there is no connection, it waits up to 4 seconds and then starts normally. Old versions are therefore not blocked while offline.

Severity: by design.

## Fixed or changed in this version

- Settings were not saved between sessions. Quality, file naming, link file, VLC compatibility, shut down and always on top are now saved and restored. Verified by restarting the program.
- A link could stay in the list after a successful download when the link was long. Verified fixed.
- Added the VLC compatibility option for Facebook, after a stuttering file was traced to the variable frame rate of the source. Verified.
- The merged file is now written with the index at the front (faststart), which helps some players start smoothly.
- AV1 video, which some players cannot open, is converted to H.264 after the download.
- Settings, links and history moved to `%APPDATA%\MAG.NET Downloads`, so the program works from any folder.
