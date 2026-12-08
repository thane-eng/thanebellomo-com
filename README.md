# thanebellomo.com

Personal name hub. The product lives at https://thecourageeconomy.net.

Production domain: https://www.thanebellomo.com

## GoDaddy DNS

- `A` `@` → `76.76.21.21` (legacy Vercel IP still valid)
- `CNAME` `www` → existing Vercel target
- `_vercel` TXT records only needed for first verification

WordPress files stay in Box as an archive. They are not this site.

## Redirect (Dec 2026)

thanebellomo.com is being retired as a standalone site. `vercel.json` sends every path
(except `/contact`, which thecourageeconomy.net/work still links to, plus icons, robots.txt
and sitemap.xml) to https://www.thecourageeconomy.net with
`utm_source=thanebellomo.com&utm_medium=referral&utm_campaign=legacy-domain-redirect`,
so GA4 in the Courage Economy property shows how many visits still arrive via the old domain.
Keep the domain registered and leave the email DNS records alone.
