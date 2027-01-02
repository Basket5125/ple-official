# Vine Revival — `net.ple.vine` 0.2.0

**Root:** **required** · Vine 2.0.2 (`co.vine.android`, 2014) · Android 4.0 to 4.4

Vine closed in January 2017. This tweak brings the old app back **with the real Vines**: KingBach, Thomas Sanders, Lele
Pons, Zach King and many thousands of others, with their original dates and numbers of likes.

The videos come from [diVine](https://divine.video), a project that saved a large part of Vine and lets other apps use
it. Many thanks to them!

## What works
- Home, Popular now, On the rise, Most loops and 16 channels
- Profiles, tags and search for people and tags
- Comments that people write on diVine today (read only). The old ones were not saved
- Likes, revines and following. They stay on your phone
- **YouTube Shorts**, if you want them (new in 0.2.0)

## How to use it
1. Install Vine 2.0.2. PLE does not include the app.
2. Turn the tweak on.
3. Open Vine, choose **Sign in now** at the bottom and type **any** e-mail address and **any** password. They are not sent
   anywhere. The part before the @ becomes your name.

Follow a few people and Home shows their videos. Until then it shows the Vines with the most loops.

## YouTube Shorts in Vine
Open the tweak in PLE, find **Videos from** under Settings, choose one and press **Save**:

- `vine`: only the saved Vines (the default)
- `shorts`: only YouTube Shorts
- `both`: one of each in turn

Then open Vine again or pull the list down. Comments, channels, search and likes work for Shorts as well. You do not need a
YouTube account, and your likes are not sent to YouTube.

A Short is shown whole, with black at the sides. Only Shorts of up to 90 seconds appear. Each one is loaded before it
plays, usually 2 to 7 MB, so think of your data plan.

## Limits
- You cannot post videos, comments or messages. There is no Vine left to send them to.
- Not every Vine was saved. Some old profiles have no picture.
- "Sign in with Twitter" does not work. Use an e-mail address.
- Tested with Vine 2.0.2 on Android 4.4 (a Galaxy S4 and an emulator). Other versions are not tested.

## Problems
- **No Shorts for a while:** YouTube sometimes refuses to answer. The tweak then waits ten minutes. Try again later.
- **Explore stays white:** update Gecko WebView to 0.2.1 if you use it.
- **"Unable to connect" in the whole app:** turn the tweak off and on. Android may have renewed its copy of the app's code,
  for example after you installed Vine again.
