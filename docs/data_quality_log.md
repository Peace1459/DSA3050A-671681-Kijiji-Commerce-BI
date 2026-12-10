# Data quality log
| # | Issue (field) | Detection evidence | Power Query steps | Records affected | Post-cleaning validation |
|---|---|---|---|---|---|
| 1 | Mixed date formats (orders.OrderDate) | Two text patterns. 174 slash dates have first part > 12 and none have second part > 12, so day/month/year | FlaggedDateFormat, ParsedMixedDates | 292 (108 would be ambiguous on their own) | 0 null/error dates; range 2024-01-01 to 2025-12-31 |
| 2 | Blank discount (DiscountPct) | Column quality shows empty values | FlaggedBlankDiscount, ReplacedBlankDiscount | 539 lines (530 on completed orders) | 0 blanks; business rule 9 |
| 3 | Irregular text (SalesChannel) | 8 distinct values instead of 4 | StandardisedChannel | 226 orders | 4 distinct, no UNMAPPED |
| 4 | Irregular text (Category) | 7 distinct values instead of 4 | StandardisedCategory | 3 products | 4 distinct |
| 5 | CSV fields arrive as text | Type icons at PromotedHeaders | Typed* steps | All rows | 0 conversion errors |
| 6 | Order before customer JoinDate | Comparison of OrderDate and JoinDate | FlaggedOrderBeforeJoin | 740 orders | **Unresolved.** Flagged and retained |
| 7 | Returns after order period (ReturnDate) | Max date 2026-01-29 | None (valid events) | 66 returns | Calendar must cover January 2026 |

## Checked, no problem found
Duplicate keys, orphan foreign keys, non-positive quantities, returned quantity above sold quantity, returns before the order date, returns on cancelled orders. No line has more than one return; returns are still grouped by LineID as a safeguard.

No rows were deleted and raw datasets were not changed.

