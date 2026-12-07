# Deployment

Hosted on GitHub Pages at https://airwise.dawidolko.pl (root `CNAME`, copied into `dist/` by `postbuild.mjs`).

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/Airwise-Platform-Vue/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`, and `gh workflow run deploy.yml` from the data workflow.

**Job `verify`** (Node 24, 25 min): `npm ci`, `check:secrets`, `typecheck`, `lint`, `format:check`, `npm test`, `npm audit --audit-level=high`, `npm run build`, Chromium install, `npm run test:e2e` on the built site, upload `dist/`.

**Job `deploy`**: `actions/deploy-pages@v4`. Concurrency group `pages`.

## Workflow: `update-data.yml` ("Refresh data")

File: [.github/workflows/update-data.yml](https://github.com/dawidolko/Airwise-Platform-Vue/blob/main/.github/workflows/update-data.yml)

**Triggers**

- `schedule`: `cron: '7 * * * *'` (every hour at minute 7, UTC)
- `workflow_dispatch`

**Steps** (Node 24, 15 min, concurrency group `update-data`)

1. `npm run fetch:all`: GIOŚ API (`api.gios.gov.pl/pjp-api/v1/rest`) into `data/gios/`, then Open-Meteo Air Quality API (`air-quality-api.open-meteo.com/v1/air-quality`) into `data/open-meteo/cities.json`.
2. `npm run check:data`.
3. If `data/` changed: commit `chore(data): refresh snapshots`, rebase, push to `main`, then `gh workflow run deploy.yml --ref main`.

Permissions: `contents: write`, `actions: write`. `GH_TOKEN` comes from `github.token`.

## Environment variables

`.env.example` is empty: no keys. Variables used by tooling:

| Name | Purpose |
| --- | --- |
| `TEST_BASE_URL` | Run browser tests against an existing site instead of the built-in server |
| `PORT` | Port for the built-in test server (default 4173) |
| `GH_TOKEN` | Set from `github.token` in the data workflow to trigger the deploy |

GitHub Pages sends no custom headers, so the CSP is a meta tag in `index.html`.
