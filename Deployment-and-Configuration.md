# Deployment & Configuration

## Prerequisites

- **Node.js 22.22.2+** (or 24.15+)
- For local headless Chromium capture (`/api/capture-page`), install Chrome, Chromium, or Edge (auto-detected), set `CHROME_EXECUTABLE_PATH`, or connect a remote browser via `BROWSER_WS_ENDPOINT`.

---

## Environment Variables

Copy `.env.example` to `.env` for local overrides:

### Headless Browser Settings (All Runtimes)

| Variable | Description |
| --- | --- |
| `CHROME_EXECUTABLE_PATH` | Path to a local Chrome/Chromium binary (e.g., `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`) |
| `BROWSER_WS_ENDPOINT` | Remote browser WebSocket endpoint (e.g., Browserless) instead of launching local Chromium |
| `CHROMIUM_PACK_URL` | Custom tarball URL for `@sparticuz/chromium-min` to speed up serverless cold starts |

### Standalone Server Settings (`npm start` only)

| Variable | Default | Description |
| --- | --- | --- |
| `HOST` | `127.0.0.1` | Bind address (loopback only by default) |
| `PORT` | `8765` | HTTP listening port |
| `ACCESS_PASSWORD` | — | Enables HTTP Basic Auth (any username, this password) |
| `TRUST_PROXY` | `0` | Set to `1` behind a reverse proxy that sets `X-Forwarded-For` |
| `MAX_CAPTURES` | `2` | Maximum concurrent headless browser captures |

---

## Deploying to Netlify

Connect this repository to Netlify. `netlify.toml` automatically configures:

- **Build command**: `npm run build` (runs `tsc --noEmit`, `vite build`, and `npm run build:server`)
- **Publish directory**: `dist`
- **Functions**: `netlify/functions/` (`esbuild` bundler)
  - `netlify/functions/fetch-page.mts` → `/api/fetch-page` (60 req/min rate limit)
  - `netlify/functions/capture-page.mts` → `/api/capture-page` (6 req/min rate limit)
- **Security headers**: CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and `Cross-Origin-Opener-Policy`.

---

## Running as a Standalone Node.js Server

```bash
npm install
npm run build
PORT=8765 ACCESS_PASSWORD=your-secret npm start
```

After `npm run build`, `dist/` and `dist-server/api.mjs` are self-contained—you can prune devDependencies (`npm ci --omit=dev`) for slim production containers.
