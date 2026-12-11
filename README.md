# Procurement Spend ABC Dashboard (Power BI)

An interactive Power BI dashboard that classifies a product catalogue and its markets by spend using ABC (Pareto) analysis, so procurement teams can see where to focus sourcing effort.

*Completed as an assigned analysis task during my volunteer Supply Chain Analyst role at Community Dreams Foundation (Oct 2025 – Oct 2026).*

![Dashboard](dashboard.png)

## Business question

Which products and markets drive most of the spend, and therefore deserve the most procurement attention?

## Key findings

- Total spend is about £10.67M across 38 markets and 4,161 SKUs (Dec 2010 to Dec 2011).
- 837 SKUs (about 20% of the catalogue) account for 80% of spend. These are the Class A items for strategic sourcing and tight control.
- The United Kingdom is 84.6% of spend, a clear geographic concentration risk.
- 5 international markets (Netherlands, EIRE, Germany, France, Australia) are Class B and add a further 10.7%.

## What the dashboard contains

- Cards: total spend, Class A SKU count, UK share of spend
- Column chart: spend by country class (A / B / C)
- Pareto curve: cumulative spend by SKU rank
- Slicers: country and SKU class

## What I learned building it

- **Corrected classification with DAX.** The source sheet labelled the UK as Class B because its cumulative share crossed 80% on its own row. I added a calculated column that classifies on the share of spend *before* each country, which correctly makes the UK Class A.
- **Measures versus columns.** The UK share is a measure. I first got 252,000% when a country slicer was applied, because the numerator ignored the slicer and the denominator did not. Using `ALL()` in the denominator fixed it.
- **Check relationships.** Power BI auto-created a relationship between the two tables on the shared `Rank` column, so selecting a country wrongly filtered the product charts. I deleted it in Manage relationships.
- **Count vs distinct count.** 837 Class A rows contain only 817 distinct stock codes, because 20 codes appear twice with different descriptions.

## Data and limitations

- Source: UCI / Kaggle UK e-commerce retail transactions.
- Spend is Quantity x Unit Price, a revenue proxy. True procurement cost data was not available.
- The included workbook's Raw Data sheet is a 5,000-row sample. The ABC sheets are computed from the full dataset (397,884 cleaned rows).

## Files

- `procurement-spend-dashboard.pbix`: the dashboard (open in Power BI Desktop)
- `Data/Procurement_Spend_ABC_Analysis.xlsx`: the data it loads
- `dashboard.png`: screenshot
- `REPORT.md`: the written ABC analysis with procurement recommendations

## Tools

Power BI Desktop, DAX, Excel, Python (data preparation)
## Related projects

Part of my supply chain analytics portfolio: [vendor performance warehouse](https://github.com/DhanushRathnashekar/vendor-performance-warehouse) (SQL), [vendor performance dashboard](https://github.com/DhanushRathnashekar/vendor-performance-dashboard) (Power BI), [demand forecasting](https://github.com/DhanushRathnashekar/demand-forecasting) (Python).
