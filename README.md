# mta-sts

MTA-STS (Mail Transfer Agent Strict Transport Security, RFC 8461) lets a domain require sending
mail servers to deliver inbound mail over authenticated TLS to its listed MX hosts, preventing
downgrade and interception attacks.

This repository serves the policy for `enterprise-r.com` via GitHub Pages at
`https://mta-sts.enterprise-r.com/.well-known/mta-sts.txt`.

## Files

- `.well-known/mta-sts.txt` — the policy file:
  - `version`: protocol version (`STSv1`).
  - `mode`: `testing` (senders report failures without dropping mail), `enforce` (senders
    refuse delivery if TLS or the MX host fails validation), or `none`.
  - `mx`: mail exchanger hostname allowed for the domain.
  - `max_age`: seconds sending servers cache the policy.
- `index.html` — static landing page at `https://mta-sts.enterprise-r.com/`.
- `CNAME` — custom GitHub Pages domain (`mta-sts.enterprise-r.com`).
- `.nojekyll` — disables Jekyll so GitHub Pages serves the dotfile directory `.well-known/`.

## Discovery and reporting

Sending servers discover the policy from the `_mta-sts.enterprise-r.com` TXT record, whose `id`
field changes whenever the policy is updated so caches refresh. Delivery failures are reported
via TLS-RPT (SMTP TLS Reporting, RFC 8460), advertised at `_smtp._tls.enterprise-r.com`. DNS
records: `r/docs/system/dns.md`.

## Notice for enterprise-R members and bots

This repository is public. Anyone working here follows the stricter public-repository rule at
`r/docs/system/git.md`. Internal details are referenced only as R-Sys paths, never as private
URLs and never by copying their contents.
