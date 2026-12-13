# Google Now Revival — `net.ple.google-now` 0.2.0

**Root:** optional (needed to unlock Now for an account that never opted in)

Brings Google Now cards back to the old **Google Search** app 3.x (tested with 3.1.24 on Android 4.4). PLE
answers the retired Now backend itself and nothing from it goes to Google. Cards:

- **Weather** for your location (or the `city` setting): Open-Meteo, place name from BigDataCloud.
- **News**: top stories from Google News RSS, with **More**.
- **Football**: the last result and next match of the clubs where you are, in any country (Pogoń in
  Szczecin, Legia in Warsaw, Bayern in Munich; Wikidata and TheSportsDB), plus the ESPN leagues you pick.
- **Stock quotes**: your watchlist plus a different pick of today's biggest gainers and losers on every refresh
  (Yahoo Finance).
- **Exchange rates**: a different pick from 20 currencies on every refresh, or your own list, in your home
  currency (NBP).
- **Photo spots nearby**: Wikipedia articles with photos within 1.5 km.

The three-dot menu on each card and **Customize Google Now** (Sports, Stocks, Places, Everything else) work. A
"No" answer hides that card type.

## Turning it on
1. Install the tweak and turn it on in PLE.
2. With root, turn on the **Unlock Google Now** feature. Today's Play services make the Google app refuse Now for
   accounts that did not opt in years ago. The feature records the opt-in in the Google app's settings and stops the
   app once. Turning it off removes only what it added.
3. Optional, with root: turn on **Use the phone's location**. The cards then follow the phone's last GPS or
   network position instead of the `city` setting. Location must be on in the system settings.
4. Open the Google app and swipe up or tap the Now cards.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `city` | — | City used when there is no location from the app or the phone |
| `news_enabled` | on | News cards |
| `home_currency` | `PLN` | Currency the rates are shown in |
| `currencies` | — | Fixed currency codes; empty = random ones |
| `currency_count` | `2` | How many random currencies |
| `stocks` | — | Watchlist of Yahoo symbols (e.g. `CDR.WA`, `AAPL`) |
| `stock_movers` | `4` | How many of today's movers |
| `sports_local` | on | Local football clubs |
| `sports_leagues` | `eng.1,uefa.champions` | ESPN league codes |
| `sports_teams` | — | Only league matches of these teams (parts of names) |

## Limits
No commute, Home/Work, TV, flights, packages or reminders cards. Adding a team or stock from Customize and voice
actions are not supported yet. Movers come from US markets only.
