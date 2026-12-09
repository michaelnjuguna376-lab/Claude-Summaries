---
date: 2026-12-09
topic: bagsavvy-website
title: Non-affiliation line added to footer
status: done
---

# Non-affiliation line added to footer

## Goal
The user wanted a footer line like the Wheelz site's: "not affiliated with any vehicle manufacturer", worded for Bagsavvy.

## What was done
- The copyright line in `src/layout.html` and `wp-theme/bagsavvy/footer.php` now reads: "© {year} Bagsavvy. All rights reserved. Bagsavvy is not affiliated with any designer bag manufacturer; specifications are published for resale only." (the user's wording)
- Rebuilt `site/` (23 pages); `build/validate.ps1` reported 0 errors.
- Deployed **footer.php only** (scp, `php -l`, then replaced it in the theme). There was no full deploy, because `deploy-wp.sh` re-runs the import and would overwrite WP Admin edits. The old file is backed up in `~/bagsavvy-backups/20261209-190100-footer/`.

## Result / verification
- `/`, `/shop`, `/about` return 200 and show the line. `check-live.ps1` reported 0 failures.

## Decisions
- This is a footer disclaimer only. The listing boundary is unchanged: branded stock still needs a certificate, and the line does not make logo-bearing stock listable.

## Open items / next steps
- [x] User flushed the CDN; after the flush 6 pages returned 200 with the line (CDN status BYPASS).
