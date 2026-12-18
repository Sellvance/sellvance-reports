# State of SMB Email, Q4 2026

**Most small businesses still don't enforce DMARC.** We read the mail setup of 12.7 million company domains. Of those that receive mail, 44% publish no DMARC record at all, and only one in five tells receivers to reject or quarantine mail that fails it.

Published 15 December 2026, data as of 1 December 2026. With charts: https://sellvance.com/reports/state-of-smb-email/2026-q4/ . Data: [`data/`](data/), method: [METHODOLOGY.md](METHODOLOGY.md).

The report in 6 minutes, on video: https://www.youtube.com/watch?v=Nv3Ta3pmQhM

| | |
| --- | ---: |
| Businesses with a mail server that publish no DMARC record | 44% |
| ...that enforce it (quarantine or reject) | 21% |
| Company domains that accept no email at all | 18% |

## The short answer

As of 1 December 2026, 10.4 million small and mid-size businesses in our database have a mail server and a DMARC answer we could read. 44% of them publish no DMARC record. Another 35% publish one in monitoring mode (`p=none`), which reports failures and blocks nothing. Only 21% ask receiving servers to quarantine or reject mail that fails authentication.

![DMARC policy of 10.4 million company domains with a mail server](charts/chart-dmarc-policy.png)

That matters in two directions. Anyone can send mail that looks like it comes from a domain without an enforced policy, so these businesses are easy to impersonate. And since Google, Yahoo and Microsoft started requiring DMARC from bulk senders, a domain without a record has a harder time reaching the inbox at all.

## Who hosts small-business email

Google Workspace and Microsoft 365 are almost level: 18% and 17% of the 12.7 million company domains. The largest group is everything else: regional providers, hosting companies' own servers and self-hosted mail that none of the 39 operators we recognise matches.

![Who hosts the mail of 12.7 million company domains](charts/chart-mail-hosting.png)

| Mail provider | Companies | Share |
| --- | ---: | ---: |
| Google Workspace | 2,273,012 | 17.9% |
| Microsoft 365 | 2,184,979 | 17.3% |
| Security gateway (Proofpoint, Mimecast...) | 521,054 | 4.1% |
| Web host mail | 855,952 | 6.8% |
| Other mailbox provider | 269,111 | 2.1% |
| Other or self-hosted | 4,332,779 | 34.2% |
| No mail server | 2,222,899 | 17.6% |

## Microsoft 365 customers enforce DMARC twice as often as Google's

The provider predicts the policy. Businesses behind a security gateway such as Proofpoint or Mimecast enforce DMARC most often, which fits: they already paid for email security. Microsoft 365 customers enforce about twice as often as Google Workspace customers. Mail hosted by a web host is the least protected.

![Share of domains enforcing DMARC by mail provider](charts/chart-dmarc-by-provider.png)

| Mail provider | Companies | No record | p=none | Enforced |
| --- | ---: | ---: | ---: | ---: |
| Google Workspace | 2,272,673 | 48% | 37% | 15% |
| Microsoft 365 | 2,184,717 | 36% | 31% | 32% |
| Security gateway (Proofpoint, Mimecast...) | 521,000 | 20% | 26% | 54% |
| Web host mail | 855,864 | 43% | 50% | 8% |
| Other mailbox provider | 268,989 | 53% | 29% | 18% |
| Other or self-hosted | 4,329,777 | 50% | 33% | 17% |

## By industry

Financial services lead, as regulators and fraud make them. Media and entertainment businesses, the largest group in the data, enforce least.

![Share of domains enforcing DMARC by industry](charts/chart-dmarc-by-industry.png)

| Industry | Companies | No record | p=none | Enforced |
| --- | ---: | ---: | ---: | ---: |
| Media & Entertainment | 1,779,484 | 54% | 34% | 12% |
| Retail & Consumer | 1,577,001 | 39% | 40% | 21% |
| Professional Services | 1,344,069 | 45% | 36% | 19% |
| Technology | 1,184,731 | 37% | 33% | 29% |
| Healthcare & Life Sciences | 824,219 | 46% | 34% | 19% |
| Food & Beverage | 793,411 | 39% | 30% | 31% |
| Manufacturing & Industrial | 773,163 | 44% | 33% | 23% |
| Consumer Services | 630,736 | 50% | 32% | 18% |
| Education | 595,218 | 41% | 39% | 20% |
| Construction & Property | 594,577 | 49% | 31% | 19% |
| Public Sector & Nonprofit | 572,583 | 40% | 37% | 23% |
| Hospitality & Travel | 472,121 | 43% | 40% | 17% |
| Financial Services | 268,933 | 29% | 26% | 45% |
| Transport & Logistics | 125,419 | 44% | 33% | 23% |
| Energy & Environment | 95,234 | 35% | 33% | 32% |
| Agriculture & Primary | 64,012 | 47% | 36% | 17% |

## By country

Which of the two leads depends on the country. Microsoft 365 is far ahead in the Netherlands, Australia and the United Kingdom; Google Workspace in India, Brazil and Japan; in the United States they are level. Poland, Italy and Germany stand out for mail on their own or regional servers (more than half of domains); China and Japan for domains that accept no mail at all (55% and 27%).

![Google Workspace and Microsoft 365 by country](charts/chart-google-vs-microsoft.png)

The 20 countries with the most companies in the data; all of them in [`data/by_country.csv`](data/by_country.csv).

| Country | Companies | Google | Microsoft 365 | No mail server | DMARC enforced |
| --- | ---: | ---: | ---: | ---: | ---: |
| United States | 2,879,256 | 24% | 25% | 14% | 27% |
| Germany | 475,500 | 4% | 20% | 5% | 30% |
| United Kingdom | 405,367 | 18% | 35% | 8% | 28% |
| France | 287,689 | 11% | 19% | 11% | 27% |
| Canada | 221,631 | 25% | 32% | 11% | 28% |
| Netherlands | 197,144 | 11% | 40% | 5% | 35% |
| Australia | 155,332 | 21% | 41% | 8% | 27% |
| India | 150,496 | 36% | 12% | 10% | 18% |
| Italy | 142,864 | 12% | 17% | 7% | 15% |
| Spain | 141,634 | 16% | 18% | 8% | 25% |
| Brazil | 121,226 | 22% | 16% | 7% | 19% |
| Japan | 89,129 | 15% | 7% | 27% | 11% |
| Norway | 74,237 | 11% | 43% | 7% | 40% |
| Finland | 73,926 | 16% | 35% | 7% | 15% |
| Switzerland | 73,748 | 9% | 34% | 6% | 33% |
| Poland | 72,988 | 8% | 17% | 6% | 38% |
| Belgium | 62,935 | 13% | 39% | 7% | 27% |
| China | 59,555 | 2% | 2% | 55% | 18% |
| Austria | 52,809 | 6% | 28% | 6% | 22% |
| Sweden | 47,923 | 14% | 42% | 8% | 29% |

## What changed in November

2,082,024 companies were read both on 3 November and on 1 December. Of those, 24,780 changed their DMARC policy in a way two crawls confirmed. Most of the movement is businesses publishing their first record:

| From | To | Companies |
| --- | ---: | ---: |
| No record | Monitoring (p=none) | 18,617 |
| Monitoring (p=none) | Quarantine | 1,395 |
| No record | Quarantine | 1,234 |
| No record | Reject | 992 |
| Monitoring (p=none) | No record | 852 |
| Monitoring (p=none) | Reject | 477 |

Nine in ten of those first records are `p=none`: a business that adds DMARC to get its mail delivered, and stops there. Mail provider moves were rarer (6,276 confirmed). One month is too short to call a Google-to-Microsoft trend in either direction; the next issues will report it quarter by quarter.

## Why Microsoft's share is lower than in our February 2026 study

Because the companies are different. The February study (https://sellvance.com/blog/business-email-hosting-study-2026/) looked at about 2 million companies from our contacts database, which leans to larger firms, and found Microsoft at 32%. This report covers 12.7 million company domains, most of them small local businesses. Microsoft's share grows with company size: among the companies whose headcount we know, it hosts 22% of the mail of firms with 1-9 people and 56% of firms with 1,000 or more, while Google's share falls from 29% to 9%.

## Using the data

Free to reuse under CC BY 4.0. Credit "Sellvance, State of SMB Email" with a link to https://sellvance.com/reports/state-of-smb-email/ . Next issue: January 2027.
