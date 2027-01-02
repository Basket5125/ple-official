# YouTube (GData) Revival — `net.ple.youtube-gdata` 0.6.1

**Root:** not required (works in no-root VPN mode)

Revives old **YouTube** apps with data from today's YouTube:

- **2.x–5.x** (GData v2 API: `gdata.youtube.com`, or `gdatav2.truehosting.net` in re-hosted builds): popular
  feeds, search, channels, playlists, related videos, comments, captions, playback.
- **10.x–12.x** (2015–2017, protobuf InnerTube on `youtubei.googleapis.com`): home, trending, subscriptions,
  search, channels, playlists, watch pages, playback. 10.x gets the 2015 layout: icon tabs (Home with
  channel shelves and #PopularOnYouTube, Subscriptions with the channel bar, Account with History, My videos,
  Notifications, Watch later and playlists A-Z) and comments under the video.

- **14.x** (2019, including 14.38.53): the same, with the newer interface.
- **15.33–17.39** (2020–2022, Android 5.0+): the newer Home, Explore, Library and watch pages, the Shorts tab and
  player, community posts, Shorts on channels, dislike counts and a Download button.

## Thanks
Huge thanks to Bloxxer ([u/PwnedByTelamonXD](https://www.reddit.com/user/PwnedByTelamonXD) on Reddit) for working out
the Shorts support and adding the whole 15.33–17.39 part. It is based on
[youtubelocalproxy-v15](https://github.com/userunknown358/youtubelocalproxy-v15) (MIT).

## Playback
Direct progressive MP4 (360p) from YouTube, no re-muxing. Invidious instances are only a fallback; higher
qualities (`playback_mode`) are muxed from an Invidious instance.

## Signing in
1. In the tweak's details in PLE, tap **Sign in to YouTube** and sign in (the session is stored as a secret).
2. YouTube 10.x–12.x only: set `device_account` to the e-mail of the Google account on this phone.
3. In the app, pick that account.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `hl` / `gl` | `en` / `PL` | Language and region of the content |
| `device_account` | — | Google account on the phone (YouTube 12 sign-in) |
| `ryd_enabled` | on | Dislike counts from Return YouTube Dislike |
| `shorts_tab` | on | Shorts tab on 17.33 and newer |
| `shorts_tab_old` | off | Shorts tab in place of Explore on 15.33–17.32 |
| `explore_style` | `tiles` | Explore buttons: `tiles` or `list` |
| `home_community_posts` | on | Community posts on Home |
| `record_history` | on | Add what you play to your watch history (needs sign-in) |
| `playback_mode` | `360p` | Playback format (360p direct, or muxed qualities) |
| `youtube_api_key` | — | YouTube Data API v3 key (optional) |
| `invidious_instance` | — | Invidious instance for fallback streams (optional) |
| `youtube_session` | — | Set by the in-app sign-in |

## Not supported
Live streams (no progressive file). The 5.x minimum-version check is cleared in GSF checkin answers (no root).
