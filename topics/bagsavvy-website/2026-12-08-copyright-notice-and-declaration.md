---
date: 2026-12-08
topic: bagsavvy-website
title: All-rights-reserved notice and copyright declaration
status: in-progress
---

# All-rights-reserved notice and copyright declaration

## Goal
The user asked for an "All rights reserved" notice on every website, plus the certificates that go with it (done across BagSavvy, Jocate and Redcrest in one session).

## What was done
- Footer already read "© {year} Bagsavvy. All rights reserved." (src/layout.html, wp-theme footer.php). No change needed.
- Self-declared copyright ownership declaration (2 pages: a signing page, and how to get the official KECOBO/KIPI certificates plus SSL status) in `legal/copyright-declaration.html` and `.pdf` in the project folder. `legal/site-manifest-sha256.txt` holds a SHA-256 of every site file; its hash is printed on the declaration as dated evidence.
- Generator: `Jocate - org website/tools/gen-copyright-declaration.sh` (run from Git Bash; the PDF print step needs %20-encoded file URLs, see the loop in the 2026-12-08 handoffs).

## Result / verification
- SSL checked with openssl on 2026-12-08: Let's Encrypt, valid. bagsavvyshop to 14 Feb 2027, jocateorg.com to 13 Feb 2027, redcrest to 1 Mar 2027 (Hostinger auto-renews).
- PDFs checked visually: each is 2 A4 pages.
- Fingerprint 8013133059…ae5e (129 files: site/ + wp-theme/bagsavvy).

## Decisions
- No official-looking certificate was generated: only KECOBO can issue a copyright registration certificate. The document says it is a self-declaration and not a KECOBO certificate. Third-party material (Wikimedia photos, NASA imagery, OSM maps, fonts) is listed as not claimed.

## Open items / next steps
- [ ] User: sign and date page 1; optionally register with KECOBO (copyright) and KIPI (name/logo trade mark).
- [ ] User: confirm the legal owner name. "Bagsavvy" is used; if the business is registered under another name or is a sole proprietor, change it before signing.
