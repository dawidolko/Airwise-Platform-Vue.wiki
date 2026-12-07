# Architecture

A prerendered Vue 3 app. Station data comes from committed snapshots; the place-specific forecast is fetched live by the browser.

## Folder structure

```text
Airwise-Platform-Vue/
├── .docs/               architecture, data sources, roadmap, TODO
├── .github/workflows/   deploy.yml, update-data.yml
├── .tools/scripts/      secrets scan, brand assets, images, screenshots, font subsetting
├── data/
│   ├── gios/            current.json, sensors.json
│   └── open-meteo/      cities.json
├── lang/                pl.json, en.json
├── public/              static files
├── scripts/
│   ├── fetch/           gios.mjs, open-meteo.mjs, check-data.mjs, lib.mjs
│   └── build/           postbuild.mjs, redirects.json
├── src/
│   ├── components/      StationMap, ForecastChart, DecisionList, PlacePicker, ...
│   ├── lib/             advice, aqi, forecast, geo, theme, json-ld, ...
│   ├── pages/           Home, Map, Station, Alerts, About, Support, NotFound
│   ├── router/routes.ts Polish routes at the root, English under /en
│   └── stores/          Pinia: alerts, forecast, place, sky
└── tests/               unit (Vitest) and e2e (Playwright) suites
```

## Data flow

```mermaid
flowchart LR
  G[GIOŚ API] --> J1[scripts/fetch/gios.mjs]
  O[Open-Meteo Air Quality API] --> J2[scripts/fetch/open-meteo.mjs]
  J1 --> D[(data/*.json)]
  J2 --> D
  D --> C[check:data]
  C -->|commit + gh workflow run| B[deploy.yml: vite-ssg build]
  B --> P[GitHub Pages]
  P --> BR[Browser]
  BR -->|place forecast + geocoding| O
  BR --> A[advice computed on device]
```

## Notes

- **gios.mjs** reads the station list, sensors (cached for a week), the index of every station and the last 30 hourly readings of PM2.5, PM10, NO2 and O3. It stays near 400 requests a minute against a 1,500/min limit, and fails without writing if the API changes shape or fewer than half of the stations could be read.
- **open-meteo.mjs** fetches 72 hours of forecast for the 18 voivodeship capitals in a single request.
- **postbuild.mjs** copies `CNAME`, adds `.nojekyll`, turns the prerendered `/404` into `404.html`, writes redirect pages for old Polish URLs and writes `sitemap.xml` with PL/EN alternates.
- The CSP is a meta tag in `index.html`; `connect-src` allows only Open-Meteo (air quality and geocoding) and OpenFreeMap tiles.

More: [.docs/architecture.md](https://github.com/dawidolko/Airwise-Platform-Vue/blob/main/.docs/architecture.md).
