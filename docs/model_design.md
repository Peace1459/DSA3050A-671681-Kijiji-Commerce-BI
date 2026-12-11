# Model design

## Tables
| Table | Type | Grain |
|---|---|---|
| FactSales | Fact | order line (36,073) |
| FactReturns | Fact | return (2,353) |
| FactTargets | Fact | store-month (288) |
| DimDate, DimStore, DimProduct, DimCustomer, DimChannel | Dimension | one row per key |

![Model view](../screenshots/model_view.png)

## Relationships (all one-to-many, single direction)
| One side | Many side | Active | Purpose |
|---|---|---|---|
| DimDate[Date] | FactSales[OrderDate] | Yes | Drives revenue |
| DimDate[Date] | FactReturns[OrderDate] | Yes | Return value on the sales timeline |
| DimDate[Date] | FactReturns[ReturnDate] | No | Return-event timing |
| DimDate[Date] | FactTargets[MonthStart] | Yes | Monthly targets |
| DimStore[StoreID] | FactSales, FactReturns, FactTargets | Yes | Store analysis |
| DimProduct[ProductID] | FactSales, FactReturns | Yes | Product analysis |
| DimCustomer[CustomerID] | FactSales, FactReturns | Yes | Customer analysis |
| DimChannel[SalesChannel] | FactSales, FactReturns | Yes | Channel filtering |

There are no fact-to-fact relationships and no bidirectional filters.

## Date handling
DimDate runs from 1 January 2024 to 31 January 2026, because returns continue into January 2026. It is marked as the date table, and MonthName is sorted by MonthNo. YearMonth sorts correctly as text.

## Grain and safety
- **Returns:** grouped to one row per LineID before merging into FactSales, so a line cannot be duplicated. The current data has at most one return per line.
- **Orders:** Completed Orders uses a distinct count of OrderID.
- **Targets:** kept in their own table at store-month grain and never merged into sales.

Proof: FactSales keeps 36,073 rows after the merges; Completed Orders is 11,564; the target total on report page 4 is KES 1,588,090,278, equal to the source file.
