# Security Model

Because Audit DataLayer fetches and renders arbitrary user-supplied URLs on the server, both backend endpoints (`/api/fetch-page` and `/api/capture-page`) implement defense-in-depth protections against SSRF, DNS rebinding, compression bombs, and open-proxy abuse.

## Endpoint Controls

| Control | `/api/fetch-page` (`page-proxy.ts`) | `/api/capture-page` (`browser-capture.ts`) |
| --- | --- | --- |
| **Scheme & Ports** | `http:` and `https:` on ports `80` / `443` only; embedded URL credentials rejected | Same target validation prior to browser launch |
| **IP & Hostname Blocklist** | Blocks loopback, RFC 1918 private, CGNAT (`100.64.0.0/10`), link-local / cloud metadata (`169.254.0.0/16`), multicast, reserved IPv4/IPv6, IPv4-mapped IPv6 (`::ffff:`), and `.localhost` / `.local` / `.internal` hostnames | Enforced on initial URL and on every subsequent connection |
| **DNS Rebinding Protection** | Custom connect-time `guardedLookup` validates every resolved address at socket connect time and on every redirect hop | Local HTTP/CONNECT guard proxy (`startGuardProxy`) forces all Chromium traffic (redirects, subresources, fetch/XHR) through `guardedLookup` with `--proxy-bypass-list=<-loopback>` |
| **Side-Channel Hardening** | No CORS headers; rejects cross-site browser requests via `Sec-Fetch-Site` | Disables page-level `WebSocket` and `RTCPeerConnection`, enforces `disable_non_proxied_udp`, strips unsafe Chromium flags, aborts images/media/fonts, limits proxy to ports `80`/`443`, denies downloads, closes pop-ups, and disables service workers |
| **Resource Limits** | Max 5 redirects, text/HTML/JSON/JS MIME types only, 4 MB decompressed body cap (defuses compression bombs), 15 s timeout | 24 s capture budget, max 500 pushes, 300 hits, 2.5 MB rendered HTML |
| **Rate Limits** | 60 requests / 60 s per visitor | 6 requests / 60 s per visitor; `npm start` also enforces `MAX_CAPTURES` (default `2`) concurrent browsers |
| **Cancellation** | Aborts upstream fetch immediately if the client disconnects | Closes the browser immediately if the client disconnects |

## Privacy & Browser Security Headers

- **No third-party URL leakage by default**: Target URLs are never sent to a third party unless the user explicitly enables **Try a public proxy** (`allorigins.win`).
- **Hardened HTTP headers**: Served with a strict Content Security Policy, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, and `Cross-Origin-Opener-Policy`. All web fonts are self-hosted.

## Self-Hosting Checklist

1. **Browser sandbox**: With a local Chrome binary, Chrome's own OS sandbox stays enabled. The serverless `@sparticuz/chromium-min` pack runs *without* the Chrome sandbox and relies on serverless container isolation—avoid running the unsandboxed pack on a shared host with sensitive data.
2. **Strongest isolation**: Set `BROWSER_WS_ENDPOINT` to a dedicated remote browser service (e.g., Browserless). Note that the local guard proxy is bypassed in remote mode, so the remote browser service must isolate its own internal network.
3. **Access control**: When running `npm start`, set `ACCESS_PASSWORD` and terminate TLS at a reverse proxy with `TRUST_PROXY=1`. On Netlify, enable Netlify Password Protection or team access control.
