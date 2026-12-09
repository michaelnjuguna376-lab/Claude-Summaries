---
date: 2026-12-09
topic: potential-partners
title: Monthly market-update draft (Dec 2026) reviewed
status: in-progress
---

# Monthly market-update draft (Dec 2026) reviewed

## Goal
Check the first monthly market-update draft and summarise it for the user.

## What was done
- Cloned `michaelnjuguna376-lab/jocate-data-agent` read-only into the session scratchpad. The local `data-agent/` folder is not a git clone and has no `drafts/`.
- Read `drafts/market-update-2026-12.md` (committed 2026-12-04 in f1c9f35, the W49 run). It is about 1,100 words with 17 sources, and is marked "DRAFT - needs human approval".

## Result / verification
- **Content:**
  - Diesel held at KSh 227.76/l in Nairobi until the 14 December EPRA review, after the May record of KSh 242.92.
  - The electricity fuel charge is KSh 3.54/kWh, with KSh 4.5567/kWh in total adjustments.
  - Unga's biomass boiler is expected to cut steam costs by about 45%; the Dandora steam-as-a-service plant is included.
  - Charcoal is at a 78-month high, so households compete for wood; supply is short of demand (Jocate estimates).
  - Briquettes cost about 2x fuelwood per unit of energy.
  - No open firewood tenders were found.
  - Five takeaways for plant managers.
- **Issues to fix before publishing:**
  1. **Time-sensitive:** it builds on the 14 Dec EPRA review. Publish before then, or update the figures after it.
  2. Unsupported line: "far dearer than a year ago" has no year-ago figure.
  3. "Resin and adhesive makers ... have felt it" has no source and points towards an existing client's sector.
  4. Overstated: "biomass boilers are being commissioned ... sources cite 45%" rests on one company's expectation (Unga).
  5. Weak sources:
     - [7] is a headline only, not read.
     - [8], [9], [14] and [17] are search summaries.
     - [9] and [12] are undated; [12] is an old Reuters feature.
     - The charcoal price is from June.
- Not done: the source links were not opened or checked.
- **Side finding from the repo log:**
  - The cloud agents ran on schedule: partners W48 and W49, and Data Steward W48 to W50.
  - The Data Steward reports "no report since W46", consistent with the server crons not firing.
  - The W48 and W49 prospects were committed but never imported, emailed or sent by WhatsApp.

## Decisions
- Nothing was edited or published. The draft needs the user's approval first.

## Open items / next steps
- [ ] User: approve the draft, or ask for edits (the 5 fixes above); decide before 2026-12-14.
- [ ] Claude, after approval: edit the draft, add it to `site-src/insights-source.html`, rebuild and deploy Jocate (`/site-ops:deploy jocate`).

## Pointers
- GitHub: `michaelnjuguna376-lab/jocate-data-agent`, `drafts/market-update-2026-12.md` (commit f1c9f35).
