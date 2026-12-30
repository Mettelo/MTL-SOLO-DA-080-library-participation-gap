# Public Library Participation Gap Analysis

**MTL-SOLO-DA-080 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A library engagement team must choose outreach audiences but visit counts alone do not reveal participation gaps across demographic groups.

**Decision owner:** Library community engagement manager at a fictional organisation.

**Commissioned decision:** Which demographic groups should be considered for an outreach discovery pilot based on lower reported library engagement?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Libraries data tables ODS (180 KB)](https://assets.publishing.service.gov.uk/media/6a705344862aaf18d9c62b27/community_and_engagement_2025_26_libraries_data_tables.ods)
- [Official release and report](https://www.gov.uk/government/statistics/community-and-engagement-survey-202526-libraries)



**Official dataset:** [DCMS Community and Engagement Survey 2025/26 – libraries](https://www.gov.uk/government/statistics/community-and-engagement-survey-202526-libraries)

Download 'Community and Engagement Survey 2025/26 - Libraries: Data Tables' ODS (180 KB); read accompanying report and technical documentation, especially weights, confidence intervals and suppression.

**Required scope:** England adults age 16+, 2025/26 only, demographic age groups and one other dimension (e.g. deprivation if published). Choose same participation definition and survey base; do not compare different survey designs.

**Fields to locate:** participation question; demographic group; weighted estimate (%); confidence interval or standard error where supplied; unweighted base; suppression flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** DCMS Crown copyright / OGL 3.0 unless otherwise stated; cite survey, question and tables. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which groups have lower participation on the same question?
2. How large are gaps and how uncertain?
3. Which two or three groups warrant discovery rather than assumptions about barriers?

## 4. How to complete it

1. Identify physical library engagement in past 12 months if reported and exact wording/base. Extract demographic rows and overall estimate from same table.
2. Treat suppressed values as null. Calculate gaps.
3. Retain bases and intervals.
4. Present age and other dimension separately (not combined or additive). Avoid asserting statistical significance without publisher tests..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/participation_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: dimension,group,question,estimate_pct,overall_pct,gap_pp,base_n,ci_lower,ci_upper,quality_flag. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Gap plot with confidence intervals where supplied; separate demographic breakdowns and overall benchmark. |
| D4 | `docs/03-validation/test_results.csv` | All 7 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Two or three equitable outreach discovery ideas with observed estimates, limits and proposed engagement metric; avoid assumptions about individual users. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- participation rate = published weighted estimate
- gap (pp) = comparable overall rate minus group rate
- eligible group count
- interval width where published

- Comparable question/base.
- rates 0–100.
- suppressed estimates null.
- no averaging weighted groups.
- five source cells checked.
- uncertainty shown.
- no claiming statistically significant differences from visual rank..

**Example (invented solely to demonstrate calculation):** Illustrative: overall 40%, group 28% yields 12 pp gap; not proof that all group members face barriers.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-080-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
