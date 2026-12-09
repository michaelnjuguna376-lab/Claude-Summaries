# jocate-data-agent: how to work on it

Standing instructions. Facts that change are in [CURRENT.md](CURRENT.md); the history is in the dated handoffs.

## Start
- Run `/handoff-kit:resume jocate-data-agent`.
- Local code: `C:\Users\User\OneDrive\Documentos\Jocate - org website\data-agent`. Its README has the diagram and a "what lives where" table.
- Server copy: git repo `~/jocate-agent` (outside the web root), on ssh alias `bagsavvy` (same Hostinger account).
- GitHub: `michaelnjuguna376-lab/jocate-data-agent` (private).

## Rules
- **Personal data never leaves the server.** Names, phones, emails and messages stay in MySQL. The repo, reports, handoffs and chat get only totals and anonymous reference numbers.
- Secrets (admin password hash, salt, report email settings) live in `~/jocate-private/config.php` on the server. Point to that file; never copy values.
- Data Steward agent changes go through `rules/rules.json`, following `PLAYBOOK.md`. It records what it learns in `LEARNINGS.md` and `SKILLS.md`.

## Operate (on the server, via `ssh bagsavvy`)
| Task | Command |
|---|---|
| Process new submissions | `php ~/jocate-agent/server/bin/etl.php` |
| Weekly job (what cron runs) | `/bin/bash ~/jocate-agent/server/bin/weekly.sh` |
| Report only, no git (testing) | `php ~/jocate-agent/server/bin/weekly.php --no-git` |
| Logs | `~/jocate-private/logs/` (etl, weekly, api, prospects) |

## Check the crons
- Run `/site-ops:site-health crons` (read-only). It tails `weekly.log`, `prospects.log` and `cron-test.log`.
- If the crons fire, there is a fresh `start` line after Monday 03:00 UTC (weekly) and Friday 07:00 UTC (prospects).
- As of 2026-12-09 they had **never fired**. The fix is in hPanel → Advanced → Cron Jobs, which only the user can reach.
- Once cron is proven, delete `~/jocate-private/cron-test.sh` (with the user's OK).

## Change server code
1. Edit locally.
2. Get it onto the server copy (commit and push, then `git pull` in `~/jocate-agent`).
3. Run the report-only command to test it.
4. `server/web/` holds copies of `public_html/api/submit.php` and `public_html/admin/index.php`. Keep the live files and the copies in step.
5. Admin views: contacts (default), `?view=analytics`, `?view=partners`, `?view=estimates`, `?view=security`.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `jocate-data-agent`). Give counts only, never contact details.
