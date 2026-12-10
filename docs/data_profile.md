# Data profile
Synthetic teaching data for the fictional Kijiji Commerce. Order dates: 1 Jan 2024 to 31 Dec 2025. Currency: KES.
Profiled from the raw CSVs before cleaning.

| File | Rows | Cols | Grain | Primary key | Foreign keys |
|---|---|---|---|---|---|
| stores.csv | 12 | 4 | store | StoreID | |
| products.csv | 120 | 7 | product | ProductID | |
| customers.csv | 2,200 | 5 | customer | CustomerID | |
| orders.csv | 12,000 | 7 | order | OrderID | CustomerID, StoreID |
| order_lines.csv | 36,073 | 7 | order line | LineID | OrderID, ProductID |
| returns.csv | 2,353 | 5 | return | ReturnID | LineID |
| monthly_targets.csv | 288 | 4 | store-month | TargetID | StoreID |

## Columns and target types
| File | Columns (type) |
|---|---|
| stores | StoreID, StoreName, Region, StoreType (text) |
| products | ProductID, ProductName, Category, Subcategory, Brand (text); UnitCostKES, ListPriceKES (fixed decimal) |
| customers | CustomerID, CustomerSegment, County, AcquisitionChannel (text); JoinDate (date) |
| orders | OrderID, CustomerID, StoreID, SalesChannel, PaymentMethod, OrderStatus (text); OrderDate (date) |
| order_lines | LineID, OrderID, ProductID (text); Quantity (whole); UnitPriceKES, ShippingKES (fixed decimal); DiscountPct (decimal) |
| returns | ReturnID, LineID, ReturnReason (text); ReturnDate (date); ReturnQty (whole) |
| monthly_targets | TargetID, StoreID (text); MonthStart (date); RevenueTargetKES (fixed decimal) |

## Nulls, duplicates, integrity
- Blank values: only order_lines.DiscountPct (539).
- Duplicate rows or primary keys: none.
- Orphan foreign keys: none. Orders without lines: none.

## Anomalies
- OrderDate has two formats: 11,708 ISO and 292 slash-separated.
- SalesChannel has 226 values with extra spaces and lower case.
- Category has 3 values with extra spaces and lower case.
- 740 orders are dated before the customer's JoinDate.
- Return dates run to 29 Jan 2026, beyond the order period.
- Order statuses: 11,564 Completed, 436 Cancelled.
