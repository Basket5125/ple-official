# Pinterest Revival — `net.ple.pinterest` 0.1.6

**Root:** not required (works in no-root VPN mode)

Revives **Pinterest 3.x (2014)**. Every `/v3/` call goes to Pinterest's own `api.pinterest.com` with the request
signature today's app adds. The update check is answered "no update".

## Guest mode
Sign in with user name `guest` and any password to browse without an account. A real account sign-in is passed
to Pinterest unchanged.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `images_http` | on | Load images over plain HTTP from pinimg.com (faster on old phones) |
| `guest_feed` | `home_decor` | Category shown as the guest home feed |
| `access_token` | — | Pinterest access token (optional, secret) |
