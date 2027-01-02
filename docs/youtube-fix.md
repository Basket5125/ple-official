# YouTubeFix (Root) — `net.ple.youtube-fix` 0.1.0

**Root:** required. **Android:** 4.1 to 4.4. **App:** YouTube 5.18.5 (`com.google.android.youtube`, from Google, not
re-signed).

Gives the YouTube app a new backend that runs **inside the app**. The app talks to YouTube's servers itself and nothing
goes through PLE. Its own player opens the streams, so you get:

- 144p to 1080p, 60 frames per second where the video has them, and **Auto**, which follows your connection
- a start without waiting, and moving anywhere at once, even in videos that last for hours
- live streams, search, home, channels, comments and captions
- **signing in** with the Google account of your phone: recommendations, subscriptions, history, Watch later, liked
  videos and your playlists
- the number of likes, and dislikes from [Return YouTube Dislike](https://returnyoutubedislike.com)

## YouTubeFix or YouTube (GData) Revival?

Use [YouTube (GData) Revival](youtube-gdata.md) if you have no root or Android 5 and newer, another version of the app, or
want more settings. Both can be on at the same time; YouTube 5.18.5 then uses YouTubeFix.

## Setup

1. Install YouTube 5.18.5 and turn the tweak on. PLE asks for root.
2. Open YouTube. The first start takes a few seconds longer.

3. To sign in, open the menu on the left and choose your account. It has to be in the phone's settings already.

After you install the app again, turn the tweak off and on.

## Settings

- **Show dislikes** (on): start YouTube again after a change.

## What it changes

A few hundred bytes in the copy of the app's code that Android made when the app was installed, and two files in
`/data/local/ple`. The APK is not touched. Turning the tweak off puts everything back.

## Not there yet

Other versions of the app, writing comments, and adding what you watch to your history. Liking, subscribing and saving to
playlists go to your account too, but are not tested yet.
