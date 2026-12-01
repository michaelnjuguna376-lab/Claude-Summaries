---
date: 2026-12-01
topic: redcrest-website
title: Real email (redcrestwillows@gmail.com) and clean page URLs, live
status: done
---

# Redcrest: email fixed, clean URLs

## Goal
The user supplied the real inbox (a screenshot of the Gmail profile "Red Crest", redcrestwillows@gmail.com) and asked to "change the html and use pages". This was read as: drop `.html` from addresses and use clean page URLs like jocateorg.com.

## What was done
- `tools/build-redcrest.ps1`:
  - Email is now redcrestwillows@gmail.com; Ver is now 20261201c.
  - Nav and footer links go to `/`, `/biofuels`, `/sell-to-us`, `/partner`, `/privacy`, `/terms` and `/credits`.
  - Canonical, og:url and sitemap URLs are clean.
  - The header and footer template use root-relative `/assets/...`.
- `redcrest-src/pages/*.html`: all internal links are clean and asset paths are root-relative (one-off sed).
- `redcrest-src/htaccess.txt` gained clean-URL rules:
  - `RewriteBase /`
  - index.html returns 301 to `/`, and `X.html` returns 301 to `/X`.
  - An extensionless request is served from `X.html` when that file exists.
- Built and deployed with `bash tools/deploy-redcrest.sh`.

## Result / verification (live)
- All clean URLs return 200 (a trailing slash works too). Old `.html` URLs return 301 to the clean ones. An unknown path returns 404. Assets return 200.
- `/partner` shows redcrestwillows@gmail.com, and so does the live main.js. The old address is no longer on any page. Canonical URLs are clean.
- A live headless-Edge screenshot of /biofuels renders correctly.
- jocateorg.com, /partner and partner.html→/partner are unaffected.
- Side effect: the site can no longer be previewed by opening the files directly (file://), because links are root-relative. Preview on the server, or use a local web server.

## Decisions
- Kept the PDF's "R" roundel logo. The Gmail avatar shows a different mark, but the user didn't ask to change the logo.

## Open items / next steps
- [ ] Optional: Search Console for redcrest.jocateorg.com, then submit the sitemap.
- [ ] Later: own photos; privacy and terms review; possibly an own domain.
