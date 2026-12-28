# musical.ly Revival — `net.ple.musically` 0.4.0

**Root:** not required (works in no-root VPN mode)

Revives **musical.ly 1.1.2 (September 2015)**, Android 4.3 or newer. The app's own servers are gone, so the tweak
fills it with videos from today's TikTok website.

## What works
Home feed, popular now, tags, leaderboard, creator profiles, comments (read only), likes and follows. Likes and
follows stay on the phone; they do not reach TikTok.

## Signing in
Use any user name and **any** password. No TikTok account is needed, and the password is not read or sent.

## Your own TikTok feed (optional)
Sign in on tiktok.com in a computer browser, copy the value of the `sessionid` cookie and paste it into the
`session_cookie` setting. Home then shows your TikTok feed, your profile shows your TikTok picture, counters and
videos, and the messages page shows your 30 newest TikTok notifications (likes, comments, replies, new followers; other
kinds are left out). Close musical.ly completely and refresh home after changing a setting.

**The cookie gives full access to your account, so treat it like a password.** The tweak sends it only to TikTok.
TikTok may still sign you out or limit the account for unusual use; a second account is safer. To make the cookie
useless, sign out of that session on tiktok.com.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `session_cookie` | — | TikTok `sessionid` cookie (secret) |
| `home_feed` | `following` | `following` = accounts you follow on TikTok; `for_you` = your For You list. For You is not an official way in, so TikTok can close it at any time; home then falls back to Following |

## Not supported
- Uploads, posting comments, lists of fans. The app has no private messages, so TikTok DMs are not shown.
- Song search. People are found by exact user name only.
- Videos over 90 seconds and photo posts (left out).
- Choosing a video quality: TikTok offers one file per video that old phones can play.
- Tags and profiles show about 10 videos.
