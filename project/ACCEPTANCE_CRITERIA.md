# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Comparable question/base | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | rates 0–100 | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | suppressed estimates null | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | no averaging weighted groups | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | five source cells checked | Record actual value, expected condition and evidence; pass/fail/blocked |
| T6 | uncertainty shown | Record actual value, expected condition and evidence; pass/fail/blocked |
| T7 | no claiming statistically significant differences from visual rank. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `dimension,group,question,estimate_pct,overall_pct,gap_pp,base_n,ci_lower,ci_upper,quality_flag` (unsupported optional values null with reason). |
| A4 | Gap plot with confidence intervals where supplied; separate demographic breakdowns and overall benchmark. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Two or three equitable outreach discovery ideas with observed estimates, limits and proposed engagement metric; avoid assumptions about individual users. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.