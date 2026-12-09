# potential-partners: how to work on it

Standing instructions. Facts that change are in [CURRENT.md](CURRENT.md); the history is in the dated handoffs.

## Start
- Run `/handoff-kit:resume potential-partners`.
- Files are in the data-agent repo: `agent/potential-partners.md`, `PROSPECTING.md`, `knowledge/`, `.claude/skills/prospect-research`, `prospects/prospects.json` (+ `validate.py`) and `prospects/reports/`.
- Cloud routine: "Jocate Potential Partners", Fridays 04:00 UTC. On the first Friday of each month it also writes `drafts/market-update-YYYY-MM.md`.

## Rules
- Use company-level public information only, with a citation for every claim. The agent **never contacts** companies.
- Never list existing clients or Synresins as prospects.
- Scoring is 0–100 (heat demand 30, haul distance 20, fossil fuel 15, scale 15, signals 15, access 5). Bands: priority 75+, strong 55–74, watch 35–54. Change the weights only in `knowledge/` and only with the user's agreement.
- Nation and Kenyan Wall Street block the agent (403). Use other sources.

## Delivery
`server/bin/prospects.sh` (Friday 07:00 UTC via hPanel cron) does three things:
1. `git pull`
2. imports into MySQL `jocate_prospects`, keeping team status and notes
3. emails `LATEST.md` and sends the WhatsApp top-5 via CallMeBot

Recipients and keys are in the private server config; never copy them into the repo or handoffs.

If the cron has not fired, a manual run is: `ssh bagsavvy "/bin/bash ~/jocate-agent/server/bin/prospects.sh"`. It sends messages, so **ask the user first**. Check the crons with `/site-ops:site-health crons`.

## Monthly market-update draft
1. Read the draft in `drafts/`, which is marked "DRAFT - needs human approval".
2. Check the citations and send the user a summary.
3. Only after the user approves, add it to the Jocate site via `site-src/insights-source.html` and rebuild. See topic `jocate-website`.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `potential-partners`). Give counts and bands; company names are fine, people's contact details are not.
