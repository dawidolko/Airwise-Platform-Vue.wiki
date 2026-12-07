# FAQ

### Do I need an API key?

No. GIOŚ and Open-Meteo are public and keyless, and `.env.example` is empty.

### The GitHub description mentions OpenAQ. Is it used?

No. OpenAQ was removed on 2026-12-03 because it needs a key (see [CHANGELOG.md](https://github.com/dawidolko/Airwise-Platform-Vue/blob/main/CHANGELOG.md)). The app runs on GIOŚ and Open-Meteo only.

### How fresh is the data?

Station snapshots refresh hourly at minute 7 (UTC) and the site is redeployed when they change. The forecast for your own place is fetched live from Open-Meteo in the browser. A snapshot older than three refresh intervals is labelled stale.

### Does my location leave the device?

The browser sends the coordinates of the chosen place to Open-Meteo to get the forecast (and the search text to its geocoding API). The advice is computed locally, and Airwise has no backend.

### Do alerts work when the tab is closed?

Alerts use the browser Notification API with a check every 30 minutes from the open page (`src/stores/alerts.ts`). Settings are kept in `localStorage`. There is no push server, so nothing is checked while the site is closed.

### Are GIOŚ readings verified?

No. They are current, unverified measurements, and GIOŚ asks that the source be named wherever they are shown.

### What happens if GIOŚ is partly down?

`gios.mjs` fails without writing when fewer than half of the stations could be read or the API shape changed, so the last good snapshot stays.

### Which port does the dev server use?

Vite's default, http://localhost:5173. `npm run preview` and the browser tests use 4173.

### Which Node version?

Node 24 or newer (`engines`, `.nvmrc`).
