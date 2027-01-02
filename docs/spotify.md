# Spotify Revival — `net.ple.spotify` 0.3.2

**Root:** **required** (root mode only)

Revives the original **Spotify 1.2.0.534 (2014)** (version code 1312323), Android 4.0–4.4. The music comes from
**YouTube Music**.

## How
PLE plays Spotify's server on the phone. The app checks its server's key, so with root PLE puts a key made on your
phone into the installed copy of the app. Turning the tweak off puts Spotify's key back.

## Setup
1. Install Spotify 1.2.0.534 and this tweak, then turn the tweak on.
2. Open Spotify and sign in with **any user name** (without `@`) **and any password**. Do not type your real password.

## What works
- Search, artists, albums, covers.
- Playback, seeking, next and previous.
- After a song from the search, YouTube Music's own queue for that song plays (about 50 songs), not the rest of the
  search results.
- Radio and What's New.
- Your Music and playlists. They are kept on the phone and are the same for every user name.
- Downloads for listening offline. On mobile data, also turn on "Download over 2G/3G" in Spotify's settings.
- The quality setting in Spotify changes the quality of the music.

## Settings
- **Music kept on the phone (MB)**: how much space played songs may use. Default 300.

## Requirements and limits
- **Root mode only** (`root`, `iptables_redirect`), ARMv7 phones.
- Your real Spotify account, its playlists and Premium are **not** connected.
- Songs are found by name on YouTube Music, so you may get another version of a song.
- Play counts and artist biographies are missing.
- If you reinstall Spotify, turn the tweak off and on again.
- If music stops loading for a while, YouTube is limiting your address. PLE shows a notification about it, and the tweak waits between 1 and 30 minutes before it asks again. Downloads that stopped meanwhile go on after you close and open Spotify.

The converter packed in the tweak is FFmpeg (LGPL) with libvorbis:
[build script](https://github.com/Basket5125/ProjectLegacy/tree/main/tweaks/spotify/native).
