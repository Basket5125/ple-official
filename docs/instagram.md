# Instagram Revival — `net.ple.instagram` 0.6.0

**Root:** not required (works in no-root VPN mode)

Revives **Instagram 6.11.1 (2014)** and **7.5.2 (2015)**; direct messages need 7.5. Calls go to Instagram's own `i.instagram.com` with today's headers and a
token instead of cookies.

## What works
- Timeline, popular (explore), hashtags, profiles, comments, the activity tab.
- Direct messages in 7.5: reading chats, sending texts, hearts, posts and profiles, opening shared posts and playing shared reels.
- Posts you have already seen are left out when you refresh, as long as Instagram sends enough new ones.

Albums show their first photo; ads and other new feed units are left out.

## Signing in
Instagram refuses password sign-in from old versions. Copy the `sessionid` cookie from a browser where you are
signed in to instagram.com, paste it into the `session_cookie` setting, then sign in in the old app with your
user name and **any** password.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `session_cookie` | — | Browser `sessionid` cookie (secret) |
| `videos_as_photos` | off | Show videos as photos (for phones that cannot play them) |
| `suggested_posts` | on | Also show posts Instagram suggests from accounts you do not follow; ads are always left out |
| `limit_calls` | on | Limit calls to Instagram to protect your account |

## Protecting your account
- Screens you open again are shown from memory: chats for half a minute, the home feed for 2 minutes, comments for 3,
  explore for 5, posts and profile grids for 10, profile details for 30, search for 60.
- With `limit_calls` on: at most 300 calls an hour and 2000 a day, 50 likes, follows and comments and 100 messages an hour.
- When Instagram asks to slow down, the tweak sends nothing for 10 minutes, then longer each time (up to 6 hours), and
  shows what it has kept.

Instagram does not publish its limits. This lowers the risk of a limited account but does not remove it.

## Not supported
Uploads, stories, sending photos and videos in messages, end-to-end encrypted chats, the old Direct of 6.x. Reading a
message does not mark it as read on Instagram.
