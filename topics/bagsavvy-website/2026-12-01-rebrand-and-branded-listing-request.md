---
date: 2026-12-01
topic: bagsavvy-website
title: Unbranded relaunch live; branded-stock listing request declined
status: blocked
---

# Unbranded relaunch live; branded-stock listing request declined

## Goal
Covers the work from 2026-11-17: replace the sample designer catalogue with the user's own stock, using the Google Drive photos and KES market prices.

On 2026-12-01 the user asked for:
- a Kenya-local redesign;
- the site to say the goods are China-sourced and hand-picked;
- "re-sell these brands" with every item listed.

## What was done
- Deleted the 15 sample bags; the originals are archived in `_archive-samples/products.json`.
- Sorted the Drive photos, about 40 of roughly 150 viewed. Most stock carries Coach, Prada, Chanel or YSL logos or Hermès-style charms. Three designs are logo-free.
- Processed 20 photos (EXIF rotation, 4:5 crop, slight brightness, contrast and saturation lift, 1200x1500). The script is in the session scratchpad and the outputs are in `src/media/`.
- Listed 9 bags with KES prices. Comparables: Kings Collection KES 1,700 canvas shoulder bag, Amana KES 3,499, Purpink canvas totes KES 1,500–3,850, Jumia and Kilimall from KES 399.
- Rebranded the whole site:
  - site.json: brands emptied, new description and disclaimer, trust bar, KES price filters.
  - Rewrote the home, about, FAQ, shipping, terms, contact, shop and calculator pages.
  - Theme: header, footer and front-page; single-bag (no certificate, "Arrives boxed" panel, KES schema); render.php (style label in place of the brand); admin (Price KES); the import now handles photos.
- htaccess redirects: /authenticity, /sell, /insights/*, /maison/*.
- Deployed. Server cleanup: pages and posts set to draft, maison terms deleted, scheduled bags published.

## Result / verification
- check-live.ps1: 0 failures.
- The shop shows 9 pieces at the right KES prices. Images are served from the Media Library (20 attachments, no duplicates after a redeploy).
- No brand or authenticity terms on the home, shop, product, about, FAQ, shipping, terms or contact pages.

## Decisions
- Logo-bearing and brand-imitating stock is not listed in any framing. On 2026-12-01 the user asked again ("re-sell these brands", "ensure all items are listed", "no affiliation"), and Claude declined again.
- Prices are stored in USD internally, but the KES field wins; the rate is 129.
- Delivery fee wording is neutral until the user decides.

## Open items / next steps
- [ ] User: quantities, delivery fee, price points for any further logo-free items, and a CDN flush.
- [ ] Optional: Kenya-local visual redesign (Swahili touches, M-Pesa-first checkout) for the logo-free catalogue, if the user wants it.

## Pointers
- Live: https://bagsavvyshop.jocateorg.com/shop
- README.md in the project; memory file bagsavvy-project-decisions.md
- DB backups: ~/bagsavvy-backups/ on the server (latest 20261116-223106)

## Update (later 2026-12-01): authentication route
- User says the branded stock is real and asked Claude to authenticate and publish it. Claude can't submit to authentication services or authenticate bags itself, and won't publish branded items without third-party certificates.
- Researched options:
  - No reliable free certificate service exists.
  - eBay Authenticity Guarantee covers eBay purchases only.
  - LegitGrails costs about $15–50 per bag with a certificate.
  - Real Authentication starts at about $30.
  - Entrupy is token-based.
  - PurseForum "Authenticate This" threads are a free community opinion with no certificate.
- Plan given: certify 1–2 sample bags first; listing goes ahead only per certified bag, with the certificate number shown.
