# claude-setup: current state

_Last updated: 2026-12-09_

- **Handoff system** (since 2026-11-25): this repo at `C:\Users\User\claude-handoffs`.
  - The rule is in `~/.claude/CLAUDE.md` (global, all projects).
  - Since 2026-12-09 the hooks come from the **handoff-kit** plugin, not from `~/.claude/settings.json`. It covers:
    - the index and open-items digest at session start
    - topic state injected when a topic is named
    - the secret guard
    - the handoff reminder at Stop
    - git sync with a secret scan
  - `scripts/session-start.ps1` and `scripts/sync.ps1` in this repo are kept but no longer wired in.
  - Every topic has an `INSTRUCTIONS.md` (standing how-to, added 2026-12-09). It is injected together with CURRENT.md when the topic is named.
- **Plugins** (since 2026-12-09): local marketplace `local-workflows` at `C:\Users\User\claude-plugins` (no git yet), installed at user scope and read from that folder:
  - `handoff-kit`: `/handoff-kit:handoff`, `:resume`, `:open-items`, `:new-topic`. Topic keywords and the email allowlist are in `config/topics.json`.
  - `site-ops`: BagSavvy brand guard, PS 5.1 BOM fix, Jocate `$ver` reminder, post-deploy checklist. Commands: `/site-ops:deploy`, `/site-ops:site-health`. Sites are in `config/sites.json`.
- Project skills installed in the website project: frontend-design, ui-ux-pro-max, design-taste-frontend, impeccable, web-design-guidelines.
- Custom agents: data-steward, potential-partners.

- **GitHub mirror:** https://github.com/michaelnjuguna376-lab/Claude-Summaries (branch `main`). Connected 2026-11-25. Git for Windows 2.56.1 is installed at `C:\Program Files\Git`, and credentials are stored in Git Credential Manager.

## Open items
- [ ] User: restart VS Code or start a new session after 2026-12-09 so the plugin hooks load. Confirm the handoff index loads once, not twice.
- [ ] Optional: git plus a private remote for `C:\Users\User\claude-plugins`.
