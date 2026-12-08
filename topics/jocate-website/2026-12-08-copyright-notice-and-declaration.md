---
date: 2026-12-08
topic: jocate-website
title: All-rights-reserved notice and copyright declaration
status: in-progress
---

# All-rights-reserved notice and copyright declaration

## Goal
The user asked for an "All rights reserved" notice on every website, plus the certificates that go with it (done across BagSavvy, Jocate and Redcrest in one session).

## What was done
- Footer now reads "© 2026 Jocate Enterprises Limited. All rights reserved." in all 32 site/*.html pages and site-src/insights-source.html. **Local only: the deploy was blocked by the permission check.**
- Self-declared copyright ownership declaration (2 pages: a signing page, and how to get the official KECOBO/KIPI certificates plus SSL status) in `legal/copyright-declaration.html` and `.pdf` in the project folder. `legal/site-manifest-sha256.txt` holds a SHA-256 of every site file; its hash is printed on the declaration as dated evidence.
- Generator: `Jocate - org website/tools/gen-copyright-declaration.sh` (run from Git Bash; the PDF print step needs %20-encoded file URLs, see the loop in the 2026-12-08 handoffs).

## Result / verification
- SSL checked with openssl on 2026-12-08: Let's Encrypt, valid. bagsavvyshop to 14 Feb 2027, jocateorg.com to 13 Feb 2027, redcrest to 1 Mar 2027 (Hostinger auto-renews).
- PDFs checked visually: each is 2 A4 pages.
- Fingerprint 03cf78f428…541c (79 files in site/).

## Decisions
- No official-looking certificate was generated: only KECOBO can issue a copyright registration certificate. The document says it is a self-declaration and not a KECOBO certificate. Third-party material (Wikimedia photos, NASA imagery, OSM maps, fonts) is listed as not claimed.

## Open items / next steps
- [ ] User: sign and date page 1; optionally register with KECOBO (copyright) and KIPI (name/logo trade mark).
- [ ] Deploy the footer change: upload the changed site/ pages to domains/jocateorg.com/public_html (scp key ~/.ssh/hostinger_ed25519).
