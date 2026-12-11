# Kijiji Commerce Management Report (DSA 3050A)

Kijiji Commerce is a **fictional** Kenyan omnichannel retailer. All data is synthetic. This Power BI solution reports sales, profit, returns and targets for 2024-2025, treating returns and cancelled orders consistently.

## Tools
Power BI Desktop, Power Query, DAX, Git and GitHub.

## Data (`data/raw/`)
orders.csv (12,000), order_lines.csv (36,073), products.csv (120), customers.csv (2,200), stores.csv (12), returns.csv (2,353), monthly_targets.csv (288), DATA_DICTIONARY_AND_RULES.txt.

## Open and refresh
1. Clone the repository.
2. Open `powerbi/Kijiji_Commerce_Management_Report.pbix` in Power BI Desktop.
3. Home > Transform data > Manage Parameters: set `DataFolder` to your full `data\raw\` path, ending with a backslash.
4. Close & Apply, then Refresh.

## Model
```mermaid
graph TD
  DimDate --> FactSales & FactReturns & FactTargets
  DimStore --> FactSales & FactReturns & FactTargets
  DimProduct --> FactSales & FactReturns
  DimCustomer --> FactSales & FactReturns
  DimChannel --> FactSales & FactReturns
```
See `docs/model_design.md`.

## Metrics
Only Completed orders count. Net Revenue = discounted sales - return value (shipping excluded). COGS = (quantity - returned) x unit cost. Gross Profit = Net Revenue - COGS. Return Rate = returned units / sold units. Full DAX is in `docs/dax_measures.md`.

## Report pages
1. Executive Overview. 2. Sales and Customers. 3. Returns and Profitability. 4. Targets and Decisions. A Store Detail page is also included.

## Main findings
Net revenue KES 820.37M; gross margin 27.94%; return rate 4.71%; target attainment 51.66%. See `docs/executive_summary.pdf`.

## Limitations
- 740 orders are dated before the customer's join date; they are flagged and retained.
- Targets cannot be split by product, customer or channel.
- Gross profit excludes shipping and operating costs.
- Observed patterns do not prove causes.

## Authorship and AI disclosure
Individual coursework. I used Claude (an AI assistant by Anthropic) for step-by-step guide on how to connect the project to github, Power Query and DAX code, and drafts of the documentation. I built the report in Power BI Desktop and I am responsible for the results
