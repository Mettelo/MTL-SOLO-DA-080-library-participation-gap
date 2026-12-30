# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [DCMS Community and Engagement Survey 2025/26 – libraries](https://www.gov.uk/government/statistics/community-and-engagement-survey-202526-libraries)

Download 'Community and Engagement Survey 2025/26 - Libraries: Data Tables' ODS (180 KB); read accompanying report and technical documentation, especially weights, confidence intervals and suppression.

**Required scope:** England adults age 16+, 2025/26 only, demographic age groups and one other dimension (e.g. deprivation if published). Choose same participation definition and survey base; do not compare different survey designs.

**Fields to locate:** participation question; demographic group; weighted estimate (%); confidence interval or standard error where supplied; unweighted base; suppression flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for participation question; demographic group; weighted estimate (%); confidence interval or standard error where supplied; unweighted base; suppression flag. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Identify physical library engagement in past 12 months if reported and exact wording/base. Extract demographic rows and overall estimate from same table.
2. Treat suppressed values as null. Calculate gaps.
3. Retain bases and intervals.
4. Present age and other dimension separately (not combined or additive). Avoid asserting statistical significance without publisher tests..

Pause and calculate one metric manually before charting. Illustrative: overall 40%, group 28% yields 12 pp gap; not proof that all group members face barriers. Work from the actual data rather than the example.

## Day 6: build the charts
Gap plot with confidence intervals where supplied; separate demographic breakdowns and overall benchmark. Export the table to `outputs/participation_summary.csv` with columns dimension,group,question,estimate_pct,overall_pct,gap_pp,base_n,ci_lower,ci_upper,quality_flag. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Comparable question/base.
2. rates 0–100.
3. suppressed estimates null.
4. no averaging weighted groups.
5. five source cells checked.
6. uncertainty shown.
7. no claiming statistically significant differences from visual rank..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Two or three equitable outreach discovery ideas with observed estimates, limits and proposed engagement metric; avoid assumptions about individual users.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).