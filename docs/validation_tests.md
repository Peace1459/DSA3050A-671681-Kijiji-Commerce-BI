------------------------------------------------------------------------

editor_options: markdown: wrap: sentence ---

# Validation tests

Expected values were calculated from the raw CSVs.

## 1. Completed order O000001

Filter: FactSales[OrderID] = O000001. Net line values: 30,271.74; 15,378.41; 14,758.912; 57,247.155. Calculation: the four values sum to 117,656.22. No returns. COGS 84,868.00. Gross profit = 117,656.22 - 84,868.00 = 32,788.22. Expected: Net Revenue 117,656.22; Gross Profit 32,788.22.

PBIX result:

![](images/clipboard-790428136.png)

Status: Pass

## 2. Cancelled order O000030

Filter: FactSales[OrderID] = O000030. Lines (quantity x price x discount factor): 1 x 12,087.37 x 1.00; 4 x 1,252.08 x 0.80; 4 x 754.28 x 1.00. Calculation: raw total 19,111.15, excluded because the order is cancelled. Expected: Net Revenue blank. PBIX result:

![](images/clipboard-4083333215.png)

Status:Pass

## 3. Return R00001 (line O000011-L2)

Filter: FactSales[LineID] = O000011-L2. Quantity 1. Calculation: net sales 4 x 18,064.06 x 0.85 = 61,417.80. Return 1 x 18,064.06 x 0.85 = 15,354.45. Net revenue = 46,063.35. COGS 3 x 12,867 = 38,601. Expected: Returns Value 15,354.45; Net Revenue 46,063.35; COGS 38,601.

PBIX result:

![](images/clipboard-2590173343.png)

Status: Pass

## 4. Store S01 (Nairobi Hub 1), January 2024

Filters: StoreID = S01, Year 2024, Month Jan. Source: target 8,145,028; 49 completed orders; gross 4,173,637.28; net before returns 3,871,499.28; returns 198,245.20. Calculation: 3,871,499.28 - 198,245.20 = 3,673,254.08. Attainment = 3,673,254.08 / 8,145,028 = 45.10%. Expected: Net Revenue 3,673,254.08; Revenue Target 8,145,028; Attainment 45.10%.

PBIX result:

![](images/clipboard-1534984036.png)

Status: Pass
