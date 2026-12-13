# Allegro Revival — `pl.allegro` / `net.ple.allegro` 0.2.2

**Root:** not required (works in no-root VPN mode)

Revives **Allegro 4.0.1 (2015)** for browsing. Its server `api.natelefon.pl` is gone; the tweak answers the app
itself: categories, search (paging, sorting) and offers. Pictures come from `a.allegroimg.com` through PLE.

## Backends (setting `backend`, default `auto`)
- **Edge** (`edge.allegro.pl`, today's app API): no keys. Protected by DataDome: when Allegro asks for a check,
  PLE shows a notification that opens allegro.pl in your browser. Pass the check there; the tweak reuses that
  browser's cookie.
- **API** (`api.allegro.pl`): needs your own free developer app (Client ID + Client Secret from
  apps.developer.allegro.pl). Adds seller ratings.

## Settings
| Key | Meaning |
|---|---|
| `backend` | `auto`, Edge or API |
| `datadome_cookie` | DataDome cookie (optional, secret) |
| `browser_user_agent` | User-Agent of the browser that passed the check (optional) |
| `client_id` / `client_secret` | Your Allegro developer app (API backend) |

## Not supported
Signing in, buying, bidding, watching, deals, the full offer description (a link to allegro.pl is shown).
