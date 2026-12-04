# Tech Layoffs in 2026: What the Data Shows

An exploratory analysis of 818 layoff events in 2026, focused on the tech industry, built with Python and pandas.

## Questions
1. How many tech layoffs were labeled AI-driven?
2. Which months and companies drove the totals?
3. Can the monthly summary file be trusted?

## Key findings
- **Tech cut 189,363 jobs across 162 events**, about 23% of all jobs cut across industries (825,278).
- **69.3% of tech jobs cut carry the dataset's "AI-driven" label.** This is the dataset's classification, not necessarily the companies' stated reason.
- **March was the peak month for tech**, with 60,965 jobs cut.
- **Cuts are highly concentrated.** Oracle, Amazon, Meta, Intel and Cognizant account for 49.9% of all tech jobs cut.
- **The typical layoff is small.** The median tech event was 200 jobs, but the mean was about 1,169, pulled up by a few very large events.

![Tech jobs cut by month](images/tech_jobs_by_month.png)
![Top tech companies](images/top_tech_companies.png)
![Reasons for cuts](images/tech_cuts_by_category.png)

## Data quality notes
- **Dates:** the `Date` column had no year, and 30 rows were malformed. 24 had a month but no day (parsed as the 1st of the month). 6 had only a year (Chevron, Citigroup, Procter & Gamble, Bosch, Telefonica, Accenture) and were left without a month instead of guessing.
- **Reconciliation:** the monthly summary file matches the row-level data exactly for every month. The 64,820-job gap in totals comes entirely from those 6 no-month events.
- **Percent column:** `Workforce %` was stored as text (e.g. "2.4%") and converted to numbers.

## Limitations
- Covers 2026 only, and the source is a third-party aggregator using news reports, not official filings.
- "AI-driven" is the aggregator's label.
- Results might be sensitive to a very few large evnts as earlier stated(the difference in the mean and meadian events).

## Methods
Python, pandas (cleaning, `groupby`, `merge`), matplotlib.
 
## Data
layoffhedge.com, free to use with attribution; check the header lines of the CSV files. Downloaded on 2nd December, 2026.