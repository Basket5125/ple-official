# YouTubeFix (Root) — `net.ple.youtube-fix` 0.2.0

**Root:** required. **Android:** 4.1 to 4.4 (tested on 4.4). **App:** one of the YouTube versions below (`com.google.android.youtube`,
from Google, not re-signed).

Gives the YouTube app a new backend that runs **inside the app**. The app talks to YouTube's servers itself and nothing
goes through PLE. Its own player opens the streams, so you get:

- 144p to 1080p (5.18.5 and newer), 60 frames per second where the video has them (1080p plays at about 30 on phones whose video chip cannot
  do more, such as the Galaxy S4), and **Auto**, which follows your connection
- a start without waiting, and moving anywhere at once, even in videos that last for hours
- live streams, search, home, channels, comments and captions
- **signing in** with the Google account of your phone: recommendations, subscriptions, history, Watch later, liked
  videos and your playlists, and writing comments and replies
- the number of likes, and dislikes from [Return YouTube Dislike](https://returnyoutubedislike.com)

## App versions

Only these builds. Others are left alone.

| YouTube (build) | APKMirror |
| --- | --- |
| 2.4.4 (2404) | [download](https://www.apkmirror.com/?post_type=app_release&searchtype=apk&s=youtube+2.4.4) |
| 3.3.0 (3300) | [download](https://www.apkmirror.com/?post_type=app_release&searchtype=apk&s=youtube+3.3.0) |
| 4.1.23 (4123) | [download](https://www.apkmirror.com/apk/google-inc/youtube/youtube-4-1-23-release/) |
| 4.3.9 (4309) | [download](https://www.apkmirror.com/apk/google-inc/youtube/youtube-4-3-9-release/) |
| 5.1.10 (5110) | [download](https://www.apkmirror.com/apk/google-inc/youtube/youtube-5-1-10-3-release/) |
| 5.2.27 (5227) | [download](https://www.apkmirror.com/?p=38373) |
| 5.18.5 (51805300) | [download](https://www.apkmirror.com/apk/google-inc/youtube/youtube-5-18-5-3-release/) |
| 6.0.13 (60013301) | [download](https://www.apkmirror.com/apk/google-inc/youtube/youtube-6-0-13-apk/) |
| 10.49.59 (108959630, armeabi-v7a, nodpi) | [download](https://www.apkmirror.com/apk/google-inc/youtube/youtube-10-49-59-release/) |
| 12.34.55 (1234552300, armeabi-v7a, nodpi) | [download](https://www.apkmirror.com/apk/google-inc/youtube/youtube-12-34-55-release/) |

## YouTubeFix or YouTube (GData) Revival?

Use [YouTube (GData) Revival](youtube-gdata.md) if you have no root or Android 5 and newer, another version of the app, or
want more settings. Both can be on at the same time; the versions above then use YouTubeFix.

## Setup

1. Install one of the versions above and turn the tweak on. PLE asks for root.
2. Open YouTube. The first start takes a few seconds longer.

3. To sign in, choose your account where the app offers it (the menu on the left, the account tab, or the menu key in
   2.4.4). It has to be in the phone's settings already.

After you install the app again, turn the tweak off and on.

## Settings

- **Show dislikes** (on): start YouTube again after a change.

## What it changes

A few hundred bytes in the copy of the app's code that Android made when the app was installed, and two files in
`/data/local/ple`. The APK is not touched. Turning the tweak off puts everything back.

## Not there yet

Android 2.3, deleting your comments, and adding what you watch to your history. Liking, subscribing, saving
to playlists and comments go to your account, but sending them is not tested yet.
