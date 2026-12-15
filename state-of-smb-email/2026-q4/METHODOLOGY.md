# Methodology: State of SMB Email, Q4 2026

**Population.** Active companies in the Sellvance database whose mail server (MX record) our crawler read within the 35 days before 1 December 2026: 12,659,786 domains. These are businesses with a website, found through official company registers, OpenStreetMap and web crawls. The set leans to the United States, Europe and small local businesses; it is not a random sample of all businesses, and "small business" here means "company with a website in our data".

**Filters.** One state per company: the latest reading within the 35-day window before the date. A country or industry with fewer than 1,000 companies is left out of the breakdowns. No company is named anywhere in the report or the data.

**Measurement.** The MX and DMARC records of the company's registrable domain, asked of our own resolvers on each crawl, about once a week. A resolver that did not answer writes nothing, so a timeout is never counted as "no record". The mail provider is named from the MX host names against a list of 39 operators; "unrecognised" (Other or self-hosted) is an MX that matches none of them. DMARC shares are over companies that have a mail server and whose DMARC answer we read (10,433,020).

**Changes.** Readings on 3 November and 1 December 2026. A change counts only if two crawls confirm it: the new value was seen on two crawls, and the old one was not seen again afterwards. Without that rule resolver hiccups look like hundreds of thousands of migrations a week.

**Breakdowns.** Country comes from the company's address and is known for 6,500,753 companies. Industry is assigned by our classifier and is known for 11,694,911.

**Definitions.**

| File | Contents |
| --- | --- |
| `numbers.json` | Headline figures, the dates and the parameters of the run |
| `mail_providers.csv` | Companies per recognised mail operator (`provider`) and its group |
| `mail_provider_groups.csv` | Companies per provider group, share of all companies |
| `dmarc_policy.csv` | Companies per DMARC policy (`absent`, `monitor` = p=none, `quarantine`, `reject`) |
| `dmarc_by_mail_provider.csv` | DMARC policy shares within each provider group; `dmarc_enforced` = quarantine + reject |
| `by_country.csv` | Per country (ISO code): provider group shares (`mail_*`, over all companies) and DMARC shares (`dmarc_*`, over `companies_dmarc_read`) |
| `by_industry.csv` | The same per industry |
| `dmarc_moves.csv`, `mail_provider_moves.csv` | Confirmed changes 3 Nov to 1 Dec: companies per (from, to), share of the companies read on both dates |

Groups: `google` Google Workspace, `microsoft365` Microsoft 365, `security_gateway` (Proofpoint, Mimecast and similar), `web_host` (mail of a hosting company), `other_mailbox` (other mailbox providers), `unrecognised` (other or self-hosted), `no_mx` (no mail server). Shares are fractions (0.4446 = 44.46%).

**Known limits.** Coverage leans to the US and Europe. Company size is known only for part of the companies, so the report does not break down by size except in the February-study comparison. A mail provider behind a gateway is counted as the gateway. One month of changes says nothing about a trend.

**Reproducing.** One run of `content_report state-of-smb-email --as-of 2026-12-01 --since 2026-11-03 --min-cell 1000` (generated 2026-12-08). Re-running it on the same data gives the same numbers.
