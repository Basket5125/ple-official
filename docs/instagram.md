# Instagram Revival — `net.ple.instagram` 0.2.0

**Root:** not required (works in no-root VPN mode)

Revives **Instagram 6.11.1 (2014)**. Calls go to Instagram's own `i.instagram.com` with today's headers and a
token instead of cookies.

## What works
Timeline, popular (explore), hashtags, profiles, comments. Albums show their first photo; ads and other new feed units are left out.

## Signing in
Instagram refuses password sign-in from old versions. Copy the `sessionid` cookie from a browser where you are
signed in to instagram.com, paste it into the `session_cookie` setting, then sign in in the old app with your
user name and **any** password.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `session_cookie` | — | Browser `sessionid` cookie (secret) |
| `videos_as_photos` | off | Show videos as photos (for phones that cannot play them) |

## Fewer calls to Instagram
Screens you open again are shown from memory: the home feed for 2 minutes, comments for 3, posts and profile grids for
10, profile details for 30, search for 60. When Instagram asks to slow down, the tweak sends nothing for 10 minutes,
then longer each time (up to 6 hours), and shows what it has kept. Every new page of the feed is still one call, so very
long scrolling can still get your account limited.

## Not supported
Direct, activity, uploads (answered with empty lists).
