# mak-0: how to work on it

Standing instructions. Facts that change are in [CURRENT.md](CURRENT.md); the history is in the dated handoffs.

## Start
- Run `/handoff-kit:resume mak-0`.
- Code: `C:\Users\User\Mak-0` (local git, branch `main`, no remote yet). README and RESEARCH.md explain the design.
- Entry point: `powershell -ExecutionPolicy Bypass -File Mak0.ps1 -Mode Watch|Daily|Weekly|Update|Baseline|SelfTest`.

## Rules
- Mak-0 is **read-only towards the server**. It reports and alerts; fixes stay a human decision. Any fix to the site goes through the `jocate-website` workflow, with the user's go-ahead.
- PowerShell 5.1 only (no Python or Node on this PC). Portable tools, no administrator rights.
- Keep the scripts ASCII or UTF-8 with BOM. The site-ops hook adds the BOM after edits.
- Secrets are DPAPI files written by `tools\Set-Mak0Secret.ps1 -Name smtp|urlhaus|webrisk`. Only the user types the values. Never read them into chat or handoffs.
- When extracting the YARA rules, take only `.yar` files. The rule repositories carry real malware samples that Defender quarantines.

## Routine
- **Schedule** (Task Scheduler, current user):
  - Watch: hourly
  - Update: daily 05:30
  - Daily: Mondays and Thursdays 06:15
  - Weekly: Sundays 07:00
- **Results:**
  - `reports\latest.html` and `logs\runs.jsonl` locally.
  - The admin page `https://jocateorg.com/admin/?view=security` flags a mode as overdue after 2 h (Watch), 96 h (Daily), 192 h (Weekly) or 50 h (Update).
- **After a server change you made on purpose** (e.g. a deploy), run `-Mode Baseline` so it is not flagged as tampering. The site's own deploys are recognised against the local `site/` build.
- **Before committing a change**, run `-Mode SelfTest`.

## Reading a report
- FAIL comes first.
- Known WARNs:
  - DMARC p=none (move to quarantine later, in hPanel DNS)
  - MariaDB version (patched by Hostinger)
  - Web Risk 403 BILLING_DISABLED until the user enables billing
  - the legal attestations in config
- SSL is Let's Encrypt (90 days) and renews automatically. Mak-0 and `/site-ops:site-health` both warn if it gets close.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `mak-0`). Give counts and findings, and the commit hash if code changed.
