---
date: 2026-12-01
topic: redcrest-website
title: Logo decision: keep only the R roundel; Gmail-avatar "M" logo not used
status: done
---

# Redcrest logo decision

## Goal
The user asked to "use both logos": the R roundel from the company profile PDF, and the logo in the redcrestwillows@gmail.com profile picture.

## What was done
- Checked the Gmail-avatar logo. It is the Magento logo (an Adobe trademark: a hexagonal "M"), recoloured red, with the text "REDCREST WILLOWS LTD". Explained the trademark and confusion risk to the user and offered options.
- The user chose to **keep only the R roundel**. The live site is unchanged.
- Made `redcrest-profile-picture.png` (800x800, white background, clean single ring) in the project root, for the user to upload as the Gmail profile picture.

## Decisions (do not re-litigate)
- The Magento-derived "M" mark is not used on the site unless Redcrest shows written permission from Adobe. If the user later wants a second mark, offer an original crest design instead.

## Open items / next steps
- [ ] User: replace the Gmail profile picture with `redcrest-profile-picture.png`.
- [ ] Optional: Search Console; own photos; privacy and terms review.
