# mta-sts.juliaehrenreich.de

Hosts the [MTA-STS](https://www.rfc-editor.org/rfc/rfc8461) policy for `juliaehrenreich.de` via GitHub Pages.

- Policy URL: https://mta-sts.juliaehrenreich.de/.well-known/mta-sts.txt
- Mail provider: mailbox.org (`mx: *.mailbox.org`)
- `.nojekyll` is required, otherwise Jekyll skips the `.well-known` directory.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push.
2. Bump the `id` in the `_mta-sts.juliaehrenreich.de` TXT record (e.g. `v=STSv1; id=$(date +%Y%m%d%H)`).
   Senders only re-fetch the policy when the id changes.

## Prerequisites

- DNS: `mta-sts.juliaehrenreich.de CNAME <github-user>.github.io.`
- DNS: `_mta-sts.juliaehrenreich.de TXT "v=STSv1; id=..."`
- DNS: `_smtp._tls.juliaehrenreich.de TXT "v=TLSRPTv1; rua=mailto:postmaster@juliaehrenreich.de"` (failure reports)
- Repo settings: Pages from `main` / root, custom domain set, "Enforce HTTPS" enabled.
