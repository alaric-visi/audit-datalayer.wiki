# Auditing Engines

Audit DataLayer runs five coordinated auditing pipelines across static HTML and live headless Chromium sessions.

---

## 1. Schema.org Structured Data
*Modules: `schema-extraction.ts`, `schema-validation.ts`, `schema-suggestions.ts`*

![Structured Data and Rich Result Eligibility](https://raw.githubusercontent.com/alaric-visi/audit-datalayer/main/docs/screenshots/structured-data.png)

- **Multi-format extraction**: Parses **JSON-LD**, **Microdata**, and **RDFa** from inert DOM documents, normalizing every entity into JSON-LD shape with exact source locations and line numbers.
- **Forgiving JSON-LD repair**: Detects and reports CDATA/comment wrappers, inline comments, trailing commas, raw control characters inside strings, and multiple top-level objects in a single `<script type="application/ld+json">` block—while still recovering entities so the rest of the audit can proceed.
- **Graph `@id` resolution**: Builds a page-wide `GraphIndex` to follow `@id` links across Yoast-style `@graph` structures.
- **Google Rich Results eligibility**: Classifies entities as `eligible`, `warnings`, `invalid`, `retired`, or `limited` against Google Search Central requirements (including retired rich results like How-to, Sitelinks Search Box, Course Info, Claim Review, Practice Problems, and FAQ).
- **Suggested JSON-LD**: Generates corrected JSON-LD snippets fixing invalid values (such as currency symbols inside numeric prices) and filling missing fields from page metadata. Fields not present on the page are marked `REPLACE`; reviews and ratings are never fabricated.

---

## 2. Tracking, `dataLayer`, GTM & Google Ads
*Modules: `tracking-extraction.ts`, `tracking-validation.ts`, `gtm-container.ts`, `js-literal.ts`, `ads-audit.ts`*

![Tracking, Tag IDs, and dataLayer Inspection](https://raw.githubusercontent.com/alaric-visi/audit-datalayer/main/docs/screenshots/tracking.png)

- **Tag ID discovery**: Detects `GTM-*`, `G-*` (GA4), `GT-*` (Google tag), `UA-*` (retired Universal Analytics), `AW-*` (Google Ads), and `DC-*` (Floodlight) across inline scripts, loader tags, `<noscript>` iframes, and GTM containers while ignoring placeholder IDs.
- **First-party / server-side GTM**: Identifies custom `gtm.js` loader domains, renamed `dataLayer` variables, environment query parameters, and consent-gated scripts (`type="text/plain"`).
- **AST-based `dataLayer` extraction**: Parses inline scripts with `acorn` to extract `dataLayer.push(...)`, `gtag(...)`, and initial `dataLayer = [...]` calls, classifying timing (`load`, `deferred`, `consent-gated`) and marking runtime-computed values (`⟨…⟩`).
- **Static `gtm.js` container decoder**: Decodes published GTM containers without executing them—extracting version, tag types (`__googtag`, `__gaawe`, `__awct`, `__html`, etc.), plain-language trigger rules, auto-event listeners, GA4 event names, third-party vendors inside Custom HTML tags, and GTM-injected JSON-LD.
- **GA4 & PII validation**: Enforces GA4 event naming rules, reserved prefixes/names, collection limits (40-char names, 25 params, 100-char string values, 200 items, 27 custom item params), recommended ecommerce schemas (`purchase`, `view_item`, `add_to_cart`, etc.), legacy UA ecommerce keys, and PII/email leakage detection.
- **Google Ads conversion audit**: Checks conversion labels, values, currency, transaction IDs, duplicates, and click-ID storage across page source, GTM, and runtime hits.

---

## 3. Headless Chromium Runtime Capture & Consent Mode
*Modules: `netlify/lib/browser-capture.ts`, `runtime-analysis.ts`, `hit-decoding.ts`, `consent-comparison.ts`, `click-ids.ts`*

- **Zero-pollution hit interception**: Recognizes outbound hits from Google (GA4 on any first-party or Google host, Ads, Floodlight), Meta, TikTok, LinkedIn, Microsoft, Pinterest, Snap, Reddit, X, Taboola, Outbrain, Criteo, HubSpot, Segment, Klaviyo, Hotjar, Adobe, and more—recording payloads and replying locally with `204 No Content`.
- **Pre-script `dataLayer` hook**: Injected via `evaluateOnNewDocument` before any page script executes; wraps configured `dataLayer` arrays (even after GTM overrides `Array.prototype.push`) and safely serializes DOM nodes, `Arguments` objects (`gtag()`), and circular references.
- **Cookie banner test**: Supports `accept`, `reject`, `leave`, and full **compare** mode (visiting twice to compare *No choice*, *Accepted*, and *Rejected*, including reloading to catch tags that only fire on the next page view). Supports 14+ major CMPs (OneTrust, Cookiebot, Didomi, Usercentrics, Quantcast, TrustArc, CookieYes, Complianz, iubenda, Osano, Termly, Axeptio, Klaro, Shopify) plus a generic dialog heuristic.
- **Consent Mode decoding**: Decodes `gcs` and all four signals from `gcd` on Google hits, checks `window.google_tag_manager` runtime IDs, and diffs JS-injected Schema.org markup against the initial HTML source.
- **Ad click ID test**: Optionally appends synthetic `gclid`, `gbraid`, `wbraid`, `msclkid`, `fbclid`, and UTM parameters to verify they survive redirects and scripts and land in vendor cookies.

---

## 4. Search & Page Essentials
*Modules: `page-essentials.ts`, `robots-txt.ts`*

![Search and Page Essentials](https://raw.githubusercontent.com/alaric-visi/audit-datalayer/main/docs/screenshots/search.png)

- Inspects `<title>`, meta description, canonical URL, meta robots & `X-Robots-Tag`, `hreflang` alternates, heading hierarchy, and Open Graph / Twitter sharing tags in both raw source and post-JS rendered DOM.
- Supports **Desktop browser**, **Googlebot**, or **Both, and compare** to highlight cloaking or rendering differences.
- Checks `robots.txt` rules for Google Search and Google Ads crawlers.

---

## 5. Prioritized Issues & Client Report
*Modules: `rules.ts`, `report.ts`*

![Prioritized Issues List](https://raw.githubusercontent.com/alaric-visi/audit-datalayer/main/docs/screenshots/issues.png)

![Client Audit Report and Export Options](https://raw.githubusercontent.com/alaric-visi/audit-datalayer/main/docs/screenshots/report.png)

- Ranks issues by impact ("Fix first") with source line numbers, property paths, and links to official Google documentation.
- Generates a client-ready **Report** tab with optional client/preparer metadata and one-click exports: **Print / Save as PDF**, **Web page (HTML)**, **CSV**, **Markdown**, and **JSON**.
