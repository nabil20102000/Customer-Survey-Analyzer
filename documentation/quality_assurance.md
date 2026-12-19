# Project 03 — Customer Survey Analyzer
## Day 7 QA Report: Steps 1–3

**Date:** 20 December 2026  
**Workbook:** `Customer_Survey_Analyzer_Day7_QA_Step3.xlsx`

**Scope:** Steps 1–3 checked. Day 7 Step 4 (business insights) and Step 5 (documentation/GitHub) remain pending and were not started.

## Step 1 — Data and KPI validation: PASS

- 400 records; 400 unique ResponseIDs; no blank IDs.
- Date range: 2 January–30 June 2026.
- No invalid values found in the checked category, rating, NPS and feedback-category fields.
- All seven calculated columns contain formulas for all 400 rows.
- Missing values: SupportRating 111 (legitimate no-support-interaction blanks); Feedback 42; all other fields 0.
- Blank feedback and `No Feedback` classifications reconcile exactly.

Independent KPI results:

| Metric | Result |
|---|---:|
| Responses | 400 |
| Average overall rating | 3.785 |
| CSAT | 66.00% |
| NPS | -26.75 |
| Promoters / Passives / Detractors | 81 / 131 / 188 |
| Average product rating | 3.8975 |
| Average delivery rating | 3.6650 |
| Average support rating (nonblank only) | 3.8651 |
| Written feedback | 358 |
| Feedback response rate | 89.50% |

NPS categories total 400 and NPS independently recalculates to -26.75. Existing Analysis checks B14 and B15 both display PASS.

## Step 2 — PivotTable and feedback QA

Eight PivotTables exist and share PivotCache ID 5: `ptRegion`, `ptProduct`, `ptChannel`, `ptSegment`, `ptMonthly`, `ptNPSDistribution`, `ptFeedback`, and `ptKPI`. The displayed analytical results reconcile with the cleaned data.

Feedback category counts independently checked:

| Category | Count |
|---|---:|
| Positive Experience | 91 |
| Other | 65 |
| Delivery Delay | 55 |
| Customer Support | 34 |
| Packaging | 29 |
| Price/Value | 29 |
| Product Range | 22 |
| Website/App Usability | 22 |
| Product Quality | 11 |
| No Feedback | 42 |
| **Total** | **400** |

No blank FeedbackCategory values or blank-feedback/category mismatches were found.

**Design observation:** `ptFeedback` is currently grouped by raw comment text, not `FeedbackCategory`. Its dashboard chart therefore represents the most frequent written comments, not category totals. I did not rewrite PivotTable internals automatically because that can damage the PivotTable cache/layout. The category classification itself is valid and its counts above are verified.

## Step 3 — Dashboard and filter QA

- Four charts present and their source ranges point to the relevant PivotTable outputs/helper cells.
- Four KPI cards use GETPIVOTDATA against `ptKPI`.
- Dashboard exported to PDF successfully; all four chart titles appeared in the rendered output.
- Found that `ptFeedback` was missing from all four slicer-cache connection lists and the timeline connection list.
- Corrected the QA workbook so all five filter controls include all eight PivotTables.

Independent filter benchmarks:

| Scenario | Responses | CSAT | Avg rating | NPS |
|---|---:|---:|---:|---:|
| Region = North | 69 | 71.01% | 3.797 | -36.23 |
| Product = Electronics | 96 | 63.54% | 3.677 | -29.17 |
| Segment = Returning | 222 | 67.57% | 3.829 | -22.52 |
| Channel = App | 156 | 76.28% | 3.994 | -13.46 |
| February 2026 | 60 | 56.67% | 3.633 | -41.67 |
| North + Electronics + February | 1 | 100.00% | 4.000 | -100.00 |

**Verification limitation:** Connection metadata and scenario calculations were checked. Actual mouse-driven slicer interaction cannot be run here. Open the QA workbook in desktop Excel and test the slicers/timeline against the benchmarks above. Therefore Step 3 is structurally checked, with live Excel interaction awaiting confirmation.

## Pending as requested

- Day 7 Step 4 — Business insights and recommendations.
- Day 7 Step 5 — README, screenshots, GitHub repository and portfolio packaging.

Neither Step 4 nor Step 5 has been started.
