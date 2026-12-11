# DAX measure catalogue

## Gross Sales
```
Gross Sales = CALCULATE ( SUM ( FactSales[GrossSalesKES] ), KEEPFILTERS ( FactSales[OrderStatus] = "Completed" ) )
```
Purpose: Sales before discounts. Unit: KES. Rules: Completed orders only.

## Net Sales Before Returns
```
Net Sales Before Returns = CALCULATE ( SUM ( FactSales[NetBeforeReturnsKES] ), KEEPFILTERS ( FactSales[OrderStatus] = "Completed" ) )
```
Purpose: Sales after discounts. Unit: KES. Rules: Blank discount = 0.

## Discount Amount
```
Discount Amount = [Gross Sales] - [Net Sales Before Returns]
```
Purpose: Value given as discount. Unit: KES. Rules: Completed orders only.

## Returns Value
```
Returns Value = CALCULATE ( SUM ( FactSales[ReturnValueKES] ), KEEPFILTERS ( FactSales[OrderStatus] = "Completed" ) )
```
Purpose: Value of returned goods, on order date. Unit: KES. Rules: Shown positive, subtracted once.

## Net Revenue
```
Net Revenue = [Net Sales Before Returns] - [Returns Value]
```
Purpose: Primary revenue figure. Unit: KES. Rules: Shipping excluded.

## COGS
```
COGS = CALCULATE ( SUM ( FactSales[COGSKES] ), KEEPFILTERS ( FactSales[OrderStatus] = "Completed" ) )
```
Purpose: Cost of goods kept by customers. Unit: KES. Rules: (Quantity - returned) x unit cost.

## Gross Profit
```
Gross Profit = [Net Revenue] - [COGS]
```
Purpose: Profit before operating costs. Unit: KES.

## Gross Margin %
```
Gross Margin % = DIVIDE ( [Gross Profit], [Net Revenue] )
```
Purpose: Profitability ratio. Unit: %. Rules: Blank when revenue is zero.

## Completed Orders
```
Completed Orders = CALCULATE ( DISTINCTCOUNT ( FactSales[OrderID] ), KEEPFILTERS ( FactSales[OrderStatus] = "Completed" ) )
```
Purpose: Order count. Unit: Orders. Rules: Distinct OrderID, not lines.

## Average Order Value
```
Average Order Value = DIVIDE ( [Net Revenue], [Completed Orders] )
```
Purpose: Revenue per order. Unit: KES.

## Units Sold
```
Units Sold = CALCULATE ( SUM ( FactSales[Quantity] ), KEEPFILTERS ( FactSales[OrderStatus] = "Completed" ) )
```
Purpose: Units on completed orders. Unit: Units.

## Units Returned
```
Units Returned = CALCULATE ( SUM ( FactSales[ReturnedQty] ), KEEPFILTERS ( FactSales[OrderStatus] = "Completed" ) )
```
Purpose: Units returned. Unit: Units.

## Return Rate %
```
Return Rate % = DIVIDE ( [Units Returned], [Units Sold] )
```
Purpose: Share of merchandise returned. Unit: %. Rules: Unit based: measures volume of goods coming back, unaffected by price.

## Revenue Target
```
Revenue Target = IF (
    ISCROSSFILTERED ( DimProduct ) || ISCROSSFILTERED ( DimCustomer ) || ISCROSSFILTERED ( DimChannel ),
    BLANK (),
    SUM ( FactTargets[RevenueTargetKES] )
)
```
Purpose: Store-month target. Unit: KES. Rules: Blank under product, customer or channel filters.

## Target Attainment %
```
Target Attainment % = DIVIDE ( [Net Revenue], [Revenue Target] )
```
Purpose: Actual against target. Unit: %. Rules: Select whole months.

## Target Variance
```
Target Variance = IF ( NOT ISBLANK ( [Revenue Target] ), [Net Revenue] - [Revenue Target] )
```
Purpose: Gap to target. Unit: KES. Rules: Negative = shortfall.

## Returns Value by Reason
```
Returns Value by Reason = CALCULATE ( SUM ( FactReturns[ReturnValueKES] ), KEEPFILTERS ( FactReturns[OrderStatus] = "Completed" ) )
```
Purpose: Return value split by reason. Unit: KES. Rules: Order-date timeline.


