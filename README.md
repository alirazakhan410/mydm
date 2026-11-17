# MyDM Download Manager

A fast download manager for Windows, with browser integration, video downloads and torrents.

Created with ❤ by Ali Raza Khan.

## Download

**[Download the latest MyDM-Setup.exe](https://github.com/alirazakhan410/mydm/releases/latest/download/MyDM-Setup.exe)**
· [All releases](https://github.com/alirazakhan410/mydm/releases)

### Requirements

- Windows 10 or 11 (64-bit)
- **.NET 8 Desktop Runtime** — [download it from Microsoft](https://dotnet.microsoft.com/download/dotnet/8.0)
  (choose *.NET Desktop Runtime 8.0, Windows x64*). MyDM will not start without it.
- Chrome, Edge or Brave, for the browser integration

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
- **Queue and scheduler:** run a set number of downloads at a time, within daily start/stop hours.
- **Speed limit and proxy:** overall or per-download limit; HTTP and SOCKS proxies.
- **Site grabber:** finds every file of a chosen type on a website.
- **Clipboard monitor** and a system-tray icon; downloads keep running when the window is closed.

## Problems or ideas?

Open an [issue](https://github.com/alirazakhan410/mydm/issues) and describe what happened, with
the MyDM version from **Help → About**.
