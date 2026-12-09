# redcrest-website: how to work on it

Standing instructions. Facts that change are in [CURRENT.md](CURRENT.md); the history is in the dated handoffs.

## Start
- Run `/handoff-kit:resume redcrest-website`.
- Project: `C:\Users\User\OneDrive\Documentos\Redcrest - org website`. Source is `redcrest-src/` (pages, assets, `htaccess.txt`); output is `redcrest-site/`.
- Live site: https://redcrest.jocateorg.com, for Redcrest Willows Ltd (agro-waste to biofuel). It is modelled on the Jocate site.

## Rules
- Contacts and the domain are set **only** in `$Config` of `tools/build-redcrest.ps1`. Change them there and rebuild; never hand-edit the output.
- Logo: the R roundel only. The M avatar is the Magento (Adobe) trademark and must not be used.
- Don't add claims, clients or figures that are not in the company profile PDF or confirmed by the user.

## Build and deploy (`/site-ops:deploy redcrest`)
1. `powershell -ExecutionPolicy Bypass -File tools/build-redcrest.ps1`
2. Confirm with the user, unless they asked for the deploy.
3. In Git Bash: `bash tools/deploy-redcrest.sh`. It tars `redcrest-site/`, copies it to ssh alias `bagsavvy` and unpacks it into `domains/jocateorg.com/public_html/redcrest`. That folder is inside Jocate's web root, so never touch Jocate's files from here.

## Verify
- Run `/site-ops:site-health redcrest` (7 sitemap URLs, headers, footer, SSL).
- URLs are clean (`/biofuels`); `.html` returns 301. Links are root-relative, so preview on the live subdomain, not via file://.

## Hand off
Write the handoff with `/handoff-kit:handoff` (topic `redcrest-website`).
