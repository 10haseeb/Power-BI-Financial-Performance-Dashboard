# Data model and DAX

[Report overview](../README.md) · [Verification](verification.md)

Power Query imports six named tables from the Excel workbook. Actuals and Budget each contain 840 monthly postings across 24 month-ends. Each row represents one combination of month, account, department, product and region. Cases Sold appears only on sales rows.

## Relationships

Each lookup below filters both Actuals and Budget through active, single-direction, one-to-many relationships. The PBIX contains ten such relationships.

| Lookup column | Column in both fact tables | Purpose |
|---|---|---|
| Calendar[Date] | Month End | Monthly trends and prior-year comparisons |
| Accounts[Account ID] | Account ID | Income statement classification |
| Departments[Department ID] | Department ID | Responsibility for spending |
| Products[Product ID] | Product ID | Product sales and gross profit |
| Regions[Region ID] | Region ID | Customer destination |

Shared expenses use product `NA` and region `HQ`. Filtering to a specific product or province excludes those costs. Use gross profit for these comparisons and the unfiltered company total for net income.

## Calculated calendar

```dax
Calendar = ADDCOLUMNS(
    CALENDAR(DATE(2024, 1, 1), DATE(2025, 12, 31)),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Month Number", MONTH([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Year Month", FORMAT([Date], "YYYY-MM")
)
```

## Measures

These definitions come from the saved model, with spacing condensed. Each line is a separate measure. Costs carry negative signs in Excel. The cost measures reverse those signs for presentation, while net income sums all signed entries.

### Profitability

```dax
Revenue = CALCULATE(SUM(Actuals[Amount CAD]), Accounts[Reporting Group] = "Revenue")
COGS = -CALCULATE(SUM(Actuals[Amount CAD]), Accounts[Reporting Group] = "COGS")
Gross Profit = [Revenue] - [COGS]
Gross Profit Margin = DIVIDE([Gross Profit], [Revenue], 0)
Operating Expenses = -CALCULATE(SUM(Actuals[Amount CAD]), Accounts[Reporting Group] = "Operating expenses")
Operating Income = [Gross Profit] - [Operating Expenses]
Operating Margin = DIVIDE([Operating Income], [Revenue])
Net Income = SUM(Actuals[Amount CAD])
Net Profit Margin = DIVIDE([Net Income], [Revenue])
```

### Budget comparisons

```dax
Budget Revenue = CALCULATE(SUM(Budget[Amount CAD]), Accounts[Reporting Group] = "Revenue")
Revenue Variance = [Revenue] - [Budget Revenue]
Revenue Variance % = DIVIDE([Revenue Variance], [Budget Revenue])
Budget Net Income = SUM(Budget[Amount CAD])
Net Income Variance = [Net Income] - [Budget Net Income]
Budget Operating Expenses = -CALCULATE(SUM(Budget[Amount CAD]), Accounts[Reporting Group] = "Operating expenses")
```

### Year-over-year growth

```dax
Prior Year Revenue = CALCULATE([Revenue], SAMEPERIODLASTYEAR('Calendar'[Date]))
Revenue Growth % = DIVIDE([Revenue] - [Prior Year Revenue], [Prior Year Revenue])
Prior Year Net Income = CALCULATE([Net Income], SAMEPERIODLASTYEAR('Calendar'[Date]))
Net Income Growth % = DIVIDE([Net Income] - [Prior Year Net Income], [Prior Year Net Income])
```

Gross Profit Margin returns zero when revenue is zero. Other DIVIDE measures return blank for a zero or missing denominator. The calendar begins in 2024, so 2024 has no prior-year comparison.
