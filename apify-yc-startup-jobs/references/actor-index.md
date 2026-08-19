# Actor routing: which one for which job

| The user wants | Use |
|---|---|
| Pay and equity ranges across YC or top-investor startups | `johnvc/wellfound-jobs-api` with `ycOnly` or `topInvestorsOnly` (this skill) |
| A comp comparison held constant on funding stage | `johnvc/wellfound-jobs-api` with `companyStage` (this skill) |
| Live startup jobs to apply to or list on a board | `johnvc/wellfound-jobs-api` with `roles` and `remoteOnly` (apify-remote-startup-jobs skill) |
| The same job data from LinkedIn | `johnvc/linkedin-jobs-api` |
| Postings aggregated across the whole web | `johnvc/Google-Jobs-Scraper` |
| Funding rounds, investors, and financials for a company | `johnvc/crunchbase-company-api` |
| Headcount and industry for a company | `johnvc/linkedin-company-api` |

## Choosing between the two Wellfound skills

Both call the same Actor; they differ in what you do with the rows.

- **This skill** answers "what does this class of company pay", so it optimises for the numeric fields. Turn descriptions off, pull a large sample, read the `compensation` dataset view, and report ranges with a coverage count.
- **apify-remote-startup-jobs** answers "what is open right now", so it optimises for coverage and freshness. Keep descriptions on when a human will read the result, sort on `postedAt`, dedupe on `url`.

Running a wide daily crawl with descriptions on to answer a comp question is the expensive mistake this pair exists to prevent.

## Pairing with company enrichment

The `company` object gives you name, size, stage, and Wellfound's own badges. When a comp question turns into a company question, for example "how much have these companies actually raised", hand the company names to `johnvc/crunchbase-company-api` for funding rounds and investors, or `johnvc/linkedin-company-api` for headcount and industry.

## What the Actor covers

Wellfound role pages, remote role pages, role plus location pages, city pages, and the general jobs feed, paginated to the end of the result set. It also accepts pasted Wellfound search URLs through `startUrls`.

Not covered in this version: company directory browsing, and anything requiring a logged-in session.
