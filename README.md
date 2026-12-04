# LinkedIn Organic Performance Dashboard

An Excel dashboard and analysis of a year of organic LinkedIn activity (365 days, 238 posts), built to answer one question: **which single metric should the page grow to get more students, and when should it post to grow it?**

`Excel` · `Pivot Tables` · `Slicers` · `Data Cleaning` · `Descriptive Statistics` · `Dashboard Design`

| [LinkedIn_Organic_Analysis.xlsx](LinkedIn_Organic_Analysis.xlsx) | The full analysis workbook (clean data, pivots, dashboard) — click to download |

## The problem

The page relies on LinkedIn to attract students, but LinkedIn reports a dozen numbers and most measure *attention*, not *interest* — so it was hard to tell which posts actually drive enrolments. The raw export was also messy: dates in the wrong format, empty columns, and a few retraction adjustments.

## What I did

- **Cleaned the export** — rebuilt broken US-format dates so all 365 days were correct and ordered, removed all-zero columns, and flagged (not deleted) three days where members retracted a like/repost.
- **Validated the data** — recalculated LinkedIn's engagement rate from scratch (reactions + comments + reposts + clicks ÷ impressions); it matched the source on all 365 days.
- **Added the analysis layer** — day-of-week, ISO week, month, 7-day rolling averages, full descriptive statistics, and a spike-day (outlier) view.
- **Built the dashboard** — a one-page, slicer-driven view of reach, clicks, CTR and engagement by month and weekday, with a live key-insights panel.
- **Turned it into a decision** — distilled everything to one metric (**clicks**) and a concrete posting plan.

## Key findings

| Finding | Evidence |
|---|---|
| Clicks are what people actually do | 82% of engagement; comments + reposts < 1% |
| Reach and intent peak on different days | Tuesday best reach (729/day); Monday best CTR (9.1%) |
| A few days carry the year | 9 "big click" days ≈ 1 in 5 of all clicks |
| A slump reach alone would have hidden | Engagement rate fell 8.2% (Sep) → 2.7% (Oct) |
| Averages flatter a typical day | mean 415, median 356, max 1,655 impressions/day |

## Recommendation

Post a deliberate "enrol now" message on **two Mondays every month** and never skip a month — projected to add roughly a third more clicks a year (an estimate from the Monday concentration and the gap left by no-big-day months).

## Tools

Microsoft Excel — data cleaning, pivot tables, `SUMIFS`/`AVERAGEIFS`, `INDEX`/`MATCH`, slicers, rolling averages, descriptive statistics, dashboard design.

## Files

| File | What it is |
|---|---|
| `dashboard.png` | The one-page dashboard view |
| `LinkedIn_Organic_Analysis.xlsx` | The full analysis workbook (clean data, pivots, dashboard) |

---
*Organic LinkedIn data, Jul 2025 – Jul 2026. Figures from the cleaned analysis workbook; projected gains are estimates.*
