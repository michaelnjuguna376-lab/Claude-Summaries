# redcrest-website: current state

_Last updated: 2026-12-01_

- **Site:** a static site for Redcrest Willows Ltd (agro-waste to biofuel: macadamia shells, bagasse, croton; Director Catherine N. Mutugu), modelled on jocateorg.com. Local: `c:\Users\User\OneDrive\Documentos\Redcrest - org website`.
- **Source of truth:** `redcrest-src/` (pages, assets, htaccess.txt). Build with `tools/build-redcrest.ps1`, which writes `redcrest-site/`. Contacts and the domain are set only in its `$Config`.
- **Contacts:** redcrest@gmail.com (as typed by the user, ownership unconfirmed). Phones are the same as Jocate's; WhatsApp goes to the secondary Jocate number.
- **Hosting:** to be https://redcrest.jocateorg.com on the jocateorg.com Hostinger account (ssh alias `bagsavvy`). Deploy with `bash tools/deploy-redcrest.sh`.
- **Status:** staged in `~/redcrest-staging` on the server, **not live**. Waiting for the user to create the subdomain in hPanel.

## Open items
- [ ] User creates the `redcrest` subdomain in hPanel. Then redeploy and verify the live site and SSL.
- [ ] Confirm ownership of redcrest@gmail.com.
- [ ] Own photos; privacy and terms review.
