# Project brief — MTL-SOLO-DA-080

## Objective
Which demographic groups should be considered for an outreach discovery pilot based on lower reported library engagement?

## Scope and data
**Official dataset:** [DCMS Community and Engagement Survey 2025/26 – libraries](https://www.gov.uk/government/statistics/community-and-engagement-survey-202526-libraries)

Download 'Community and Engagement Survey 2025/26 - Libraries: Data Tables' ODS (180 KB); read accompanying report and technical documentation, especially weights, confidence intervals and suppression.

**Required scope:** England adults age 16+, 2025/26 only, demographic age groups and one other dimension (e.g. deprivation if published). Choose same participation definition and survey base; do not compare different survey designs.

**Fields to locate:** participation question; demographic group; weighted estimate (%); confidence interval or standard error where supplied; unweighted base; suppression flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which groups have lower participation on the same question?
2. How large are gaps and how uncertain?
3. Which two or three groups warrant discovery rather than assumptions about barriers?

## Required output grain
`participation_summary.csv`: dimension,group,question,estimate_pct,overall_pct,gap_pp,base_n,ci_lower,ci_upper,quality_flag. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Identify physical library engagement in past 12 months if reported and exact wording/base. Extract demographic rows and overall estimate from same table.
2. Treat suppressed values as null. Calculate gaps.
3. Retain bases and intervals.
4. Present age and other dimension separately (not combined or additive). Avoid asserting statistical significance without publisher tests..

## Metrics
- participation rate = published weighted estimate
- gap (pp) = comparable overall rate minus group rate
- eligible group count
- interval width where published

## Required visualisations and decision
Gap plot with confidence intervals where supplied; separate demographic breakdowns and overall benchmark.

Two or three equitable outreach discovery ideas with observed estimates, limits and proposed engagement metric; avoid assumptions about individual users.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. England adults age 16+, 2025/26 only, demographic age groups and one other dimension (e.g. deprivation if published). Choose same participation definition and survey base; do not compare different survey designs.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).