---
title: "GitHub Pages Security Headers: Cloudflare Fix"
description: "GitHub Pages can't send custom HTTP headers, so this site got a D. How I reached an A with Cloudflare, then an A+ by moving every script out of the HTML."
summary:
  - label: "Problem"
    text: "GitHub Pages can't send custom HTTP headers, so this site scored a D on securityheaders.com (5 headers missing)."
  - label: "Solution"
    text: "Put Cloudflare in front of GitHub Pages and inject the missing headers with a Transform Rule."
  - label: "Result"
    text: "From D to A in about 45 minutes, then to A+ (115/100 on Mozilla Observatory) once no script was left inline."
pubDate: 2026-06-12
updatedDate: 2026-12-15
tags: ["Security", "HTTP Headers", "GitHub Pages", "Cloudflare", "DNS"]
---

## The Problem

Scanning `zolenikokolo.com` on [securityheaders.com](https://securityheaders.com) → a **D grade** 😓

5 missing HTTP security headers:

| Header                    | Role                                                             |
| ------------------------- | ---------------------------------------------------------------- |
| `Content-Security-Policy` | Whitelists allowed content sources → blocks XSS                  |
| `X-Frame-Options`         | Forbids embedding the site in an iframe → anti-clickjacking      |
| `X-Content-Type-Options`  | Stops the browser from "guessing" a file's MIME type             |
| `Referrer-Policy`         | Controls what the browser reveals to sites reached through links |
| `Permissions-Policy`      | Disables sensitive APIs (camera, mic, geolocation)               |

Only `Strict-Transport-Security` (HSTS) was present — sent by GitHub itself.

> **The root cause:** these headers are sent by the **server**, not by the HTML code. And **GitHub Pages doesn't let you configure custom HTTP headers**. Nothing in the repo was at fault — it's a hosting limitation. Pretty much every GitHub Pages site gets a D.

### Should I panic?

No. These are **hardening** layers (defense in depth). For a static site with no login, no database, and no user input, the real risk is low. But it's a good excuse to learn. (On the Express/Node side, the same problem is solved with Helmet.)

## Possible Solutions

1. **`<meta http-equiv="Content-Security-Policy">`** in the `<head>` — free but partial: only CSP works as a meta tag, and scanners only read HTTP headers → still a D
2. **Migrate to Netlify / Cloudflare Pages** — they support a native `_headers` file
3. ✅ **Put [Cloudflare](/blog/what-is-cloudflare/) (free) in front of GitHub Pages** — the option I went with: keep the current host, let Cloudflare inject the headers on the way through

## The Setup (~45 min)

1. **Cloudflare account** (Free plan) → "Add a domain" → Cloudflare scans and imports the existing DNS zone from Infomaniak
2. **Check the imported records**:
   - 4 **A** records → GitHub Pages IPs (`185.199.108-111.153`) + `www` CNAME → set to **Proxied** (orange cloud 🟠 = traffic goes through Cloudflare)
   - ⚠️ `autoconfig` / `autodiscover` CNAME (Infomaniak email) → set to **DNS only** (grey cloud), otherwise mail client autoconfiguration breaks
   - MX / TXT records (SPF, DMARC, domainkey) kept as-is → email keeps working
3. **Change the nameservers at Infomaniak** (the registrar): `ns1/ns2.infomaniak.com` → `abdullah.ns.cloudflare.com` / `khloe.ns.cloudflare.com`. Infomaniak's warning banner is expected — its DNS zone is no longer used, that's the whole point.
4. **SSL/TLS → Full (strict) mode** ⚠️ classic trap: "Flexible" mode causes an infinite redirect loop with GitHub Pages, which already forces HTTPS
5. **Rules → Response Header Transform Rule**: an "All incoming requests" rule that adds the 5 headers as "Set static":

```text
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

_This is the June version: the final CSP is in the December update below._

## Result

**D → A** 🎉 (June 12, 2026)

> **Why not an A+?** The CSP contains `'unsafe-inline'` in `script-src`, needed for the Footer's inline email-obfuscation script (`is:inline`) and for `main.js` (which Astro inlines into the HTML since it's small enough). An A+ is possible by replacing `'unsafe-inline'` with SHA-256 hashes of the inline scripts.
>
> **Decision: staying at A.** A hash-based CSP is fragile: the fingerprint matches the script's _exact_ content, so any deployed JS change would break the hashes and block the scripts in production (mobile menu, animations). For a personal site, a solid A beats an A+ that needs the Cloudflare rule manually updated on every deploy. Security is also a trade-off with maintainability.

## Update (December 2026): A+

### A second scanner, a different verdict

Six months later, I scanned the site with [Mozilla Observatory](https://developer.mozilla.org/en-US/observatory): **C+ (60/100)**, while securityheaders.com still showed an A. The two tools don't check the same thing:

- securityheaders.com mostly checks that each header **exists**: a CSP is there → green
- Observatory **reads what's in the CSP**: `'unsafe-inline'` in `script-src` → **−20**

It also found that, contrary to what I had noted in June, no `Strict-Transport-Security` header was reaching visitors → **another −20**.

### HSTS: one setting

**SSL/TLS → Edge Certificates → HTTP Strict Transport Security (HSTS)**, enabled with a 6-month `max-age` (the minimum Observatory accepts). I left `includeSubDomains` and `preload` off: preload is very hard to undo.

### `'unsafe-inline'`: no inline scripts at all, rather than hashes

The June reasoning about hashes still holds. The better fix was to have **no inline scripts left**, so that `script-src 'self'` is enough:

1. **`main.js`**: Astro inlines scripts smaller than Vite's `assetsInlineLimit` (4 kB). Set to `0`, it is served as a `/_astro/*.js` file:

   ```js
   // astro.config.mjs
   vite: {
     build: { assetsInlineLimit: 0 },
   },
   ```

2. **The contact form script** was a `<script is:inline define:vars={…}>`: `define:vars` always produces an inline script (with a different hash per language, since its messages are translated). It is now a regular Astro script: the translated messages moved to `data-msg-*` attributes on the `<form>`, and it initialises on `astro:page-load`, because with the `ClientRouter` a bundled script only runs once.
3. **A build test** fails if an executable inline `<script>` comes back. JSON-LD blocks are fine: they are data, never executed, so the CSP doesn't block them.

Side effect: while `main.js` was inlined, minification glued the two halves of my contact address back together, so it was written in plain text in 23 pages, exactly what splitting it was meant to prevent. It's gone now.

### Order matters

1. Deploy the code first (`dev` → `main`)
2. Check that no page contains an inline `<script>` anymore
3. **Only then** remove `'unsafe-inline'` from the Cloudflare rule

The other way around, the CSP blocks the scripts that are still inline: no mobile menu, no contact form.

### Surprise: analytics were blocked

Testing the strict CSP in a browser showed one violation: `static.cloudflareinsights.com/beacon.min.js`. Cloudflare Web Analytics injects this script into every page… and my CSP was blocking it, so Web Analytics received nothing. The fix is to allow that host in `script-src`. The script sends its data to `/cdn-cgi/rum` on the site's own domain, which `'self'` already covers: no `connect-src` needed.

The final CSP:

```text
Content-Security-Policy: default-src 'self'; script-src 'self' https://static.cloudflareinsights.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
```

`style-src` keeps `'unsafe-inline'`: Observatory doesn't take points off for it, and the `style="--i:…"` attributes and view transitions need it.

**C+ → A+: 115/100 and 12/12 tests on Mozilla Observatory** 🎉 (December 15, 2026)

## Takeaways

- The `'self'` CSP is very strict: **adding any external resource** (a CDN, analytics, a YouTube iframe…) will get blocked, Cloudflare's own Web Analytics script included → update the Cloudflare rule accordingly
- Check the browser console (F12) for CSP errors after every change
- Cloudflare caches pages → "Purge cache" if a deploy doesn't show up
- Use more than one scanner: securityheaders.com checks that headers exist, Mozilla Observatory reads what's in them
- Rather than hashing inline scripts, ship them as files: `script-src 'self'` then needs no upkeep on each deploy

---

_Adapted from my personal infrastructure notes, written right after fixing this site's security headers._
