# Methodology and Data Dictionary

## Dataset overview

- 400 synthetic customer survey responses.
- Observation period: January–June 2026.
- One row represents one survey response.
- `ResponseID` is the unique response identifier.
- Data are fictional and contain no real customer records.

## Data dictionary

| Field | Meaning | Type / allowed values | Missing-value handling |
|---|---|---|---|
| ResponseID | Unique survey response ID | Text, R001–R400 | Not allowed |
| ResponseDate | Date of survey response | Date, Jan–Jun 2026 | Not allowed |
| CustomerSegment | Customer type | New, Returning | Not allowed |
| Region | Customer region | North, South, East, West, Central | Not allowed |
| ProductCategory | Product group | Electronics, Fashion, Home, Beauty, Other | Not allowed |
| PurchaseChannel | Purchase route | Website, App, Marketplace | Not allowed |
| OverallRating | Overall experience rating | Integer 1–5 | Not allowed |
| ProductRating | Product rating | Integer 1–5 | Not allowed |
| DeliveryRating | Delivery rating | Integer 1–5 | Not allowed |
| SupportRating | Support rating | Integer 1–5 | Blank where no support interaction occurred |
| RecommendScore | Likelihood to recommend | Integer 0–10 | Not allowed |
| Feedback | Optional written comment | Text | Blank means no written comment |
| Month | Month bucket | First day of month, formatted `mmm yyyy` | Derived from ResponseDate |
| Satisfaction Status | Overall satisfaction band | Satisfied, Neutral, Dissatisfied | Derived |
| CSAT_Flag | Binary CSAT indicator | 1 if OverallRating ≥ 4, otherwise 0 | Derived |
| NPS_Category | Recommendation group | Promoter, Passive, Detractor | Derived |
| Promoter_Flag | Binary promoter indicator | 1 if RecommendScore ≥ 9, otherwise 0 | Derived |
| Detractor_Flag | Binary detractor indicator | 1 if RecommendScore ≤ 6, otherwise 0 | Derived |
| NPS_Contribution | Signed NPS contribution | +100, 0, -100 | Derived |
| FeedbackCategory | Single feedback category | Keyword-based category | `No Feedback` for blank comments |

## KPI definitions

### Customer Satisfaction (CSAT)

A response is counted as satisfied when `OverallRating` is 4 or 5.

```excel
=AVERAGE(tblCleanSurvey[CSAT_Flag])
```

Format as a percentage.

### Net Promoter Score (NPS)

- Promoters: RecommendScore 9–10.
- Passives: RecommendScore 7–8.
- Detractors: RecommendScore 0–6.

```text
NPS = (% Promoters - % Detractors) × 100
```

The workbook's `NPS_Contribution` uses +100 for promoters, 0 for passives and -100 for detractors. Its average is numerically equivalent to NPS.

### Average rating

```excel
=AVERAGE(tblCleanSurvey[OverallRating])
```

### Feedback response rate

```excel
=COUNTIF(tblCleanSurvey[Feedback],"?*")/COUNTA(tblCleanSurvey[ResponseID])
```

The denominator is all 400 responses. Category shares in the feedback analysis should state whether the denominator is all responses (400) or written comments only (358).

## Data preparation and validation

1. Source data are loaded to `Raw_Data`.
2. A Power Query reference is used to prepare `Clean_Data`.
3. Text values are trimmed and cleaned; data types are checked.
4. Duplicate and missing identifiers are checked.
5. Ratings, scores, dates and categorical fields are checked against permitted values.
6. Legitimate blank `SupportRating` values are preserved rather than replaced with zero.
7. Calculated columns are added to support consistent KPI and PivotTable calculations.

## Feedback classification

Feedback uses a keyword-to-category lookup table in `Feedback_Tags`. The formula searches the written comment for keywords and assigns the category of the first matching rule. Unmatched comments are assigned to `Other`; blank comments are assigned to `No Feedback`.

This is a deterministic rule-based classifier, not a trained AI model. If a comment contains keywords from multiple categories, rule order determines the assigned category. Classification quality should be reviewed manually, especially for `Other`.

## Analytical design

PivotTables summarize response counts and averages by:
- Region
- Product category
- Purchase channel
- Customer segment
- Month
- NPS category
- Feedback comment/category
- KPI summary

The Dashboard includes KPI cards, four charts, slicers and a response-date timeline. Slicer connections are configured to filter the shared PivotTable model.

## Interpretation cautions

- Findings describe this synthetic sample, not a real company's customer base.
- Descriptive differences do not establish causation.
- Group sizes differ; always consider response counts alongside percentages.
- `SupportRating` average is based only on nonblank support ratings.
- `Other` feedback is broad and may conceal multiple distinct issues.
