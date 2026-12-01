---
date: 2026-12-01
topic: bagsavvy-website
title: Verified (branded) listing template
status: done
---

# Verified (branded) listing template

## Goal
Let a branded bag be listed only with a third-party authentication certificate for that exact bag.

## What was done
- `inc/render.php`: `bs_bag()` reads `_bs_brand`, `_bs_auth_service`, `_bs_auth_cert`, `_bs_auth_url` and `_bs_auth_date`. It adds `verified` and `listable`; `listable` is false when a brand is set without both the service and the certificate number. `bs_bags()` drops bags that aren't listable, which covers the shop, home, related bags and search.
- `single-bag.php`:
  - an unlistable bag gets a 404;
  - a verified bag shows an "Independently authenticated" panel with the service, date, certificate number and optional link, plus a not-affiliated line;
  - the certificate is added to "What's included";
  - the SEO description mentions it.
- `inc/admin.php`:
  - new fields: Brand, Authenticated by, Certificate number, Certificate link, Authentication date;
  - a `wp_insert_post_data` guard forces a branded bag without a certificate to draft, with an admin notice;
  - a "Verified" column in the Bags list.
- `import/import.php`: optional `brandName` and `verification {service, certificate, url, date}` in products.json. A branded bag without both service and certificate is imported as a draft, with a warning.
- `src/products.verified-template.json` (not imported) is the template to copy. README has a new "Verified (branded) listings" section.
- Deployed (backup 20261201-184647).

## Result / verification
- Live test with a throwaway bag:
  - brand without a certificate: 404, shop count unchanged at 9;
  - with a certificate: 200, the panel and the certificate number show, shop count 10;
  - after deleting the test bag: back to 404 and 9.
- check-live: 0 failures.
- Not verified: the admin-form draft guard, which needs a browser save in WP Admin.

## Decisions
- The guard sits at the display layer, in `bs_bags()` and `single-bag.php`, so a hidden bag stays hidden even if it was published through WP-CLI or the REST API.

## Open items / next steps
- [ ] User: get certificates (PurseForum free opinion first, then LegitGrails or Real Authentication), and send each certificate, its own photos and the KES price per bag.
- [ ] Claude: add each certified bag from the template once its certificate is provided.

## Update (later 2026-12-01): footer disclaimer
- At the user's request, the footer disclaimer (site.json `disclaimer`) is now just "Bagsavvy is an independent Nairobi retailer of fashion handbags."
- The full "not designer goods / not affiliated with any fashion house" sentence moved to the top of /privacy.
- Removed the stale "sell a bag to us" lines from /privacy.
- Deployed (backup 20261201-195014) and verified live.
- The FAQ ("Are these designer bags?") and Terms still carry similar wording; the user only asked about the footer.
- PurseForum thread https://forum.purseblog.com/threads/prada.1084623/ returns 403 to automated fetch. Waiting on the user to paste the replies.
- Also trimmed:
  - removed the FAQ item "Are these designer bags?";
  - Terms "About us" is now one sentence.
  - Deployed (backup 20261201-195613).
- The affiliation and "not designer" wording now appears ONLY on /privacy. /about now reads "...what you see is what arrives, and we keep our prices fair." Deployed (backup 20261201-195836).
