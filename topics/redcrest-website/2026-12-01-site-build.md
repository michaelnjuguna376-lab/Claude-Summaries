---
date: 2026-12-01
topic: redcrest-website
title: Redcrest Willows static site built from the company profile PDF
status: in-progress
---

# Redcrest Willows website: first build

## Goal
Recreate a website for Redcrest Willows Ltd from `REDCREST WILLOWS.pdf` (company profile, Sep 2023), modelled on the jocateorg.com site but with Redcrest's theme and information.

## What was done
- Project folder: `c:\Users\User\OneDrive\Documentos\Redcrest - org website`. The `site/`, `site-src/`, `tools/*.ps1` (other than the new one) and `data-agent/` there are a Jocate copy, used only as reference and left untouched.
- Source: `redcrest-src/pages/*.html` (page bodies, each with a `<!--meta ... -->` block) and `redcrest-src/assets/` (styles.css, main.js, images, favicons, company-profile PDF).
- Build: `tools/build-redcrest.ps1` (ASCII-only). It wraps pages with the shared header, footer, SEO/OG tags and JSON-LD (home only), and writes `sitemap.xml` and `robots.txt`. Output goes to `redcrest-site/`. The config block at the top holds Site, Email, Phone, WhatsApp and Ver.
- Pages: index (About us), biofuels, sell-to-us, partner, privacy, terms, credits. Links are relative, so the site works from file:// and on any host.
- Brand taken from the PDF: crimson #A20E20, red #E8223B/#C00000, charcoal #2A2E3A, blush #EDB6B6. The logo roundel was extracted from the PDF to `assets/img/redcrest-mark.png` and `redcrest-logo.png`. Fonts: Archivo and Source Sans 3 (stand-ins for the PDF's TT Hoves and Helios).
- Photos: macadamia shells (reused from Jocate), bagasse (Commons, CC0) and croton tree in Nanyuki (Commons, CC BY-SA 3.0). All three are credited on /credits.

## Result / verification
- Build ran clean, with no leftover `{{tokens}}`. All local links and anchors resolve, and the sitemap has 7 URLs.
- Headless Edge screenshots were checked at desktop (1400) and phone (390 via iframe) widths. No horizontal overflow (scrollWidth = clientWidth).
- Not verified: live hosting, and sending a real form in a browser.

## Decisions
- Only claims supported by the PDF are used: no clients, stats, phone numbers or specifications. Product facts are general, well-known descriptions of each residue.
- Forms hand off to email (Gmail on desktop, mailto on phones), plus WhatsApp once a number is set. There is no backend or analytics, so the privacy policy says no cookies and no server-side storage.
- The director photo in the PDF (KCB event backdrop) and the stock interior image were not used. The director is shown with a "CM" monogram instead.

## Open items / next steps
- [ ] User: the real domain and email (placeholders: redcrestwillows.com / info@redcrestwillows.com), plus phone and WhatsApp. Set them in the build config and rebuild.
- [ ] User: confirm assumptions: Kenya-based, delivery/collection wording, that the company collects residues from farmers.
- [ ] User: real photos (operations, the director if wanted), registration details, hosting choice.
- [ ] User: review the privacy and terms wording.

## Pointers
- Rebuild: `powershell -ExecutionPolicy Bypass -File tools\build-redcrest.ps1`
- Upload the contents of `redcrest-site/` to the web root.
