# Airwise

![Airwise: a picture of the project above a band with its logo, its name and airwise.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Airwise-Platform-Vue/images/banner.jpg)

Airwise reads air quality measurements and forecasts and turns them into decisions instead of numbers: when to air the flat, when to go for a run, when to keep a child indoors. In Poland it uses the monitoring stations of the Chief Inspectorate of Environmental Protection (GIOŚ); the hourly forecast for any place comes from Open-Meteo. Polish is at `/`, English at `/en/`.

It is a static Vue 3 site prerendered with vite-ssg and served by GitHub Pages. An hourly GitHub Actions job commits station snapshots to `data/`; the forecast for your exact place is fetched by the browser from Open-Meteo, and the advice is computed on the device.

**Live site:** https://airwise.dawidolko.pl

## Features

- Plain answers from the forecast, such as "air the room now" or "best time to run: 18:00".
- Nearest station with PM2.5, PM10, NO2 and O3, compared with WHO guidelines.
- Hour-by-hour forecast for the next three days.
- Map of every GIOŚ station with the current index, plus a page per station.
- Browser notifications when the index at your place crosses a level you choose.
- Home page card with the air in Warsaw and the 18 voivodeship capitals; snapshots older than three refresh intervals are labelled stale.
- Light and dark theme, keyboard use throughout, a table next to every map and chart.

![Airwise home page in light mode, with the photographic hero and live widgets](https://raw.githubusercontent.com/dawidolko/Airwise-Platform-Vue/main/docs/screenshots/home-light.webp)

![The answers and the hour-by-hour forecast for Warsaw](https://raw.githubusercontent.com/dawidolko/Airwise-Platform-Vue/main/docs/screenshots/forecast.webp)

## Data sources

| Source | Used for |
| --- | --- |
| GIOŚ API (`api.gios.gov.pl/pjp-api/v1/rest`) | Polish stations, current measurements and index (hourly job) |
| Open-Meteo Air Quality API | Forecast for the 18 voivodeship capitals (hourly job) and for the visitor's place (in the browser) |
| Open-Meteo Geocoding API | Place search in the browser |

Both are public and keyless. Details: [.docs/data-sources.md](https://github.com/dawidolko/Airwise-Platform-Vue/blob/main/.docs/data-sources.md).

![The station map](https://raw.githubusercontent.com/dawidolko/Airwise-Platform-Vue/main/docs/screenshots/map.webp)

## Tech stack

From [package.json](https://github.com/dawidolko/Airwise-Platform-Vue/blob/main/package.json):

- Vue ^3.5.46, vue-router ^5.6.0, Pinia ^4.1.0, `@unhead/vue`, Lucide icons
- Vite ^8.4.0 with vite-ssg ^28.3.0, TypeScript ^6.0.3, vue-tsc
- MapLibre GL ^6.20.0 (OpenFreeMap tiles), Apache ECharts ^6.1.0
- Vitest 5 with `@vue/test-utils` and jsdom; Playwright with `@axe-core/playwright`
- ESLint 10, Prettier 3; Node >= 24

Airwise is paired with [Skyboard](https://skyboard.dawidolko.pl), which covers flights and airports.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT. The data belongs to its sources.
