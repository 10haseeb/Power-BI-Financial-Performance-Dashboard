# Financial reconciliation

[Report overview](../README.md) · [Model and DAX](model.md)

The figures below come from the [Excel source](../data/Financial%20Data.xlsx). They are expected company totals for a single year with all other filters cleared. Amounts are in CAD. Expenses are shown as positive costs. Variance equals actual less budget.

| Measure | 2024 | 2025 |
|---|---:|---:|
| Revenue | 4,819,510.11 | 5,405,838.29 |
| COGS | 3,238,651.43 | 3,822,263.88 |
| Gross profit | 1,580,858.68 | 1,583,574.41 |
| Gross profit margin | 32.80% | 29.29% |
| Operating expenses | 1,094,067.33 | 1,180,640.01 |
| Operating income | 486,791.35 | 402,934.40 |
| Interest | 28,364.47 | 32,923.41 |
| Income tax | 68,764.03 | 55,501.65 |
| Net income | 389,662.85 | 314,509.34 |
| Net profit margin | 8.09% | 5.82% |
| Budget revenue | 4,769,506.06 | 5,123,294.05 |
| Budget operating expenses | 1,092,317.71 | 1,131,829.73 |
| Budget net income | 377,199.30 | 436,126.80 |
| Revenue variance | +50,004.05 | +282,544.24 |
| Revenue variance % | +1.05% | +5.51% |
| Net income variance | +12,463.55 | −121,617.46 |
| Revenue growth | N/A | +12.17% |
| Net income growth | N/A | −19.29% |

## Independent checks completed

- Matched 840 unique posting keys in each table across 24 month-ends. All account, department, product and region IDs matched unique lookup entries.
- Grouped signed amounts by year and reporting group. Revenue less COGS, operating expenses, interest and income tax agreed with the signed total to the cent for both years and both scenarios.
- Inspected the saved report pages, visual field assignments, calendar, relationships and DAX expressions. These checks do not establish that the imported data matches the latest workbook or that Power BI renders the expected values.

## Manual checks and scope

The report author selected 2024 and 2025 with the year filter, checked each year's headline figures and refreshed the report on one computer. The eight 2025 cards visible in the screenshots agree with the benchmarks after rounding.

The refreshed report references the same Excel data included here. All 19 DAX expressions and 10 active relationships remained unchanged after refresh.

Cross-filtering, individual monthly chart values and refresh on another computer were outside the scope of these checks.
