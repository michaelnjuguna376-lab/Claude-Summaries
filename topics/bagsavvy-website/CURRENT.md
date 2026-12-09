# bagsavvy-website: current state

_Last updated: 2026-12-09_

- **Live site:** https://bagsavvyshop.jocateorg.com, a custom WordPress theme `wp-theme/bagsavvy` on Hostinger (subdomain of the jocateorg.com account).
- **Local project:** `c:\Users\User\OneDrive\Documentos\BagSavvy Website` (no git repo).
- **Build and deploy:**
  1. `build\build.ps1` renders `src/` into `site/`.
  2. `build\export-wp.ps1` copies the assets and `import.json` into the theme.
  3. tar the theme, then scp it with `htaccess-bagsavvy.txt`, `indexnow-key.txt` and `deploy-wp.sh` to `ssh bagsavvy:` and run `deploy-wp.sh`. The script backs up the DB, lints the PHP, imports content and writes `.htaccess`. Full commands are in README.md.
- **Checks:** `build\check-live.ps1` (31 checks, all passing on 2026-11-17). Flush the Hostinger CDN cache in hPanel after a deploy.
- **Catalogue:** `src/products.json` (prices in `priceKes`), photos in `src/media/<handle>/NN.jpg`. The import uploads each photo to the Media Library once and sets the gallery. WP Admin has a Price (KES) field.
- **Listed (9 bags, all logo-free):**
  - Buckle Cross Shoulder Bag, cream / royal blue / black, KES 2,200
  - Star Denim Shoulder Bag, light wash / black / indigo, KES 2,200
  - Mosaic Print Tote (supplier's own ZIMEIBAG label), grey / pink / sky blue, KES 1,500
  - Quantity is 1 each (placeholder).
- **Positioning:** a Nairobi shop for brand-new, boxed fashion bags. The site says the bags are not designer goods. The maison pages, Authenticity page, Sell to Us page and Insights articles are drafts, with 301 redirects. Originals are in `_archive-samples/`.
- **Stock photos:** source photos are in the user's Google Drive (IMG_33xx–41xx). Most of the stock carries Coach, Prada, Chanel or YSL logos, or Hermès-style "H" charms.

## Boundary (do not re-litigate)
Claude will not list, describe, price or photo-edit logo-bearing or brand-imitating stock, under brand names or without them, and including "China-sourced / not affiliated" framing. That is selling counterfeits (Kenya Anti-Counterfeit Act 2008). Logo-free items are fine. So are genuine pieces with proof of authenticity.

## Open items
- [ ] User: real quantities per colour; delivery fee policy (site currently says "confirmed with your order").
- [ ] User: flush the CDN in hPanel after each deploy.
- [ ] Branded stock: verified-listing template is LIVE (2026-12-01). A bag with a brand stays hidden until Brand + Authenticated by + Certificate number are set. Waiting on the user's certificates, photos and prices.
- [ ] The croc top-handle bags (IMG_3690–3734) are listable only if the H charms and tag are removed. The user hasn't chosen this.

## 2026-12-01 later
- Delivery: Nairobi KSh 250 (added at checkout); rest of Kenya quoted; free collection.
- Plugins added by the user (eCommerce, AIOSEO, Site Kit, WPForms, affiliate). The theme overrides their /product/ rewrite and the sitemap loop. AIOSEO duplicates the canonical and og tags (open).
- The guard also detects brand names in the title or model. Bag 113 "Prada" is hidden until certified.

## 2026-12-08
- Footer already had "All rights reserved". Copyright declaration (self-declared, unsigned) in legal/. Owner name "Bagsavvy" confirmed by the user. SSL valid to 14 Feb 2027.

## 2026-12-09
- Footer copyright line now adds: "Bagsavvy is not affiliated with any designer bag manufacturer; specifications are published for resale only." Live. Only footer.php was deployed (backup in ~/bagsavvy-backups/20261209-190100-footer).

## 2026-12-10
- A Hong Kong receipt and customs-permit set was rejected as proof of purchase (replica receipt pack). No certificates made from it.
- Drive stock re-sampled (about 30 of 178 photos). The only new logo-free design is a canvas doodle tote, pink and black (IMG_4146–4151). Its print includes the "cocacola" wordmark; waiting on the user's decision.
