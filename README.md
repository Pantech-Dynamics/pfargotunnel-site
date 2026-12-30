# pfargotunnel.com

The public website of **pfargotunnel.com**, the shared domain of [Pantech Tunnel](https://docs.pantechdynamics.com/tunnel/overview) by Pantech Dynamics.

It explains what the domain is and how to report abuse, and serves the RFC 9116 `security.txt`, as the Public Suffix List requires for private suffixes.

- `/` — what pfargotunnel.com is, for visitors and developers
- `/abuse/` — how to report phishing, malware and other misuse
- `/.well-known/security.txt` — security and abuse contacts
- `404.html`, `robots.txt`, `sitemap.xml`, `favicon.svg`

Plain HTML and CSS: no build step, no JavaScript, no cookies, no third-party requests. Security headers are in `_headers` (Cloudflare format). Files that are not part of the site are listed in `.assetsignore`. `www.pfargotunnel.com` is redirected to `pfargotunnel.com` with a Cloudflare redirect rule, since `_redirects` only accepts relative paths.

## Deploy

Hosted on Cloudflare Pages from this repository's `main` branch (no build command, output directory `/`). Custom domains: `pfargotunnel.com` and `www.pfargotunnel.com`. Tunnel hostnames (`*.pfargotunnel.com`) stay on the Pantech Tunnel edges.

## Keep up to date

- `security.txt` `Expires` must stay in the future: renew it before **29 December 2027**.
- The `abuse@` and `security@pfargotunnel.com` mailboxes must keep working (Cloudflare Email Routing).
