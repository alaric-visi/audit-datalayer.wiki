# Local Testing Guide

## Interactive Testing with the Built-In Fixture

The repository includes a comprehensive e-commerce HTML fixture at `test-data/sample-ecommerce-audit.html` designed to exercise every tab without needing outbound network access:

1. Start the app locally:
   ```bash
   npm run dev        # http://localhost:5173
   # or
   npm run build && npm start   # http://localhost:8765
   ```
2. Switch to the **Paste HTML** tab.
3. Click **Load .html file** and select `test-data/sample-ecommerce-audit.html`.
4. Click **Analyse HTML**.

### What the fixture exercises
- **Structured data**: JSON-LD `@graph` (`Organization`, `WebSite`, `BreadcrumbList`, `Product` with `@id` references, `"£149.99"` currency-in-price error, invalid `priceValidUntil`), a repairable trailing-comma JSON-LD block with a retired `FAQPage`, plus **Microdata** (`LocalBusiness`) and **RDFa** (`Offer`).
- **Tracking**: `GTM-W9X7K2Q`, `G-8K4M2P9Q1X`, `AW-1122334455`, retired `UA-12345678-1`, Consent Mode v2 defaults, `view_item` (string price warnings), `purchase` (missing `transaction_id`), `AddToCart` (naming suggestion + PII email warning), deferred click listener (`add_to_cart`), and a consent-gated `type="text/plain"` script.
- **Search**: Title, meta description, canonical, robots, `hreflang`, heading hierarchy, and Open Graph / Twitter cards.
- **Report**: Prioritized client summary with PDF, HTML, CSV, Markdown, and JSON exports.

---

## Automated Tests & Linting

| Command | Purpose |
| --- | --- |
| `npm test` | Run the full Vitest suite (`src/engine/*.test.ts`, `src/app/app.test.tsx`, `netlify/tests/*.test.ts`) |
| `npm run test:watch` | Run Vitest in interactive watch mode |
| `npm run typecheck` | Run `tsc --noEmit` |
| `npm run lint` | Run ESLint and Prettier checks |
| `npm run format` | Auto-fix lint and formatting issues |

GitHub Actions CI (`.github/workflows/ci.yml`) runs type-checking, linting, unit/integration tests, and production builds on every push and pull request.
