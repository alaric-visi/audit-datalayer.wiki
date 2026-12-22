# Audit DataLayer Wiki

Welcome to the **Audit DataLayer** documentation. Audit DataLayer is a standalone TypeScript & React auditing studio for inspecting any webpage's **Schema.org structured data**, **Google Tag Manager (GTM) containers**, **GA4 / Google Ads / Floodlight tags**, **`dataLayer` pushes**, **Google Consent Mode**, and **Search / SEO essentials**—both statically from HTML source and dynamically in headless Chromium.

![Audit DataLayer Studio Overview](https://raw.githubusercontent.com/alaric-visi/audit-datalayer/main/docs/screenshots/overview.png)

## Documentation Index

| Page | What it covers |
| --- | --- |
| **[[Architecture]]** | System topology, shared client/server design, and repository layout |
| **[[Auditing Engines\|Auditing-Engines]]** | Deep dive into Schema.org, Tracking/GTM, Runtime/Consent, Search, and Client Reporting |
| **[[Security Model\|Security-Model]]** | SSRF protection, DNS-rebinding guards, Chromium isolation, and self-hosting guidance |
| **[[API Reference\|API-Reference]]** | Parameters, response payloads, and error codes for `/api/fetch-page` and `/api/capture-page` |
| **[[Deployment & Configuration\|Deployment-and-Configuration]]** | Netlify, standalone Node.js (`server.mjs`), environment variables, and reverse-proxy setup |
| **[[Local Testing Guide\|Local-Testing-Guide]]** | Testing locally with `test-data/sample-ecommerce-audit.html`, Vitest, and CI |

## Quick Start

```bash
git clone https://github.com/alaric-visi/audit-datalayer.git
cd audit-datalayer
npm install
npm run dev
```

Open `http://localhost:5173`, switch to **Paste HTML**, and upload `test-data/sample-ecommerce-audit.html` to run a complete local audit immediately.
