# Chapel & Vale

The public Chapel & Vale website, deployed through GitHub Pages at
`chapelandvale.com`.

## The live site: `v2/`

Since December 2026 the site is `v2/`: one static page, the Chapel & Vale
wordmark with the turning C&V sculpture. `.github/workflows/pages.yml`
publishes the folder as it is on every push to `main`. There is no build step.

- `v2/index.html` is the page.
- `v2/fonts/` holds the Inter subset it uses, with Inter's licence.
- `v2/media/sculpture-v2-*` are the posters (AVIF, WebP, JPEG) and the videos
  (AV1, HEVC, H.264) at 1920 and 1080 wide.

The page and its media are made in the separate sculpture project and copied
here unchanged. To update the site, replace those files and push to `main`.

This repository began as a copy of `sqoax/chapel-and-vale`, with its full
history. The fund site described below (the Vite app in `src/` and the
Cloudflare Worker in `worker-api/`) is kept as it was, but its frontend is no
longer deployed from here. The Worker is deployed by hand with Wrangler and is
unaffected.

## The fund site (no longer deployed)

## Architecture

```text
GitHub repository
  → GitHub Actions
  → static Vite build
  → GitHub Pages / chapelandvale.com

Cloudflare Worker market-data service
  → Alpaca IEX
  → fund accounting
  → contribution-adjusted performance accounting
  → persistent D1 NAV observations and capital bases
  → sanitized /api/fund and /api/history
  → browser
```

GitHub Pages cannot run the market-data service. The production frontend does
not contain Alpaca credentials; it receives sanitized public fund data from the
Worker URL configured as `VITE_FUND_API_URL`.

## Frontend development

Requirements: Node.js 22.13 or newer.

```bash
npm install
npm run dev
```

Vite prints the local frontend URL, normally `http://localhost:5173`.

## Local market-data service

Copy `.env.example` to `.env.local`, fill in the Alpaca credentials, and run:

```bash
npm run dev:api
```

Keep that command running alongside `npm run dev`. Vite proxies local `/api`
requests to `http://localhost:8787`.

## Production market data

The production API is in `worker-api/`. Alpaca credentials are encrypted
Cloudflare Worker secrets, while D1 stores at most one genuine NAV observation
per minute. The Worker exposes:

- `GET /api/fund`
- `GET /api/history`

Run `npm ci --prefix worker-api` and `npm test --prefix worker-api` for local
Worker tests. Deployment uses `npm run deploy --prefix worker-api`. Secrets are
set interactively with Wrangler and must never be placed in this repository.
Apply pending D1 migrations before deploying a Worker version that depends on
them: `npx wrangler d1 migrations apply chapel-vale-fund-history --remote --config worker-api/wrangler.jsonc`.

## Deployment

Every push to `main` runs lint, tests, a production build, and GitHub Pages
deployment. The custom domain is configured in the repository's Pages settings;
`public/CNAME` is retained as a portable declaration for static-hosting tools.
The Pages build receives the public API URL from the repository variable
`VITE_FUND_API_URL`; it is not a credential.

Useful commands:

- `npm run build` — create the static Pages artifact in `dist/`
- `npm test` — build and run accounting/security checks
- `npm run lint` — run static checks
