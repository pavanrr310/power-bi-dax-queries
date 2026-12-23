# DAX Queries — Power BI Report

This repository contains a Power BI report (`dax quaries.pbix`) focused on sales, revenue, profitability, product brands, retailers, geography, and time-based performance metrics.

## Report contents

The inspected report has one page (`Page 1`) with a table visual listing 26 measures:

- **Sales and profitability:** Total Revenue, Total Profit, Total Expenses, Total Units Sold, Profit Margin %, Average Price per Unit, Average Revenue per Unit Sold
- **Brands and retailers:** Best Selling Brand, Most Profitable Brand, Best Performing Retailer, Distinct Retailer, Brand Revenue Rank, Retailer Revenue Rank
- **Revenue mix and geography:** Revenue % of Total by Brand, Revenue % of Total by Region, Revenue % of Total Retailer, Total State by Revenue, Distinct States Sold In, Top 3 States Flag
- **Time-based metrics:** Revenue MTD, Revenue QTD, Revenue Previous Month, Revenue Previous Year, MoM Growth %
- **Checks:** Zero-Revenue Row Count, Revenue Formula Check

Some names above are normalized for readability; the report metadata contains the original labels, including `reveenue % of total by brand` and `calender` (the calendar table name).

## Open the report

1. Download or clone this repository.
2. Open `dax quaries.pbix` in Microsoft Power BI Desktop.
3. Refresh the data if prompted and review the report and its model measures.

## Notes and limitations

- This README is based on the PBIX report metadata. It describes the measures surfaced by the report; it does not claim to verify their DAX expressions, source data, relationships, or numeric results.
- The PBIX semantic model is stored in a compressed binary format, so the exact DAX formulas were not available in the extracted report definition.
- No source-data files or screenshots are included separately; they may be embedded in the PBIX.
