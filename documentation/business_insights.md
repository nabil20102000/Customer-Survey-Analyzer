# Project 03 — Customer Survey Analyzer
## Day 7, Step 4: Business Insights and Recommendations

**Dataset:** 400 customer survey responses  
**Period:** January–June 2026  
**Source:** `Clean_Data` in the Day 7 QA workbook  
**Analysis type:** Descriptive analysis; findings are associations and patterns, not proof of causation.

## 1. Executive summary

| KPI | Result |
|---|---:|
| Responses | 400 |
| Average overall rating | 3.785 / 5 |
| Customer Satisfaction (CSAT) | 66.00% |
| Net Promoter Score (NPS) | -26.75 |
| Feedback response rate | 89.50% |
| Written feedback | 358 |

The average rating and CSAT indicate a moderately positive experience for many respondents. However, NPS is negative: 188 respondents (47.0%) are detractors, compared with 81 promoters (20.25%) and 131 passives (32.75%). The business should focus not only on maintaining satisfaction but also on resolving recurring friction that prevents customers from recommending the service.

## 2. Key findings

### Finding 1 — Marketplace is the weakest purchasing channel

| Channel | Responses | CSAT | Average overall rating | NPS | Average delivery rating |
|---|---:|---:|---:|---:|---:|
| App | 156 | 76.28% | 3.994 | -13.46 | 3.853 |
| Website | 143 | 64.34% | 3.769 | -31.47 | 3.713 |
| Marketplace | 101 | 52.48% | 3.485 | -40.59 | 3.307 |

Marketplace CSAT is 23.80 percentage points below App CSAT. Marketplace also has the lowest average delivery rating (3.307) and the most negative NPS (-40.59).

**Recommendation:** Prioritize a marketplace service review. Examine delivery lead times, tracking accuracy, seller/fulfilment coordination, damaged or incorrect orders, refund handling and complaint resolution. Compare marketplace performance by seller and delivery partner before deciding which operational change to implement.

### Finding 2 — Electronics and Other have relatively weak satisfaction

| Product category | Responses | CSAT | Average overall rating | NPS |
|---|---:|---:|---:|---:|
| Beauty | 75 | 73.33% | 3.880 | -21.33 |
| Fashion | 92 | 69.57% | 3.891 | -19.57 |
| Home | 69 | 65.22% | 3.739 | -30.43 |
| Electronics | 96 | 63.54% | 3.677 | -29.17 |
| Other | 68 | 57.35% | 3.735 | -35.29 |

Electronics has the largest response volume (96) and a below-average CSAT of 63.54%. Other has the lowest CSAT (57.35%) and the most negative category NPS (-35.29%).

**Recommendation:** For Electronics, review product reliability, quality checks, warranty/return experience and the accuracy of product descriptions. For Other, first identify which products are included in the broad category; avoid treating it as one homogeneous product group.

### Finding 3 — West has the lowest regional CSAT, while North has the highest

| Region | Responses | CSAT | Average overall rating | NPS | Average delivery rating |
|---|---:|---:|---:|---:|---:|
| North | 69 | 71.01% | 3.797 | -36.23 | 3.478 |
| South | 84 | 69.05% | 3.726 | -32.14 | 3.488 |
| East | 67 | 68.66% | 3.851 | -19.40 | 3.612 |
| Central | 96 | 64.58% | 3.813 | -25.00 | 3.781 |
| West | 84 | 58.33% | 3.750 | -21.43 | 3.905 |

West has the lowest CSAT (58.33%), although its delivery rating is the highest (3.905). This indicates that delivery score alone does not explain the regional satisfaction gap. North has the highest CSAT but still has a strongly negative NPS (-36.23), so satisfaction and willingness to recommend should be monitored separately.

**Recommendation:** Investigate West's product, support, price/value and complaint-resolution experience. For North, examine why the high CSAT is not translating into stronger advocacy. Use region-by-category and region-by-channel cuts before assigning causes.

### Finding 4 — CSAT improved after February, but NPS stayed negative

| Month | Responses | CSAT | Average rating | NPS |
|---|---:|---:|---:|---:|
| Jan 2026 | 55 | 63.64% | 3.727 | -20.00 |
| Feb 2026 | 60 | 56.67% | 3.633 | -41.67 |
| Mar 2026 | 65 | 56.92% | 3.646 | -30.77 |
| Apr 2026 | 70 | 71.43% | 3.900 | -21.43 |
| May 2026 | 75 | 70.67% | 3.813 | -30.67 |
| Jun 2026 | 75 | 73.33% | 3.933 | -17.33 |

CSAT rose by 16.66 percentage points from February to June. June has the highest CSAT (73.33%) and the least negative NPS (-17.33), but NPS remained below zero in every month.

**Recommendation:** Review operational changes or campaigns introduced around April and test whether they are associated with improved satisfaction. Continue tracking both CSAT and NPS; do not assume that an increase in CSAT automatically means customers are becoming promoters.

### Finding 5 — Returning customers report better experiences than new customers

| Segment | Responses | CSAT | Average overall rating | NPS |
|---|---:|---:|---:|---:|
| New | 178 | 64.04% | 3.730 | -32.02 |
| Returning | 222 | 67.57% | 3.829 | -22.52 |

Returning customers have CSAT 3.53 percentage points higher and NPS 9.50 points better than new customers.

**Recommendation:** Improve the first-purchase journey with clear product information, transparent delivery estimates, simple checkout, proactive order updates and accessible post-purchase support. Measure first-to-second purchase conversion alongside new-customer CSAT.

### Finding 6 — Delivery delay is the largest specifically identified negative feedback category

| Feedback category | Responses | Share of all 400 responses |
|---|---:|---:|
| Positive Experience | 91 | 22.75% |
| Other | 65 | 16.25% |
| Delivery Delay | 55 | 13.75% |
| No Feedback | 42 | 10.50% |
| Customer Support | 34 | 8.50% |
| Packaging | 29 | 7.25% |
| Price/Value | 29 | 7.25% |
| Product Range | 22 | 5.50% |
| Website/App Usability | 22 | 5.50% |
| Product Quality | 11 | 2.75% |

There are 358 written comments. Among those comments, delivery delay represents 15.36% (55/358), while Customer Support represents 9.50% (34/358). Positive Experience is the largest single category.

**Recommendation:** Prioritize delivery reliability and support resolution. Track on-time delivery, delivery estimate accuracy, first-contact resolution, complaint closure time and repeat complaints. Review the 65 responses classified as Other to determine whether the tagging rules need more specific categories.

## 3. Recommended action plan

| Priority | Action | Suggested measure |
|---|---|---|
| 1 — High | Improve marketplace fulfilment and delivery visibility | Marketplace CSAT; on-time delivery; delivery rating |
| 2 — High | Investigate West regional experience | West CSAT; complaint rate; support rating |
| 3 — High | Improve Electronics quality and post-purchase support | Electronics CSAT; return/defect rate |
| 4 — Medium | Improve new-customer first-purchase journey | New-customer CSAT; first-to-second purchase rate |
| 5 — Medium | Improve complaint handling and delivery communication | First-contact resolution; average resolution time |
| 6 — Medium | Review “Other” feedback and refine classification | Share of comments in Other; classification coverage |
| 7 — Ongoing | Track advocacy as well as satisfaction | NPS and promoter/detractor shares |

## 4. Suggested management dashboard targets

These are proposed internal improvement targets, not externally validated industry benchmarks:

- Raise overall CSAT from 66.0% to at least 72%.
- Improve NPS from -26.75 to above -10.
- Raise Marketplace CSAT from 52.48% to at least 65%.
- Raise West CSAT from 58.33% to at least 65%.
- Reduce Delivery Delay feedback from 55 responses to below 40 in the next comparable 400-response period.
- Reduce the share of comments classified as Other from 16.25% through better tagging and clearer subcategories.

Targets should be reviewed after a new survey period and adjusted for sample size and changes in respondent mix.

## 5. Important interpretation and limitations

1. The dataset contains 400 survey responses over six months. Results describe this sample and should not automatically be generalized to the entire customer base.
2. The analysis is descriptive. It identifies differences and associations, not causal effects.
3. Segment sizes differ; comparisons should be interpreted alongside response counts.
4. The SupportRating field has 111 blanks. Its average (3.865) is calculated only from the 289 nonblank responses; blanks were not treated as zero.
5. Forty-two missing written comments are consistently classified as No Feedback. The written-feedback response rate is 358/400 = 89.5%.
6. The category Other contains 65 responses and is too broad for precise operational diagnosis without further review.
7. NPS is calculated as promoter percentage minus detractor percentage, equivalently the average of the stored -100/0/+100 NPS contribution.

## 6. Conclusion

The strongest opportunity is to improve the marketplace experience, particularly delivery reliability and customer support. Electronics and the West region also warrant targeted investigation. Although CSAT improved from its February low, NPS remained negative throughout the period, indicating that the business must do more than reduce dissatisfaction: it must create consistently positive experiences that customers are willing to recommend.

**Day 7 Step 4 status: Completed.**  
**Day 7 Step 5 (documentation and GitHub portfolio packaging): Pending.**
