---
date: 2026-12-01
topic: redcrest-website
title: Real contacts applied; site staged on Hostinger, waiting for the subdomain
status: blocked
---

# Redcrest: contacts applied and site staged

## Goal
The user asked to do open items 1 to 4 (contacts and domain, assumptions, photos, hosting) and publish.

## What was done
- User answers (2026-12-01):
  - Host at redcrest.jocateorg.com.
  - Email redcrest@gmail.com.
  - Phones are the same as Jocate (primary and secondary); WhatsApp goes to the secondary.
  - Kenya and "we collect and pay farmers" are both correct.
  - No own photos yet: keep the Commons stand-ins.
- `tools/build-redcrest.ps1` config: Site, Email, `Phone` (now an array), WhatsApp, Ver 20261201b. New tokens `{{PHONE_LI}}` (contact lists on partner and sell-to-us) and `{{PHONE_ROW}}` (company table on the home page). The footer lists both phones.
- New `redcrest-src/htaccess.txt`: HTTPS redirect, security headers and caching. The build copies it to `redcrest-site/.htaccess`.
- New `tools/deploy-redcrest.sh`: tars `redcrest-site/` and scp's it to ssh host `bagsavvy` (the same Hostinger account u706803934 as jocateorg.com). It extracts into `domains/redcrest.jocateorg.com/public_html` if that exists, and otherwise into `~/redcrest-staging`.
- Ran the deploy. The subdomain doesn't exist yet (NXDOMAIN on 8.8.8.8, and no folder), so the files are in `~/redcrest-staging`.

## Result / verification
- The build has no leftover tokens. tel: links and the WhatsApp/email config were confirmed in the output.
- **Not live.** The subdomain must be created in hPanel (Claude has no hPanel access).

## Decisions
- Used the address redcrest@gmail.com exactly as the user typed it. It matches the example in Claude's question, so the user should confirm they own that inbox.

## Open items / next steps
- [ ] User: hPanel > Domains > Subdomains, create `redcrest` on jocateorg.com (default folder). Then Claude re-runs `bash tools/deploy-redcrest.sh`, checks that HTTPS/SSL is issued, and checks the live pages.
- [ ] User: confirm they own redcrest@gmail.com.
- [ ] Later: own photos, a privacy and terms review, and possibly an own domain.
