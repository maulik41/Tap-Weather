# Privacy Policy — Tap Weather

_Last updated: 2026-05-27_

Tap Weather is a free weather app. This policy explains what information the app accesses, how it is used, and what is and isn't shared.

## What the app accesses

- **Approximate or precise device location** — _only when you tap the "📍 Use my location" button._ Your location is used to determine which city to show weather for. It is not stored on any server we control and is never associated with you personally.
- **Your IP address** — when "📍 Use my location" is tapped *and* GPS is unavailable, the app contacts public IP-geolocation services (ipwho.is, ipapi.co, BigDataCloud) to estimate a coarse city based on your IP. These services receive your IP as a normal part of every internet request. We do not store this.
- **Weather data requests** — for any city you view, the app sends that city's latitude and longitude to **Open-Meteo** (open-meteo.com) to retrieve a current forecast. Open-Meteo does not require an account and does not personally identify users.

## What the app stores on your device

Stored locally via Android `SharedPreferences` / iOS `UserDefaults`:

- Your saved **home city** (name, country, coordinates).
- Your **recent searches** list (last 10 cities).
- Cached **weather rankings** (top hot/cold city temperatures) — to load instantly on launch.

This information never leaves your device.

## What the app does NOT do

- It does **not** create user accounts.
- It does **not** include ads, trackers, or analytics SDKs.
- It does **not** sell or share any personal data.
- It does **not** access your contacts, photos, microphone, or files.

## Third-party services contacted

| Service | URL | Purpose |
|---|---|---|
| Open-Meteo | open-meteo.com | Weather forecast for the displayed city |
| Open-Meteo Geocoding | geocoding-api.open-meteo.com | Search results for cities outside the bundled dataset |
| ipwho.is | ipwho.is | IP-based location fallback (only if you tap "Use my location" and GPS fails) |
| ipapi.co | ipapi.co | Same purpose, second fallback |
| BigDataCloud | api.bigdatacloud.net | Reverse-geocode GPS coordinates into a city name |

Each request is a single short-lived HTTPS call. We do not maintain any servers ourselves.

## Permissions used

- `INTERNET` — to fetch weather forecasts.
- `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` — requested only when you explicitly tap the location button. Denying these still leaves the app fully functional via manual city search.

## Children's privacy

The app does not knowingly collect any personal information from children under 13.

## Changes to this policy

Future updates will be reflected on this page and dated at the top.

## Contact

Open an issue at the project's source repository or email the developer.
