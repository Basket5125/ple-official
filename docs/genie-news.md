# Google News & Weather (Genie) Revival — `net.ple.genie-news` 0.1.2

**Root:** not required (works in no-root VPN mode)

Revives the **Google News & Weather widget app (1.3.x)**. Its requests to `www.google.com/m/appreq` are answered
with current Google News RSS headlines and Open-Meteo weather. Other `www.google.com` paths go to Google unchanged.

## Settings
| Key | Default | Meaning |
|---|---|---|
| `edition` | `auto` | Google News edition |
| `useDeviceLocation` | on | Weather for the phone's location |
| `weatherCity` | Warszawa | City used when location is off or unknown |
