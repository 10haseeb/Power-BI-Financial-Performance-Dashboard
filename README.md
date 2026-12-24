# Financial performance dashboard | Power BI

**Sales grew 12.17% in 2025, yet net income fell 19.29%.** This report examines why Pierline Packaging Ltd., a fictional Canadian wholesaler, earned less on higher sales. All amounts are in CAD.

## Executive Overview

![Executive Overview showing headline results, monthly performance against budget and regional gross profit](screenshots/executive-overview.png)

## Financial Analysis

![Financial Analysis showing year-over-year growth, margins, budget variances and operating expenses](screenshots/financial-analysis.png)

## What changed?

| Annual results | 2024 | 2025 |
|---|---:|---:|
| Revenue | $4,819,510 | $5,405,838 |
| Gross margin | 32.80% | 29.29% |
| Operating income | $486,791 | $402,934 |
| Net income | $389,663 | $314,509 |
| Net margin | 8.09% | 5.82% |

- **Margin pressure.** Cost of goods sold rose 18.02%. An additional $586,328 in sales generated just $2,716 in additional gross profit.
- **Budget performance.** Revenue beat plan by $282,544, but net income missed by $121,617. Delivery and overtime accounted for nearly all of the $48,810 operating expense overrun.

## Explore the analysis

Power Query imports six Excel tables. A shared calendar and 19 DAX measures let managers filter by year, compare monthly results with budget and review gross profit by region.

[Excel dataset](data/Financial%20Data.xlsx) · [Data model and DAX](docs/model.md) · [Financial verification](docs/verification.md)

**The interactive Power BI file is available upon request.**
