# redcrest-website: current state

_Last updated: 2026-12-01_

- **Live:** https://redcrest.jocateorg.com. A static site for Redcrest Willows Ltd (agro-waste to biofuel: macadamia shells, bagasse, croton; Director Catherine N. Mutugu), modelled on jocateorg.com.
- **Local:** `c:\Users\User\OneDrive\Documentos\Redcrest - org website`. Source is `redcrest-src/` (pages, assets, htaccess.txt). Build with `tools/build-redcrest.ps1`, which writes `redcrest-site/`. Contacts and the domain are set only in its `$Config`.
- **Deploy:** `bash tools/deploy-redcrest.sh` to ssh alias `bagsavvy` (Hostinger account u706803934). The document root is `domains/jocateorg.com/public_html/redcrest` (inside Jocate's folder). Its `.htaccess` redirects jocateorg.com/redcrest/ to the subdomain and keeps Jocate's rewrite rules from applying.
- **Contacts:** redcrestwillows@gmail.com (confirmed by the user). Phones are Jocate primary and secondary; WhatsApp goes to the secondary.
- **Logo:** R roundel only (from the PDF). The Gmail avatar is the Magento (Adobe) trademark: not used. Profile-picture file: `redcrest-profile-picture.png`.
- **URLs:** clean (/biofuels, /partner...); .html returns 301 via htaccess.txt. Links are root-relative, so file:// preview no longer works.

## Open items
- [ ] User: swap the Gmail profile picture for redcrest-profile-picture.png.
- [ ] Optional: Search Console for the subdomain.
- [ ] Own photos; privacy and terms review; possibly an own domain.

## 2026-12-08
- Footer "All rights reserved" added in the build script and redcrest-site/, **NOT yet deployed** (run tools/deploy-redcrest.sh). Copyright declaration in legal/. SSL valid to 1 Mar 2027.
