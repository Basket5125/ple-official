# TuneIn Radio: HTTPS stations — `net.ple.tunein` 0.1.1

**Root:** not needed

Old TuneIn Radio (11.x, `tunein.player`) still loads its station list from the live OPML API over plain HTTP,
but most stations now stream over HTTPS with TLS 1.2, which the app's player cannot open ("A stream connection
error"). PLE rewrites the HTTPS stream links in TuneIn's answers to a local relay on `opml.radiotime.com`; the
relay opens the real stream with modern TLS and passes the audio through. Playlists (.pls/.m3u/.m3u8) fetched
through the relay are rewritten the same way. Station logos, now linked over HTTPS, are loaded from the same
TuneIn CDN over plain HTTP.

## Requirements
- TuneIn Radio 11.x. Tested with 11.3 on Android 4.4.2.
- No CA trust and no root: only plain-HTTP traffic to `opml.radiotime.com` is intercepted.

## Settings
None.

## Limits
- The Live tab (TuneIn's own feed) stays empty.
- Sign-in, favorites sync and ads are not revived.
