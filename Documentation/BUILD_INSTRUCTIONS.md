# Build Instructions

How the released `MAG.NET.Downloads.exe` is built from `yt-dlp-gui.ps1`.

The program is a PowerShell script with a Windows Forms window. The published file is that script wrapped into a single executable with PS2EXE. Nothing is compiled in the C# sense, and no build server is involved.

## What you need

- Windows 10 or 11, 64-bit
- Windows PowerShell 5.1, which comes with Windows
- An internet connection, once, to install the PS2EXE module
- The program folder, containing:
  - `yt-dlp-gui.ps1`, the source
  - `MAG.NET_M_Blue_Windows11.ico`, the icon
  - `make-hash.ps1`, the hash helper

## Step 1: install PS2EXE

Open PowerShell and run this once on the build machine:

```
Install-Module ps2exe -Scope CurrentUser -Force
```

If PowerShell refuses, allow the gallery first, then run the command again:

```
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
```

## Step 2: build the executable

Open PowerShell in the program folder, the one that holds `yt-dlp-gui.ps1`, and run:

```
Invoke-PS2EXE -InputFile "yt-dlp-gui.ps1" -OutputFile "MAG.NET Downloads.exe" -IconFile "MAG.NET_M_Blue_Windows11.ico" -noConsole
```

- `-noConsole` is required. Without it a black console window opens behind the program.
- `-IconFile` sets the icon shown in Explorer and on the taskbar.
- The output name has a space in it. That is the name the program uses for itself and in the Startup shortcut. Rename it only at the publishing step below.

## Step 3: test the build before publishing

Run the new exe and check:

1. The title bar shows `MAG.NET Downloads v1.0`.
2. The window opens with no console behind it.
3. The three language buttons switch the interface, and Arabic shows correctly.
4. Install and Uninstall still work.
5. One YouTube link downloads and plays.
6. The About window shows the version, the links and the email.

Close the program, open it again, and confirm the settings from the last session came back.

## Step 4: compute the hash

Run the helper in the same folder:

```
powershell -ExecutionPolicy Bypass -File .\make-hash.ps1
```

It writes `MAG.NET.Downloads.exe.sha256` next to the exe and prints the hash. Keep the file, and paste the hash into the release notes.

Users check the file with:

```
Get-FileHash -Algorithm SHA256 -Path ".\MAG.NET.Downloads.exe"
```

## Step 5: publish

1. Copy `MAG.NET Downloads.exe` to the name used for publishing: `MAG.NET.Downloads.exe`. Dots instead of spaces, so the file survives every browser and mirror.
2. Create or open the release for the version, for example `v1.0`.
3. Upload `MAG.NET.Downloads.exe` as the release asset.
4. Upload `MAG.NET.Downloads.exe.sha256` beside it.
5. Paste the hash and the notes from `RELEASE_NOTES.md` into the release description.

Do not upload the `.ps1` file with the release.

## Step 6: the minimum version file

At startup the program reads this file:

```
https://raw.githubusercontent.com/magedmichelle/magnet-downloads/main/version.txt
```

It holds two lines:

```
min=100
msg=This version is old and no longer supported. Download the latest version to keep using the program.
```

- `min` is the oldest version still allowed. The number is the major version times 100, plus the minor version. `min=100` means v1.0. `min=110` means v1.1.
- `msg` is optional. If it is there, it replaces the built-in message.
- If the file cannot be read, or the connection is slow, the program starts normally. The check never blocks a user who is offline.

Raise `min` only when an old version really must stop working, for example after a site change that breaks it.

## Development notes

- **Encoding:** `yt-dlp-gui.ps1` must stay UTF-8 with BOM. Without the BOM the Arabic text breaks.
- **Line endings:** the file uses LF. Keep it that way, or at least keep it consistent.
- **Local testing without the version check:** put an empty file named `dev.txt` next to the script or the exe. The version check is skipped while it is there. Remove it before publishing.
- **Window icon at runtime:** the program looks for `MAG.NET_M_Blue_Windows11.ico` next to the exe. If the file is missing it draws a simple icon of its own, so the icon file is optional but recommended.
- **Settings location:** everything the program writes goes to `%APPDATA%\MAG.NET Downloads`, never to the program folder. That keeps the exe usable from any directory.
- **Antivirus:** wrapped PowerShell executables are sometimes flagged. Test the build with Windows Defender before publishing.

## Release checklist

- [ ] Version string updated in the script
- [ ] Build made with `-noConsole` and the icon
- [ ] Tested on two machines
- [ ] One download from each site
- [ ] Settings survive a restart
- [ ] Hash computed and pasted in the release notes
- [ ] Asset uploaded as `MAG.NET.Downloads.exe`
- [ ] `version.txt` checked, and `min` left alone unless it must change
- [ ] Release notes and CHANGELOG updated
