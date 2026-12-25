# Getting Started

## Prerequisites

- Node.js 24 or newer (`engines`, `.nvmrc` = `24`)
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/Airwise-Platform-Vue.git
cd Airwise-Platform-Vue
nvm use
npm ci
```

## Run and build

```bash
npm run dev       # vite, http://localhost:5173
npm run build     # vite-ssg build, then scripts/build/postbuild.mjs (CNAME, 404.html, redirects, sitemap)
npm run preview   # serve dist/ on port 4173
```

![Airwise home page in dark mode](https://raw.githubusercontent.com/dawidolko/Airwise-Platform-Vue/main/docs/screenshots/home-dark.webp)

## Data

```bash
npm run fetch:all          # fetch:gios then fetch:open-meteo
npm run fetch:gios
npm run fetch:open-meteo
npm run check:data         # shape check of data/
```

No keys are needed. `.env.example` is empty on purpose.

## Quality checks

```bash
npm run check:secrets
npm run typecheck      # vue-tsc --noEmit -p tsconfig.app.json
npm run lint
npm run lint:fix
npm run format
npm run format:check
npm test               # test:unit (vitest run) + check:data
npm run verify         # check:secrets, typecheck, lint, format:check, test, build
```

## Browser tests

Build first. The specs start their own small static server for `dist/` on port 4173 (`tests/e2e/serve.mjs`) unless `TEST_BASE_URL` points at a running site.

```bash
npm run build
npx playwright install chromium
npm run test:e2e        # test:theme, test:layout, test:a11y, test:crawl, test:contrast
```

## Other scripts

`npm run brand:assets`, `npm run screenshots`.
