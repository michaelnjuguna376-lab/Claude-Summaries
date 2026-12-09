# jocate-website: how to work on it

Standing instructions. Facts that change are in [CURRENT.md](CURRENT.md); the history is in the dated handoffs.

## Start
- Run `/handoff-kit:resume jocate-website`.
- Project: `C:\Users\User\OneDrive\Documentos\Jocate - org website`. Source of truth: `site/` + `site-src/`.
- Live site: https://jocateorg.com, static files on Hostinger next to an unused WordPress install.

## Content sources
| What | Where |
|---|---|
| Insights articles | `site-src/insights-source.html` |
| Products (UNSPSC pages) | `site-src/products.json` |
| Company profile | `site-src/company-profile.html` → printed to `site/assets/jocate-company-profile.pdf` (headless Chrome) |
| Contacts (WhatsApp, phones) | `site/assets/main.js` (`window.JOCATE`) and the build script |

Products copy must not invent specifications; each page asks buyers for theirs.

## Build
1. **CSS or JS changed?** Bump `$ver` in `tools/build-site.ps1`. The site-ops hook reminds you once per session.
2. Run `powershell -ExecutionPolicy Bypass -File tools/build-site.ps1`. It generates insights, products, SEO tags, JSON-LD, sitemap and robots.
3. If `suppliers.html` changed, also run `tools/make-swahili-suppliers.ps1`, which rebuilds `/tuuzie`.
4. Build scripts must be **UTF-8 with BOM** when they contain non-ASCII characters. The site-ops hook adds the BOM automatically after edits.

## Deploy (`/site-ops:deploy jocate`)
- Confirm first, unless asked.
- scp the changed files from `site/` to `domains/jocateorg.com/public_html` with key `~/.ssh/hostinger_ed25519`.
- `.htaccess` blocks: **JOCATE-URLS** handles clean URLs and redirects; **JOCATE-HARDENING** sets the security headers and blocks the WordPress endpoints. Keep both. The `redcrest/` subfolder has its own `.htaccess`; do not overwrite it.

## Verify
- Run `/site-ops:site-health jocate` (all sitemap URLs 200, 5 security headers, footer notice).
- Mak-0 also watches the site hourly. See topic `mak-0` and `/admin/?view=security`.

## Never
- Remove the Google Search Console verification meta tag from the home page.
- Add cookies or third-party analytics. Analytics is first-party via `/api/track.php`, so no banner is needed.
- Put personal data into the repo or the handoffs.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `jocate-website`). If forms or `/api` changed, also update `jocate-data-agent`.
