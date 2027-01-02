# Gecko WebView — `net.ple.gecko-webview` 0.2.1

**Root:** **required** · Android 4.1 to 4.4 · about 250 MB of storage · 1 GB of memory or more

Apps show web pages with Android's WebView. On Android 4.x it is from 2013 and fails on most of today's sites. This tweak
puts GeckoView 162, the engine of Firefox, in its place. Sign-in pages, help pages and news inside apps work again.

## How to use it
1. Turn the tweak on. It downloads the engine (85 MB), or takes it from the Download folder.
2. Restart the phone once.
3. Open `http://webview.ple.test` in an app to see which engine it has.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `mode` | All apps | Or only the listed apps |
| `apps` | empty | Package names. With "All apps" these keep the old WebView. Vine, AccuWeather and Roblox always do, because PLE makes their pages |
| `gpu` | off | Smoother scrolling. On some phones, such as the Galaxy S4, icons can be drawn wrong |

## Good to know
- The first page after a pause needs about two seconds on a Galaxy S4. After that the engine stays ready for ten minutes.
- Turning the tweak off puts Android's own files back. If Android keeps restarting, it starts without the change by itself.
- Google's own services, Chrome and the Samsung browser are left alone.

## Limits
- No camera and microphone for pages (the old WebView had none either).
- Android 5.0 and later is not supported. There the WebView is an app.
