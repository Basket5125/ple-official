# Google Maps Kill Switch Bypass — `net.ple.gmaps` 0.1.5

**Root:** not required (works in no-root VPN mode)

Lets **Google Maps 7.x** start again. Google answers these versions' client-parameters request with a kill-switch
page (`KillSwitchFragment`) that covers the app.

## How
Requests to `/glm/mmap` on `clients4.google.com` and `www.google.com` go to Google unchanged; in the answer only
the kill-switch page is removed. A kill switch the app saved earlier is cleared on the next start.

## Requirements
- Works **without root**; `ca_trust`. No settings.
- Maps data itself still comes from Google, so what Google still serves for 7.x is what you get.
