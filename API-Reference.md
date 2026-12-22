# API Reference

Both endpoints are `GET`-only, return `application/json; charset=utf-8` with `Cache-Control: no-store`, and reject cross-site browser requests (`Sec-Fetch-Site`).

---

## `GET /api/fetch-page`

Fetches a target webpage or GTM container script through the SSRF-hardened proxy.

### Query Parameters

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `url` | Yes | — | Target `http://` or `https://` URL (ports 80/443 only) |
| `ua` | No | `browser` | `browser` (desktop Chrome UA) or `googlebot` (mobile Googlebot UA) |

### Success Response (`200 OK`)

Returns a `ProxyPage` JSON object:

```json
{
  "ok": true,
  "requestedUrl": "https://example.com/",
  "finalUrl": "https://www.example.com/",
  "status": 200,
  "statusText": "OK",
  "contentType": "text/html; charset=utf-8",
  "charset": "utf-8",
  "redirects": [{ "url": "https://example.com/", "status": 301 }],
  "headers": { "content-type": "text/html; charset=utf-8" },
  "bytes": 48210,
  "transferBytes": 12405,
  "truncated": false,
  "fetchedAs": "browser",
  "elapsedMs": 412,
  "timing": { "ttfbMs": 280, "totalMs": 412 },
  "body": "<!doctype html>..."
}
```

### Error Codes

| HTTP Status | `error.code` | Meaning |
| --- | --- | --- |
| `400` | `invalid_url` | Missing or malformed URL, unsupported scheme, credentials in URL, or non-standard port |
| `403` | `blocked_address` | Target resolves to a private, loopback, link-local, or reserved IP range |
| `403` | `forbidden` | Cross-site browser request rejected |
| `405` | `method_not_allowed` | Non-`GET` HTTP method |
| `415` | `unsupported_content` | Upstream returned a non-text/binary `Content-Type` |
| `429` | `rate_limited` | Per-visitor rate limit exceeded |
| `499` | `cancelled` | Client disconnected before completion |
| `502` | `upstream_error` | DNS lookup failure, connection refused/reset, or invalid TLS certificate |
| `503` | `busy` | Server concurrency limit reached |
| `504` | `timeout` | Upstream exceeded the 15 s budget |
| `508` | `too_many_redirects` | Redirect chain exceeded 5 hops |

---

## `GET /api/capture-page`

Runs the target URL in headless Chromium, intercepts tracking hits locally (`204`), records `dataLayer` pushes and cookies, and returns the rendered DOM.

### Query Parameters

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `url` | Yes | — | Target `http://` or `https://` URL |
| `ua` | No | `browser` | `browser` (1366×900 desktop) or `googlebot` (412×915 mobile) |
| `consent` | No | — | `accept` or `reject` to click that cookie banner action and split events into `before-consent` / `after-consent` |
| `reload` | No | `0` | `1` to reload the page after the consent click and record the second visit as `next-page` |
| `names` | No | `dataLayer` | Comma-separated custom `dataLayer` variable names to instrument (max 6) |

### Success Response (`200 OK`)

Returns a `CaptureResult` JSON object containing:
- `requestedUrl`, `finalUrl`, `landedUrl`, `status`, `fetchedAs`, `elapsedMs`
- `pushes`: Array of captured `dataLayer` / `gtag` entries with timestamps (`t`) and phase (`load`, `before-consent`, `after-consent`, `next-page`)
- `hits`: Array of intercepted tracking requests (`url`, `method`, `type`, `body`, `t`, `phase`)
- `scripts`: Script URLs loaded by the page
- `consent`: `{ requested, clicked, cmp, label }`
- `cookies`: Cookies set by phase
- `runtimeIds`: Container and Google tag IDs registered in `window.google_tag_manager`
- `renderedHtml`, `htmlTruncated`, `blockedRequests`, `timedOut`, `errors`
