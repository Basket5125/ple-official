# Samsung Browser Gecko (Root) — `net.ple.samsung-gecko` 0.1.0

**Root:** required

Samsung Browser keeps its interface, and pages are drawn by GeckoView 162 (the Firefox engine).

**Needs:** Samsung Browser 1.5.28 (Galaxy S4, Android 4.4) and the **Gecko WebView** tweak, installed and on. With
that tweak off, or for another browser build, the browser works as before.

## How to use it
1. Turn on **Gecko WebView**.
2. Turn this tweak on. Open the browser again.

Turning the tweak off puts the original browser back.

## Works
- links from other apps and typed addresses, back, address bar, title, loading bar
- history, downloads, file upload, long press on links and images
- copy and share of selected text, keyboard
- the lock beside secure addresses, sign-in dialogs, location requests
- tabs come back after the browser is closed
- settings: JavaScript, images, pop-ups, cookies, clear cache
- **Other** under the settings list: ad blocking with own rules, small thumbnails, light pages, black background, own
  user agent

Secret tabs stay with Samsung's engine.

## Limits
- Back and forward history of a tab is lost when the browser closes.
- After turning the tweak off, tabs opened with it show only a link to their address.
- A restored tab may flash that link before the page loads.
- Scrolling may stutter.
- No Player button, parental control or "close tabs on exit".

No Samsung code is included: the tweak changes 9 bytes of the browser on your phone.
