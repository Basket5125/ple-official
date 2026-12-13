# Google Now Revival — `net.ple.google-now` 0.1.0

**Root:** optional (needed to unlock Now for an account that never opted in)

Brings Google Now cards back to the old **Google Search** app 3.x (tested with 3.1.24 on Android 4.4). PLE
answers the retired Now backend itself and nothing from it goes to Google. Cards:

- **Weather** for your location (or the `city` setting): Open-Meteo, place name from BigDataCloud.
- **News**: top stories from Google News RSS, with **More**.
- **Football scores**: ESPN, the leagues you pick.
- **Stock quotes**: Yahoo Finance.
- **Exchange rates**: NBP (priced in PLN).
- **Photo spots nearby**: Wikipedia articles with photos within 1.5 km.

The three-dot menu on each card and **Customize Google Now** (Sports, Stocks, Places, Everything else) work. A
"No" answer hides that card type.

## Turning it on
1. Install the tweak and turn it on in PLE.
2. With root, turn on the **Unlock Google Now** feature. Today's Play services make the Google app refuse Now for
   accounts that did not opt in years ago. The feature records the opt-in in the Google app's settings and stops the
   app once. Turning it off removes only what it added.
3. Open the Google app and swipe up or tap the Now cards.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `city` | — | City for weather when the phone sends no location |
| `news_enabled` | on | News cards |
| `currencies` | `EUR,USD` | Currency codes |
| `stocks` | `WIG20.WA,CDR.WA,^GSPC` | Yahoo symbols |
| `sports_leagues` | `eng.1,uefa.champions` | ESPN league codes |
| `sports_teams` | — | Only matches of these teams (parts of names) |

## Limits
No commute, Home/Work, TV, flights, packages or reminders cards. Adding a team or stock from Customize and voice
actions are not supported yet. Polish Ekstraklasa scores are not available from ESPN.
