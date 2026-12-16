<p align="center"><img src="icon.png" width="96" alt="TeleRO icon"></p>

# TeleRO

Watch free TV channels from Romania, Europe and the Americas on Windows, in one small app. No installation, no account.

> The interface is in Romanian.

## Download

Get the latest `TeleRO-vX.Y.zip` from the [Releases](../../releases/latest) page, unzip it anywhere and double-click `TeleRO.exe`. From 1.11 on, the app tells you when a new version is available and can update itself; older versions must be replaced by hand once.

**Requirements:** Windows 10 or 11 with Microsoft Edge (already included in Windows) and an internet connection. [VLC](https://www.videolan.org) is optional and only used as a fallback for channels that cannot play inside the window.

**First run:** the app is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Click *More info*, then *Run anyway*. If you downloaded the zip from the internet, right-click the zip, open *Properties* and tick *Unblock* before unzipping.

## Features

- Romanian channels, plus news and sports channels from Europe and the Americas, with a country filter and categories.
- Plays inside the window (HLS and MPEG-TS streams); no extra player needed.
- **Favorites** tab that collects your favorites from every region, and a **Recent** tab with the last 15 channels.
- **Small window** (button or `P`): the picture in a regular window that snaps to screen edges and does not stay on top of other windows.
- Keyboard: `Up`/`Down` change channel, `M` mute, `F` or double-click full screen, `Space` pause.
- **Recording** (button or `R`): saves the current channel to an `.mkv` file with `ffmpeg`, without re-encoding. You choose the folder; ffmpeg is not included (the app finds it next to `TeleRO.exe`, in PATH or in the usual places).
- Remembers your window position and size, volume and last channel.
- Optional check that hides channels that no longer work.
- **TV Guide (EPG) for Romania**: see what is on now and up next right in the channel list and under the player, open the full 24-hour schedule, or record until the current show ends.
- **Subtitles, audio track & video quality selectors** for HLS streams that provide multiple tracks or resolutions.
- **Unofficial channels & custom streams.** Unofficial restreams are hidden by default and moved to their own *⚠ Neoficial* tab when enabled in *Settings*, where you can also paste your own stream links or M3U playlists locally.
- **Updates from inside the app**: when a new release appears here, a banner offers to install it (downloads `TeleRO.exe`, verifies its SHA-256, replaces the old file and restarts). Nothing is installed without your click, and the automatic check can be turned off.

## Screenshots

![Romanian channels with categories and favorites](screenshots/main.png)

![News and sports from Europe, filtered by country](screenshots/europe.png)

![Recording settings](screenshots/recording.png)

## About the content

TeleRO does not host, store or redistribute any video. It shows public channel lists maintained by the community project [iptv-org](https://github.com/iptv-org/iptv) and plays the streams straight from the broadcasters. Availability depends on the broadcaster and on your country: some channels are geo-blocked or offline. All channels and logos belong to their respective owners. TeleRO is not affiliated with any broadcaster or with iptv-org.

Because it contacts many channel websites, an antivirus (for example Bitdefender) may block some of them. That does not mean your computer is infected; the blocked channel just will not play.

The executable is not code-signed, it runs a small local server and it finds its own Edge windows to remember their position, so a heuristic antivirus may also flag `TeleRO.exe` itself (this has been seen with Bitdefender's behavioral detection). If that happens, restore the file from quarantine or add an exception, and, if you like, report it to the vendor as a false positive. TeleRO only connects to the public channel lists (iptv-org), to the channel sources you play, to a script CDN (jsDelivr) for the players, to GitHub (api.github.com and the release downloads) to look for updates, and to your own computer. The recording feature starts `ffmpeg` (if you have it) only when you press the record button; record for personal use only and respect copyright.

## Version history

- **1.13.0** TV Guide (EPG) for Romania (now/next in the list and under the player, 24h schedule modal, and "Record current show" auto-stop); subtitles, audio language and video quality selectors for HLS streams; support for M3U `http-referrer` and `http-user-agent` headers (in proxy, channel check, recording and VLC); clearer error messages; automatic grouping of duplicate sources with fallback; separate *⚠ Neoficial* tab with "Add my channel" for local stream links / M3U lists.
- **1.12.1** A separate Settings window (general, channels, updates, recording); About keeps only the version, the changelog and the shortcuts.
- **1.12** Unofficial channels (restreams through rundle.tv, about 50 in Romania) are hidden by default; an optional, confirmed switch (in Settings since 1.12.1) shows them again, marked "⚠ neoficial". Favorites and recent items of those channels are kept while the switch is off.
- **1.11** Update from inside the app (banner, SHA-256 check, replaces the exe and restarts; only on your click). The Edge "Translate page" bubble no longer appears.
- **1.10** Recording to `.mkv` through ffmpeg (button or `R`), with a folder setting and an optional automatic stop.
- **1.9.1** The Boom TV channel was removed: its domain is blocked as dangerous by some antivirus software. The app no longer contacts radioboom.ro or tvboom.ro, and the channel is also removed from Favorites and Recent.
- **1.9** Volume (and mute) is shared between the main and the small window and is remembered between runs.
- **1.8** The window reopens where it was closed, including maximized; the small window has its own position. If the saved screen is gone it falls back to the primary monitor. The About window scrolls.
- **1.7** The app exits about 20 seconds after the last window is closed instead of staying in the background.
- **1.6** Small window mode.
- **1.5** Keyboard shortcuts, remembered volume, Recent tab, resume the last channel on start.
- **1.4** Faster channel start.
- **1.3** Favorites tab; the channel check only runs when you ask for it.
- **1.2** Pro TV and other MPEG-TS channels play inside the window.
- **1.1** Europe and Americas, built-in proxy so almost every channel plays without VLC, dead-channel check, categories.
- **1.0** First version: Romanian channels, search, favorites.

## License

Copyright (c) 2026 Fallen. All rights reserved. The released application is free for personal, non-commercial use; see [LICENSE](LICENSE). The source code is not published.
