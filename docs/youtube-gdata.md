# YouTube (GData) Revival — `net.ple.youtube-gdata` 0.3.0

**Root:** not required (works in no-root VPN mode)

Revives old **YouTube** apps with data from today's YouTube:

- **2.x–5.x** (GData v2 API: `gdata.youtube.com`, or `gdatav2.truehosting.net` in re-hosted builds): popular
  feeds, search, channels, playlists, related videos, comments, captions, playback.
- **10.x–12.x** (2015–2017, protobuf InnerTube on `youtubei.googleapis.com`): home, trending, subscriptions,
  search, channels, playlists, watch pages, playback. 10.x gets the 2015 layout: icon tabs (Home with
  channel shelves and #PopularOnYouTube, Subscriptions with the channel bar, Account with History, My videos,
  Notifications, Watch later and playlists A-Z) and comments under the video.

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
| `playback_mode` | `360p` | Playback format (360p direct, or muxed qualities) |
| `youtube_api_key` | — | YouTube Data API v3 key (optional) |
| `invidious_instance` | — | Invidious instance for fallback streams (optional) |
| `youtube_session` | — | Set by the in-app sign-in |

## Not supported
Live streams (no progressive file). The 5.x minimum-version check is cleared in GSF checkin answers (no root).
