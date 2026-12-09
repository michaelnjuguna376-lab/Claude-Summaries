# claude-setup: how to work on it

Standing instructions. Facts that change are in [CURRENT.md](CURRENT.md); the history is in the dated handoffs.

## What it covers
- Claude Code settings (`~/.claude/settings.json`) and the global rules (`~/.claude/CLAUDE.md`).
- This handoff repo.
- The local plugin marketplace at `C:\Users\User\claude-plugins` (`handoff-kit`, `site-ops`).

## Rules
- Hooks belong in the plugins, not in `settings.json`. That avoids running the same hook twice.
- Plugins are read straight from `C:\Users\User\claude-plugins`, so edits take effect at the next session. After a manifest change, run `claude plugin validate C:/Users/User/claude-plugins`.
- Plugin scripts are Windows PowerShell 5.1 and **ASCII-only**. Write accented characters as regex escapes (`\u00e8`).
- Hook stdin can arrive with a BOM; `Read-HookInput` strips it. PS 5.1 also returns a JSON array as one item, so wrap the parsed variable in `@()`.
- Test a hook by piping sample JSON into the script, e.g.
  `'{"session_id":"t","tool_name":"Write","tool_input":{...}}' | powershell -NoProfile -File <script>`.
  Test bookkeeping scripts against a copy of the repo with `$env:HANDOFF_ROOT`.

## Common changes
| Want | Change |
|---|---|
| A topic should load on new words | `plugins/handoff-kit/config/topics.json` → `topics.<name>` (case-insensitive regexes) |
| A business email keeps triggering "ask" | the `allowedEmails` list in the same file |
| A new or moved site | `plugins/site-ops/config/sites.json` (most specific `match` first) |
| New topic | `/handoff-kit:new-topic` |

## Never
Put secrets, phone numbers or customer details in this repo; it is pushed to GitHub. The PreToolUse guard and the sync scan both block them. If sync refuses, the next session start shows a warning. Clean the files and the next Stop pushes.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `claude-setup`).
