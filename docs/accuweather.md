# AccuWeather Revival — `net.ple.accuweather` 0.2.4

**Root:** not required (works in no-root VPN mode)

Revives the old **AccuWeather app (3.0.x)** and the **Samsung TouchWiz AccuWeather widget**
(`com.sec.android.daemonapp`, `com.sec.android.widgetapp.ap.hero.accuweather`) with free data.

## What works
- Current conditions, hourly and 15-day forecast: [Open-Meteo](https://open-meteo.com).
- City search; the name of the place at your location comes from BigDataCloud reverse geocoding.
- Samsung widget: city search, current location, weather, and the pins on the world map.
- Radar map: CARTO base map + RainViewer radar frames.

## Not supported
- Satellite layer, videos (Brightcove) and news: answered empty so the weather update still runs.

## Requirements
- Root or no-root mode; `ca_trust`. No settings, no account.
