# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [DCMS Community and Engagement Survey 2025/26 – libraries](https://www.gov.uk/government/statistics/community-and-engagement-survey-202526-libraries)

Download 'Community and Engagement Survey 2025/26 - Libraries: Data Tables' ODS (180 KB); read accompanying report and technical documentation, especially weights, confidence intervals and suppression.

**Required scope:** England adults age 16+, 2025/26 only, demographic age groups and one other dimension (e.g. deprivation if published). Choose same participation definition and survey base; do not compare different survey designs.

**Fields to locate:** participation question; demographic group; weighted estimate (%); confidence interval or standard error where supplied; unweighted base; suppression flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
DCMS Crown copyright / OGL 3.0 unless otherwise stated; cite survey, question and tables. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Comparable question/base
- rates 0–100
- suppressed estimates null
- no averaging weighted groups
- five source cells checked
- uncertainty shown
- no claiming statistically significant differences from visual rank.