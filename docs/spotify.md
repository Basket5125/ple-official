# Spotify Revival — `net.ple.spotify` 0.5.0

**Root:** **required** (root mode only)

Revives two original versions of Spotify on Android 4.0–4.4. The music comes from **YouTube Music**.

- **Spotify 3.2.0.1197 (2015)**, version code 6562192: start page, charts, Discover, Running.
- **Spotify 1.2.0.534 (2014)**, version code 1312323: lighter, with What's New.

## How
PLE plays Spotify's server on the phone. The app checks its server's key, so with root PLE puts a key made on your
phone into the installed copy of the app. Turning the tweak off puts Spotify's key back.

## Setup
1. Install one of the two versions of Spotify and this tweak, then turn the tweak on.
2. Open Spotify and sign in with **any user name** (without `@`) **and any password**. Do not type your real password.

## What works
- Search, artists, albums, covers.
- Playback, seeking, next and previous.
- After a song from the search, YouTube Music's own queue for that song plays (about 50 songs), not the rest of the
  search results.
- Radio.
- What's New (1.2.0).
- New screens of 3.2.0:
  - Start page: playlists for the time of day.
  - Browse: charts, new releases, Discover, genres and moods.
  - Running: you set your steps per minute and get music made for that tempo. YouTube does not know the tempo of a song,
    so the songs come from playlists that people named after it.
  - Activity: new albums, as there are no friends to show.
- Your Music and playlists. They are kept on the phone and are the same for every user name.
- Downloads for listening offline. On mobile data, also turn on "Download over 2G/3G" in Spotify's settings.
- The quality setting in Spotify changes the quality of the music.

## Your Spotify account (optional)
With **Music data from → Spotify account** the app shows what is in your real account. Free accounts should work too,
but only Premium was tested.

1. Choose "Spotify account" in the tweak's settings in PLE and save.
2. PLE shows a notification with a code. Type it on [spotify.com/pair](https://spotify.com/pair), on any device where you
   are signed in to Spotify. PLE never sees your password.
3. Close Spotify and open it again.

From Spotify: your playlists, saved music, search, artists (with play counts and biography), albums, stations, the queue
after a song, the start page, Discover and charts.
From YouTube Music: **the sound**, and Browse, new releases, Activity and Running.

- Spotify does not give old apps the sound any more, so the tweak looks for each song on YouTube Music. It takes plain
  songs first and music videos only when there is nothing else. A rare song can be another recording or missing.
- Songs you add to, remove from or move in your own playlists change on Spotify too. Saving music, making, renaming and
  deleting playlists do not work.
- This is not an official way to use Spotify. Use it at your own risk.
- Choose "YouTube Music" again to make PLE forget the account. You can also remove the access on
  [spotify.com/account/apps](https://www.spotify.com/account/apps/).

## Settings
- **Music data from**: YouTube Music (default) or Spotify account.
- **Music kept on the phone (MB)**: how much space played songs may use. Default 300.

## Requirements and limits
- **Root mode only** (`root`, `iptables_redirect`), ARMv7 phones.
- Without the setting above, your real Spotify account is **not** connected.
- Songs are found by name on YouTube Music, so you may get another version of a song.
- Without a Spotify account, play counts and artist biographies are missing.
- After you update or reinstall Spotify, PLE connects it again by itself: open Spotify, wait for the notification, then
  open it once more. If that does not happen, turn the tweak off and on again.
- If music stops loading for a while, YouTube is limiting your address. PLE shows a notification about it, and the tweak waits between 1 and 30 minutes before it asks again. Downloads that stopped meanwhile go on after you close and open Spotify.

The converter packed in the tweak is FFmpeg (LGPL) with libvorbis:
[build script](https://github.com/Basket5125/ProjectLegacy/tree/main/tweaks/spotify/native).
