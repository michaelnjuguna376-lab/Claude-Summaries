# bagsavvy-website: how to work on it

Standing instructions. Facts that change are in [CURRENT.md](CURRENT.md); the history is in the dated handoffs.

## Start
- Run `/handoff-kit:resume bagsavvy-website`, or read CURRENT.md and the newest handoff.
- Project: `C:\Users\User\OneDrive\Documentos\BagSavvy Website` (no git). Live site: https://bagsavvyshop.jocateorg.com (WordPress, custom theme `wp-theme/bagsavvy`).

## Boundary (do not re-litigate)
- Only logo-free bags, or genuine branded bags with a third-party authentication certificate, are listed.
- Never list, describe, price or photo-edit logo-bearing or brand-imitating stock, with or without the brand name. "China-sourced / not affiliated" framing does not change this (Kenya Anti-Counterfeit Act 2008).
- **Enforced by the site-ops brand guard:** an edit to `src/products.json` that names a designer brand without `verification.service` plus a real `verification.certificate` is refused. Use `src/products.verified-template.json` for certified bags.
- The theme's server guard also hides uncertified branded bags. Bag 113 "Prada" stays hidden.

## Change the catalogue
1. Edit `src/products.json`: price in `priceKes`, photos in `src/media/<handle>/NN.jpg`.
2. Run `build\validate.ps1`, then `build\build.ps1` and `build\export-wp.ps1`.
3. Note that a re-import overwrites WP Admin edits to imported bags and pages. Ask before a deploy if the user has been editing in WP Admin.

## Deploy (`/site-ops:deploy bagsavvy`)
Confirm with the user first, unless they asked for the deploy. Then run, from the project root in PowerShell:
```
tar -czf $env:TEMP\bagsavvy-theme.tgz -C wp-theme\bagsavvy .
scp $env:TEMP\bagsavvy-theme.tgz wp-theme\htaccess-bagsavvy.txt src\indexnow-key.txt build\deploy-wp.sh bagsavvy:
ssh bagsavvy "tr -d '\r' < deploy-wp.sh > d.sh && bash d.sh; rm -f d.sh"
```
`deploy-wp.sh` backs up the DB and `.htaccess` to `~/bagsavvy-backups/<time>/`, lints the PHP and imports the content.

## Verify
- Run `build\check-live.ps1` and `/site-ops:site-health bagsavvy` (expect 0 fail; the sitemap is AIOSEO's index).
- **Ask the user to flush the Hostinger CDN in hPanel.** Until then, changes may not show.

## Gotchas
- User-installed plugins (Hostinger eCommerce, AIOSEO, Site Kit, WPForms, affiliate) can break `/product/` URLs. A 404 on every bag after a plugin change means a rewrite conflict; the theme overrides it.
- AIOSEO duplicates canonical and og tags (open).
- Delivery: Nairobi KSh 250 at checkout, the rest of Kenya by quote, collection free.
- SSL: Let's Encrypt, 90 days, renewed automatically by Hostinger. Site-health warns under 30 days.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `bagsavvy-website`). Record what was listed or hidden, prices, and whether the CDN was flushed.
