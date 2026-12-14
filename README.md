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

MyDM checks for a new version every hour while it runs and asks before installing it. You can also use
**Help → Check for updates…**, or switch the daily check off in **Options → General**.
Running downloads are paused during an update and can be resumed afterwards.

## Features

- **Fast segmented downloads:** up to 32 connections per file, pause and resume.
- **Survives a bad connection:** retries by itself when the network drops or a server is busy, waits
  for the network to come back, and carries on after the PC wakes from sleep. Keeps the PC awake
  while downloading, and keeps partly downloaded files safe if the power goes.
- **Batch download:** paste a list of links, or a pattern like `photo[001-100].jpg`; choose the folder
  and how the files are named.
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
- **Queue and scheduler:** run a set number of downloads at a time, within daily start/stop hours, and
  wake the PC from sleep to start them.
- **When downloads finish:** close MyDM, sleep, hibernate or shut down the PC (with a warning you can
  cancel).
- **Speed limit and proxy:** overall or per-download limit; HTTP and SOCKS proxies.
- **Site grabber:** finds every file of a chosen type on a website.
- **Clipboard monitor** and a system-tray icon; downloads keep running when the window is closed.

## What's new

**0.8.1**
- **Cancel works at once for YouTube videos.** A video canceled in MyDM could keep downloading and finish
  anyway; now it stops straight away, and the browser extension's popup no longer shows it as still downloading.

**0.8.0**
- **A better extension popup.** It tells you when MyDM isn't installed or isn't responding, has *Open* and
  *Folder* buttons for finished downloads, an *Open MyDM* button, and a box to paste a link.
- **Real YouTube qualities.** The video button lists the resolutions the video actually has (up to 4K).
- **Whole playlists.** On a YouTube playlist, download all of it — MyDM lets you pick the videos.
- **Embedded videos** on other sites now get the *Download video* button too.
- **"Never show on this site"** for the video button, remembered (undo it in the extension's Settings).
- The popup, Settings page and video button follow **dark mode**, and the extension does far less work
  on tabs without video.

**0.7.0**
- **You choose what MyDM takes over.** The browser extension has a *Settings* page: file types (programs,
  archives, video, music and documents by default — web pages and pictures stay with the browser), the
  smallest file size, and sites to leave alone.
- **On/off switch** in the extension's popup, and **Alt+click** a link to let the browser download that one.
- **"Download with browser"** in MyDM's download window hands a download back to the browser, and a
  download is never lost if MyDM isn't running.
- **Private windows:** left to the browser by default; when allowed, MyDM uses that window's logins and
  keeps no history of those downloads.
- The video button's list no longer fills up with pieces of streaming videos.

**0.6.0**
- **A proper update window.** New versions are announced in a clear window that follows light/dark mode,
  with what's new as a list, a link to the full notes, and *Update now*, *Later* (ask again tomorrow) or
  *Skip this version*.
- **Checks every hour** while MyDM is open, instead of only when it starts.

**0.5.0**
- **When all downloads finish:** *Downloads → When all downloads finish* can close MyDM, put the PC to
  sleep, hibernate it or shut it down. You get 30 seconds' warning with a *Cancel* button, and it only
  happens once.
- **Wake up for the queue:** the scheduler can wake the PC from sleep at the start time (*Downloads →
  Scheduler / Queue…*). Windows' "Allow wake timers" power setting must be on.
- **Honest restarts:** if a server can't continue a broken download, MyDM now says it is starting over,
  and no longer leaves half-finished copies like `file (1).zip` behind.
- Your queue settings (how many at once, daily hours) are now remembered when MyDM restarts.

**0.4.0**
- **Batch download.** *Tasks → Batch download…*: paste many links at once, load them from a text
  file, or type a pattern like `photo[001-100].jpg` or `part-[a-e].rar` to get a whole numbered set.
  You see how many links that makes before anything starts. Choose a folder and, if you like, a name
  pattern such as `holiday-*.jpg`. Copying several links also opens it, and there is *Batch download
  from clipboard*.
- **Retries by itself.** When the Wi-Fi drops or a server is busy, a download now says *retrying in
  15 s* and tries again, carrying on where it stopped. With no network at all it waits for it. You
  choose how many tries in *Options → Connection*. *Downloads → Retry all failed* restarts every
  failed download.
- **No more stuck downloads after sleep.** MyDM keeps the PC awake while it downloads (switch it off in
  *Options → General*), notices when the PC wakes up or the network comes back, and reconnects. A
  connection that goes silent is replaced after 30 seconds.
- **Safer after a power cut.** Partly downloaded files are written to disk before MyDM records its
  progress, so a dead battery no longer leaves a broken file that looks complete.
- **Fix:** a busy server at the moment a paused download resumed could make MyDM start the whole file
  again as a second copy.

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
