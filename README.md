# PLE Official

Official tweak repository for [PROJECT:Legacy](https://github.com/Basket5125/ProjectLegacy) (PLE), the tweak manager that
brings old Android apps (2.3–5.1) back to life.

## Add it to PLE

In the PLE manager open **Browse → Add repository** and enter:

```
https://raw.githubusercontent.com/Basket5125/ple-official/main
```

Every package and the index are signed with the PLE Official key:

- key id: `4ad5b32ce9f9569d`
- public key: [`ple-official.pub`](ple-official.pub)

PLE builds trust this key out of the box.

## Tweaks

| Tweak | Version | Revives |
|---|---|---|
| net.ple.accuweather | 0.2.6 | AccuWeather app and Samsung weather widget |
| net.ple.allegro | 0.2.2 | Allegro |
| net.ple.gecko-webview | 0.2.1 | Web pages inside apps, with GeckoView 162 (Android 4.1–4.4, root) |
| net.ple.genie-news | 0.1.2 | Google News & Weather |
| net.ple.google-now | 0.2.0 | Google Now cards in the Google Search app 3.x |
| net.ple.gmaps | 0.1.5 | Google Maps 7.x (kill switch bypass) |
| net.ple.instagram | 0.6.1 | Instagram 6.x, 7.5 |
| net.ple.musically | 0.4.0 | musical.ly 1.1.2 (with TikTok videos) |
| net.ple.pinterest | 0.1.6 | Pinterest |
| net.ple.play-music | 0.3.0 | Google Play Music 5.x with an active subscription and music from YouTube Music |
| net.ple.samsung-keyboard | 0.1.0 | Languages with autocorrection in the Samsung keyboard of Android 4.x |
| net.ple.samsung-gecko | 0.1.0 | Samsung Browser 1.5.28 (Galaxy S4, root) draws pages with Gecko 162 |
| net.ple.spotify | 0.5.2 | Spotify 1.2.0 (2014) and 3.2.0 (2015), with music from YouTube Music and, if you like, your own Spotify playlists |
| net.ple.tlsfix | 0.3.0, 0.2.1 | Modern HTTPS for old apps |
| net.ple.touchwiz | 0.1.0 | TouchWiz Debloat: a lighter TouchWiz (Android 4.1–4.4, root) |
| net.ple.tunein | 0.1.1 | TuneIn Radio 11.x (HTTPS stations, logos) |
| net.ple.vine | 0.2.0 | Vine 2.0.2 with the real Vines, saved by diVine, and YouTube Shorts if you want them (root) |
| net.ple.whatsapp | 0.5.2 | WhatsApp 2.11 and 2.12 |
| net.ple.youtube-fix | 0.2.1 | YouTube 2.4.4 to 12.34.55 (ten versions) with a backend inside the app: no proxy, sign-in, comments (root, Android 4.1–4.4) |
| net.ple.youtube-gdata | 0.6.2 | YouTube 4.x–5.x (GData), 5.10–5.18, 10.x–14.x and 15.33–17.39 with Shorts (InnerTube) |

## Layout

`index.json` + `index.json.sig` (signed index), `packages/` (the `.ple` files), `icons/`. Maintained with
`ple repo add` / `ple repo remove`; never edit `index.json` by hand (the signature would break).

Per-tweak documentation: [docs/](docs/README.md).
