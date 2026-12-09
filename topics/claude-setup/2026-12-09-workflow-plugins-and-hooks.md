---
date: 2026-12-09
topic: claude-setup
title: Workflow plugins and hooks: handoff-kit and site-ops
status: done
---

# Workflow plugins and hooks: handoff-kit and site-ops

## Goal
Build Claude Code plugins and hooks from the workflows the handoffs record: handoff bookkeeping, Hostinger site builds and deploys, live checks, the BagSavvy brand boundary, and dated open items.

## What was done
- Created a local plugin marketplace `local-workflows` at `C:\Users\User\claude-plugins` (README.md explains each hook) with two plugins.
- **handoff-kit** (`plugins/handoff-kit`):
  - SessionStart: compact INDEX (newest 3 per topic) plus an open-items digest with overdue items. Replaces `claude-handoffs/scripts/session-start.ps1`.
  - UserPromptSubmit: injects a topic's CURRENT.md once per session when the topic is named. Keywords are in `config/topics.json`.
  - PreToolUse: inside the handoff repo, denies keys, tokens, password values and phone numbers, and asks about non-allowlisted emails.
  - PostToolUse and Stop: the Stop hook asks once per batch of work if no handoff was written since that work.
  - Stop (async) sync: commits and pushes, but unstages and skips the push if the added lines look like secrets. Replaces `scripts/sync.ps1`.
  - Commands: `/handoff-kit:handoff`, `:resume`, `:open-items`, `:new-topic`. Helper scripts: new-handoff, register-handoff, new-topic, open-items.
- **site-ops** (`plugins/site-ops`, sites in `config/sites.json`):
  - BagSavvy brand guard on `src/products.json`: denies a designer-brand mention without verification.service plus a real certificate.
  - UTF-8 BOM auto-fix for non-ASCII .ps1 files.
  - Once-per-session `$ver` bump reminder after Jocate CSS/JS edits.
  - Post-deploy checklist after scp/rsync/deploy*.sh commands.
  - Commands: `/site-ops:deploy`, `/site-ops:site-health` (read-only: status, https redirect, headers, footer, SSL, sitemap, cron logs over ssh).
- Installed both with `claude plugin marketplace add` and `claude plugin install` (user scope). Removed the old SessionStart/Stop entries from `~/.claude/settings.json`; the plugin replaces them.

## Result / verification
- `claude plugin validate` passed for the marketplace and both plugins. `claude plugin list` shows both enabled.
- Every hook was pipe-tested with sample input:
  - Secret, phone and email guards fire. No false positives on the existing handoff repo, after allowlisting 2 Redcrest business addresses.
  - The Stop reminder fires once per batch and respects stop_hook_active.
  - Brand guard: denies "Prada" without a certificate, and the placeholder certificate, and "Hermes" with the accent. Allows the current catalogue and certified items.
  - BOM fix, `$ver` reminder and deploy checklists all fire.
- Bookkeeping scripts were tested on a scratch copy of the repo. Sync was tested on a throwaway git repo: it blocked a token, then pushed once the file was clean.
- site-health live run (2026-12-09): all 3 sites pass (home 200, https redirect, 5 headers, footer, sitemaps all 200).
  - SSL: Redcrest to 2027-03-01, BagSavvy 2027-02-14, Jocate 2027-02-13.
- Not yet seen in a real session: hooks load from the next session start. This handoff was written with the plugin's own scripts.

## Decisions
- PowerShell 5.1 scripts, ASCII-only (a literal accented character in a BOM-less script broke the brand regex during testing, which is the gotcha site-ops now fixes).
- Brand guard denies rather than asks, matching the recorded boundary. The user can still edit products.json by hand.
- Two dispatcher scripts per plugin per event, to keep PowerShell start-up cost down.
- Overdue means a date after "due/on/by/after/before/until/from"; plain "(2026-12-01)" mentions do not count.

## Later the same day: topic instructions
- Wrote a standing `INSTRUCTIONS.md` in every topic folder (bagsavvy-website, jocate-website, jocate-data-agent, potential-partners, mak-0, redcrest-website, claude-setup, general). Each covers how to start, the rules and boundaries, exact build/deploy/run commands, verification, and the handoff. Commands were taken from the project READMEs and scripts.
- handoff-kit changes:
  - The topic hook now injects INSTRUCTIONS.md before CURRENT.md (tested: the Redcrest prompt loads both, about 3.6k chars).
  - `/handoff-kit:resume` reads INSTRUCTIONS.md first.
  - `new-topic.ps1` creates an INSTRUCTIONS.md skeleton.
- Deploy detection in both plugins now matches only commands that *run* scp/rsync/deploy scripts, not ones that grep or read them. The false positive was seen live in this session; re-tested with 6 cases.
- SSL answer for the user: all three certificates are Let's Encrypt (90-day), issued via Hostinger's free SSL and auto-renewed by Hostinger. Site-health warns under 30 days and fails under 14.

## Open items / next steps
- [ ] User: restart VS Code or start a new session so the plugin hooks load; confirm the "Loading handoff index" status appears once (not twice).
- [ ] Optional: put `C:\Users\User\claude-plugins` under git with a private GitHub remote.

## Pointers
- `C:\Users\User\claude-plugins\README.md`, `plugins/*/config/*.json`, `~/.claude/settings.json`
