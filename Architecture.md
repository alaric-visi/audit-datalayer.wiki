# Architecture

Audit DataLayer separates pure auditing logic (`src/engine/`) from UI presentation (`src/app/`) and server-side fetching/browser capture (`netlify/lib/`). The exact same HTTP handlers power **Vite dev/preview**, **Netlify Functions**, and the **standalone Node.js production server** (`server.mjs`).

## System Flow

```mermaid
flowchart LR
    UI["React SPA\n(src/app/)"]
    Engine["Pure TS Audit Engine\n(src/engine/)"]
    Shared["Shared Vendors & Types\n(src/shared/)"]

    FetchAPI["GET /api/fetch-page\n(netlify/lib/page-proxy.ts)"]
    CaptureAPI["GET /api/capture-page\n(netlify/lib/browser-capture.ts)"]
    Guard["Local HTTP/CONNECT\nSSRF Guard Proxy"]
    Chrome["Headless Chromium\n(puppeteer-core)"]
    Target["Target Webpage &\nGTM Container (gtm.js)"]

    UI --> Engine
    Engine --> Shared
    Engine --> FetchAPI
    Engine --> CaptureAPI
    FetchAPI -->|"DNS-checked HTTP(S)"| Target
    CaptureAPI --> Chrome
    Chrome --> Guard
    Guard -->|"DNS-checked HTTP(S)"| Target
```

## Layer Breakdown

### 1. Pure Auditing Engine (`src/engine/`)
Contains zero React or Node-specific imports so it runs in the browser and in Vitest/JSDOM:
- **Orchestration**: `scan.ts` coordinates static URL fetches, pasted HTML analysis, Googlebot comparisons, and headless browser runtime captures.
- **Rules Catalog**: `rules.ts` assigns every finding a stable ID, severity, human-readable title, fix guidance, and documentation link.
- **Schema Pipeline**: `schema-extraction.ts`, `schema-validation.ts`, `schema-suggestions.ts`.
- **Tracking Pipeline**: `tracking-extraction.ts`, `tracking-validation.ts`, `gtm-container.ts`, `js-literal.ts`, `ads-audit.ts`, `click-ids.ts`.
- **Runtime & Consent Pipeline**: `runtime-analysis.ts`, `hit-decoding.ts`, `consent-comparison.ts`.
- **Search Pipeline**: `page-essentials.ts`, `robots-txt.ts`.
- **Reporting**: `report.ts` produces the prioritized client report and HTML, CSV, Markdown, and JSON exports.

### 2. Shared Layer (`src/shared/`)
Used by both the browser bundle and server handlers:
- `api-types.ts` — Shared request/response contracts for `/api/fetch-page` and `/api/capture-page`.
- `vendors.ts` — Single source of truth for tracking vendor URL patterns, hit interception rules, and CMP selectors.

### 3. React Interface (`src/app/`)
- `DatalayerExplorer.tsx` — Top-level studio layout.
- `ScanForm.tsx` — URL and Paste/Upload HTML forms, user-agent selector, consent test mode, and click-ID test toggle.
- `useScan.ts` — Scan lifecycle, cancellation (`AbortController`), and live scan log.
- `ScanResults.tsx` & `results/` — Tabbed result views (**Structured data**, **Tracking**, **Runtime**, **Search**, **Issues**, **Report**).

### 4. Backend Adapters (`netlify/` & `server.mjs`)
- **Netlify Functions**: `netlify/functions/fetch-page.mts` and `netlify/functions/capture-page.mts` expose `/api/fetch-page` and `/api/capture-page` with Netlify edge rate limits.
- **Standalone Node Server**: `server.mjs` + `netlify/lib/node-server.ts` serve `dist/` and the esbuild-bundled API handlers (`dist-server/api.mjs`) with built-in rate limiting, concurrency caps (`MAX_CAPTURES`), optional Basic Auth (`ACCESS_PASSWORD`), and CSP/security headers.
- **Vite Dev/Preview Middleware**: `vite.config.ts` mounts the same handlers directly during `npm run dev` and `npm run preview`.
