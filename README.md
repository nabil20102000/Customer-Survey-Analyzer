# Customer Survey Analyzer — Excel Dashboard

An end-to-end Excel analytics project that transforms **400 synthetic e-commerce customer survey responses** into a refreshable customer-experience analysis and interactive dashboard.

The project examines customer satisfaction, recommendation behaviour, product and regional performance, purchase channels, customer segments, monthly trends and written feedback.

> **Data disclaimer:** All records are synthetic and created for learning and portfolio demonstration. They do not represent real customers, transactions, or a real company.

![Static dashboard portfolio preview](screenshots/dashboard_portfolio_preview.png)

## Project at a glance

| Item | Details |
|---|---|
| Project | Customer Survey Analyzer |
| Dataset | 400 synthetic survey responses |
| Period | January–June 2026 |
| Main tool | Microsoft Excel |
| Data preparation | Power Query |
| Analysis | Excel formulas, PivotTables and PivotCharts |
| Interactivity | Slicers and timeline |
| Deliverables | Excel dashboard, QA report, business insights and documentation |

## Business questions

1. How satisfied are customers overall?
2. How likely are customers to recommend the business?
3. Which regions and product categories perform better or worse?
4. Does customer experience differ by purchase channel?
5. Are new and returning customers reporting different experiences?
6. How does satisfaction change month by month?
7. What recurring themes appear in written feedback?

## Workbook contents

The final workbook is `Customer_Survey_Analyzer_Final.xlsx`.

| Worksheet | Purpose |
|---|---|
| `README` | Workbook landing sheet |
| `Raw_Data` | Imported source survey records |
| `Clean_Data` | Validated analysis table (`tblCleanSurvey`) with calculated fields |
| `Lookup_Lists` | Standardized values used for lookup and validation lists |
| `Feedback_Tags` | Feedback category definitions and keyword mapping rules |
| `Analysis` | KPI calculations, QA checks and eight analytical PivotTables |
| `Dashboard ` | Interactive executive dashboard; the worksheet name contains a trailing space |

### Dashboard components

- KPI cards: total responses, CSAT, NPS and average rating.
- Monthly CSAT trend.
- Regional customer satisfaction.
- Most frequent written comments.
- NPS distribution.
- Four slicers and a response-date timeline.

Use the slicers and timeline in desktop Excel to explore the dashboard. The PNG in `screenshots/` is a static portfolio preview; it is not interactive.

## Key KPIs and definitions

| KPI | Definition |
|---|---|
| Total responses | Count of unique survey response IDs |
| Average overall rating | Arithmetic mean of `OverallRating` (1–5) |
| CSAT | Share of responses with `OverallRating` ≥ 4 |
| NPS | Percentage of Promoters minus percentage of Detractors |
| Promoter | Recommend score 9–10 |
| Passive | Recommend score 7–8 |
| Detractor | Recommend score 0–6 |
| Feedback response rate | Responses containing a written feedback comment divided by all responses |

`SupportRating` blanks are retained when no support interaction was recorded; they are not converted to zero. Missing written comments are categorized as `No Feedback`.

## Headline results

| Metric | Result |
|---|---:|
| Responses | 400 |
| Average overall rating | 3.785 / 5 |
| CSAT | 66.00% |
| NPS | -26.75 |
| Promoters | 81 (20.25%) |
| Passives | 131 (32.75%) |
| Detractors | 188 (47.00%) |
| Written feedback | 358 |
| Feedback response rate | 89.50% |

## Selected business findings

- **Purchase channel:** App CSAT is 76.28%; Website is 64.34%; Marketplace is 52.48%. Marketplace also has the weakest average delivery rating.
- **Product category:** Beauty has the highest CSAT (73.33%) while Other has the lowest (57.35%). Electronics has the largest response count (96) and CSAT of 63.54%.
- **Region:** North has the highest CSAT (71.01%); West has the lowest (58.33%).
- **Customer segment:** Returning customers have CSAT of 67.57%, compared with 64.04% for new customers.
- **Trend:** CSAT rose from 56.67% in February to 73.33% in June, while NPS remained negative in every month.
- **Written feedback:** Delivery Delay is the largest specifically identified negative feedback category (55 comments).

For full tables, recommendations and limitations, see [`documentation/business_insights.md`](documentation/business_insights.md).

## Methodology

1. Generate a synthetic survey dataset of 400 records covering six months.
2. Import survey records into Excel using Power Query.
3. Create a cleaned reference query and load it into `tblCleanSurvey`.
4. Validate IDs, data types, missing values and allowed categories.
5. Engineer month, satisfaction, CSAT and NPS fields.
6. Build KPI calculations and PivotTables.
7. Classify written feedback using keyword rules; unmatched comments are assigned to `Other`.
8. Build an interactive dashboard with PivotCharts, slicers and a timeline.
9. Reconcile KPIs and category counts against the cleaned records and perform dashboard QA.

Feedback classification is a transparent, single-label, keyword-based method. It is not machine-learning sentiment analysis. It assigns the first matching keyword category; comments with no matching rule are categorized as `Other`.

See [`documentation/methodology_and_data_dictionary.md`](documentation/methodology_and_data_dictionary.md) for field definitions and detailed calculations.

## Repository structure

```text
Customer_Survey_Analyzer_Portfolio/
├── Customer_Survey_Analyzer_Final.xlsx
├── README.md
├── .gitignore
├── documentation/
│   ├── methodology_and_data_dictionary.md
│   ├── quality_assurance.md
│   └── business_insights.md
└── screenshots/
    ├── dashboard_portfolio_preview.png
    ├── monthly_csat_trend.png
    ├── regional_csat.png
    ├── channel_csat.png
    └── feedback_categories.png
```

## How to use

1. Download `Customer_Survey_Analyzer_Final.xlsx`.
2. Open it in Microsoft Excel desktop.
3. Navigate to the `Dashboard ` worksheet.
4. Use the slicers and response-date timeline to filter the analysis.
5. Use the `Analysis` worksheet to inspect the PivotTables and supporting calculations.
6. Review the documentation folder for QA evidence and business recommendations.

**Compatibility:** Microsoft Excel desktop is recommended for full PivotTable, slicer, timeline and Power Query functionality. Other spreadsheet applications may not preserve all Excel-specific interactive features.

## GitHub upload instructions

1. Sign in to GitHub and select **New repository**.
2. Name it `customer-survey-analyzer-excel`.
3. Add a short description: `Interactive Excel dashboard for synthetic e-commerce customer survey analysis.`
4. Choose Public if you want recruiters to view it.
5. Create the repository.
6. Upload the contents of this project folder, preserving the `documentation/` and `screenshots/` folders.
7. Commit the files with a message such as `Add completed customer survey analytics project`.

If using Git locally:

```bash
git init
git add .
git commit -m "Add customer survey analyzer portfolio project"
git branch -M main
git remote add origin https://github.com/<your-username>/customer-survey-analyzer-excel.git
git push -u origin main
```

Replace `<your-username>` with your GitHub username.

## Limitations

- The dataset is synthetic and relatively small (400 responses).
- Results are descriptive and do not establish causality.
- Group comparisons can be affected by different response counts.
- The `Other` feedback category is broad and may benefit from further rule refinement.
- Support-rating averages exclude blank responses.
- The dashboard preview image is static; use the Excel workbook for interactive filtering.

## Project status

- Days 1–6: Completed.
- Day 7, Steps 1–4: Completed.
- Day 7, Step 5: Documentation and portfolio package prepared. GitHub publication remains a user action.

---
Created as an Excel analytics portfolio project. All survey data are synthetic.
