# MyDM Download Manager

A fast download manager for Windows, with browser integration, video downloads, torrents and a
dark mode.

Created with ❤ by Ali Raza Khan.

## Download

**[Download the latest MyDM-Setup.exe](https://github.com/alirazakhan410/mydm/releases/latest/download/MyDM-Setup.exe)**
· [All releases](https://github.com/alirazakhan410/mydm/releases)

### Requirements

- Windows 10 or 11 (64-bit)
- Chrome, Edge or Brave, for the browser integration
- MyDM needs the Microsoft **.NET 8 Desktop Runtime**. Setup installs it for you if it is missing
  (it asks Windows for permission once). If that fails, get it from
  [Microsoft](https://dotnet.microsoft.com/download/dotnet/8.0): *.NET Desktop Runtime 8.0, Windows x64*.

### Install

1. Run `MyDM-Setup.exe`. Windows may show **"Windows protected your PC"**, because the installer is
   not code-signed yet. Click **More info → Run anyway**.
2. Choose how to install:
   - **Install for me only** (recommended): no administrator rights needed, and updates install
     quietly in the background.
   - **Install for all users**: installs into `C:\Program Files` for everyone on the PC. Needs
     administrator rights, and Windows asks for them again when MyDM updates.
3. Optional during setup:
   - **Install the browser extension permanently.** Your browser will then show "Managed by your
     organization"; that only refers to this extension.
   - **Allow MyDM through Windows Firewall** (recommended for torrents; asks for permission once).

### Updates

MyDM checks for a new version once a day and asks before installing it. You can also use
**Help → Check for updates…**, or switch the daily check off in **Options → General**.
Running downloads are paused during an update and can be resumed afterwards.

## Features

- **Fast segmented downloads:** up to 32 connections per file, pause and resume, automatic retry.
- **Browser integration:** takes over downloads from Chrome, Edge and Brave, including files that
  pages generate in the browser; right-click → *Download with MyDM*; *Download all links*.
- **Video downloads:** a *Download video* button on video pages, quality choice, HLS/DASH streams,
  YouTube with playlists and subtitles (via the bundled yt-dlp and ffmpeg).
- **Torrents and magnet links:** choose which files to download, sequential download, seeding
  ratio, RSS feeds.
- **Organised:** sorts files into Video / Music / Documents / Compressed / Programs folders, and
  can unpack zip, 7z and rar archives when they finish.
- **No accidental duplicates:** if you already have a file, MyDM asks whether to open it or
  download it again.
- **Windows notifications** when downloads finish or fail; click one to open the file.
- **Dark mode:** follows Windows, or choose light or dark in **Options → General → Theme**.
- **Queue and scheduler:** run a set number of downloads at a time, within daily start/stop hours.
- **Speed limit and proxy:** overall or per-download limit; HTTP and SOCKS proxies.
- **Site grabber:** finds every file of a chosen type on a website.
- **Clipboard monitor** and a system-tray icon; downloads keep running when the window is closed.

## What's new

**0.3.0**
- **Dark mode.** Choose *Same as Windows*, *Light* or *Dark* in Options → General; it switches
  instantly.
- **Windows notifications** instead of a pop-up window when a download finishes, so your typing isn't
  interrupted. When many finish together you get one notification, not dozens. Prefer the old
  window? Options → General → *When a download finishes*.
- **"You already have this file."** Before downloading something you already have, MyDM offers to
  open it, download it again under a new name, or cancel.
- **Extension icon.** The browser toolbar now shows MyDM's icon (reload the extension to see it).

**0.2.2**
- Setup lets you **install for yourself only or for all users** of the PC.
- **More reliable updates**: fixed a problem that stopped some updates from downloading.
- Many internal improvements and automatic checks, so new versions are less likely to break things.

**0.2.1**
- Setup now **installs the .NET runtime** if your PC doesn't have it, so MyDM starts everywhere.

**0.2.0**
- **Automatic updates**, a new **app icon**, and downloads from sites that create the file inside
  the browser (for example some PDF and e-book sites).

## Problems or ideas?

Open an [issue](https://github.com/alirazakhan410/mydm/issues) and describe what happened, with
the MyDM version from **Help → About**.
