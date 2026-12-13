# Instagram Revival — `net.ple.instagram` 0.1.2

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

## Not supported
Direct, activity, uploads (answered with empty lists).
