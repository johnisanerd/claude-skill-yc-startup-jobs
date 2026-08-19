# Cost guardrails, sampling rules, and error recovery

## Confirm live pricing before a batch

Never quote a price from memory. Read it:

```bash
apify actors info "johnvc/wellfound-jobs-api" --json \
  --user-agent apify-awesome-skills/apify-yc-startup-jobs \
  2>/dev/null
```

## The three charge events, and which lever moves each

| Event | Fires | Turn it off with |
|---|---|---|
| `job-listing` | Once per job row delivered | Nothing. This is the base charge. Cap it with `maxItems`. |
| `job-description` | Once per row carrying the full description | `includeDescription: false` |
| `job-detail` | Once per job enriched from its detail page | `fetchJobDetails: false` (the default) |

For comp work, set `includeDescription: false`. Nobody averages prose, and turning it off removes a charge event from every row in the sample.

`job-detail` is roughly four times a listing charge. It is worth it on a shortlist of ten or fifteen rows when you want `detailSalary` to audit the parse. It is not worth it across two hundred.

There is no start fee, so an exploratory run that returns nothing costs essentially nothing.

## Sample size, and the mistake that ruins the number

`maxItems` defaults to 50. That is fine for a look at the row shape and too thin to quote a median from, because only a fraction of postings publish pay at all. For a figure you intend to report, 150 to 200 rows on one role is a sane floor.

Watch the multiplication: every role and location pair becomes its own search thread. Two roles across three cities is six threads, and `maxItems` is the cap across the whole run, not per thread.

Thresholds worth honouring:

- Under about $5: proceed, mention the estimate.
- $5 to $20: warn the user first.
- Over $20: get explicit confirmation, and say the figure is approximate.

## How to summarise without lying

1. Drop rows where the field is null before you average. A missing salary is not a zero salary, and treating it as one drags the distribution down.
2. Count the survivors and report that count next to the figure. "Median 165k across the 24 of 150 postings that published a number" is a defensible sentence.
3. Summarise salary and equity separately. The set of postings that publish salary and the set that publish equity overlap only partly, so they are different samples with different sizes. As a rough shape, one 30-row YC engineering and product sample taken while writing this had 28 rows with a salary and only 5 with an equity figure, and every equity value sat between 0.01 and 0.15 percent. Expect equity coverage to be the thin one.
4. Report a range, or a median with quartiles. A single mean over a skewed, partially observed sample is the least useful thing you can produce.
5. Stamp the run date on the figure. Postings turn over and the number moves.

## Do not use `minEquity` to mean "published equity"

It is tempting, and it is wrong. `minEquity` drops any row whose `equityMax` is null or below the number you give, and the field takes whole percents only, so the smallest non-zero setting is 1 percent. Typical Wellfound postings offer somewhere between 0.05 and 0.5 percent for a non-founding role, so `minEquity: 1` throws away almost the whole sample. Verified on a live run: `ycOnly` plus `minEquity: 1` across two engineering roles returned one `NoMatchingJobs` row and no jobs at all.

Pull the sample without it and filter `equityMin != null` in your own code. That gives you the published-equity subset and the coverage count in one pass, which is what you need to report anyway.

## Filtered jobs are free, error rows are not

Jobs removed by `ycOnly`, `topInvestorsOnly`, `companyStage`, `minSalary`, `minEquity`, or `excludeKeyword` are never charged, so filtering at the source cuts the bill as well as the noise.

An `error` row is still a dataset item. A scheduled run against a dead role slug quietly produces one every time.

## Role slugs Wellfound actually serves

Wellfound returns a 404 for any role slug it does not serve.

Recognised slugs: `software-engineer`, `backend-engineer`, `frontend-engineer`, `full-stack-engineer`, `mobile-engineer`, `machine-learning-engineer`, `devops-engineer`, `developer`, `engineer`, `data-scientist`, `data-analyst`, `product-manager`, `product-designer`, `designer`, `ui-ux-designer`, `graphic-designer`, `marketing`, `growth-marketer`, `sales-manager`, `account-manager`, `hr-manager`, `operations-manager`, `financial-analyst`.

Plain words mapped for you include `software`, `swe`, `programmer`, `dev`, `backend`, `frontend`, `fullstack`, `devops`, `sre`, `mobile`, `ios`, `android`, `ml`, `ai`, `machine learning`, `data`, `data science`, `analyst`, `analytics`, `pm`, `product`, `design`, `ux`, `ui`, `sales`, `growth`, `hr`, `people`, `ops`, `operations`, `finance`, `recruiter`.

Anything else is passed through as a slug and comes back as `NoSuchSearchPage` if Wellfound does not serve it.

## Keyword is a filter, not a search

Wellfound serves no site-wide free-text search, so `keyword` narrows the jobs on the pages a run already fetched. Build the sample from `roles` and `locations`, and use `keyword` only to narrow further. A keyword naming an industry rather than a job function will often match nothing.

## Error codes and what to do

| `error_type` | Meaning | Action |
|---|---|---|
| `NoSuchSearchPage` | The role or location slug is not a page Wellfound serves | Check it against the slug list above. |
| `SearchPageUnavailable` | The pages did not load on this run | Usually a temporary block on automated traffic. Retry, keep the residential proxy setting on. |
| `NoMatchingJobs` | Pages loaded, filters removed everything | With `ycOnly` on, this often just means few YC companies are hiring that role in that city. Widen the role or drop the location. |
| `InvalidStartUrl` | A `startUrls` entry is not a usable Wellfound search URL | Paste the URL from a real Wellfound search page. |
| `NoValidTarget` | The run has no role, location, or URL to work from | Give it at least one of `roles`, `locations`, or `startUrls`. |

## Dedupe on `url`

`url` is canonical and slug-free, so it survives a company editing a job title. If you pool several runs into one sample, dedupe on `url` first or the repeats will weight the average.
