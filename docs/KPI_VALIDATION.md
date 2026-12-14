# KPI Validation

Power BI totals were compared with an independent calculation in Python (pandas) directly from the raw CSVs in `/data`.

## Headline KPIs

| Metric | Definition | Power BI | Independent (raw CSV) | Status |
|---|---|---|---|---|
| Gross sales | Σ Quantity × UnitPrice | n/a | $65,240,739.77 | Reference |
| Discount amount | Σ Gross × DiscountPct | n/a | $5,522,441.28 | Reference |
| **Net sales (Total Revenue)** | Gross − Discount | $59.72M | **$59,718,298.49** | ✅ Match |
| COGS | Σ Quantity × UnitCost | $38.40M | $38,396,365.74 | ✅ Match |
| **Gross profit** | Net sales − COGS | $21.32M | **$21,321,932.75** | ✅ Match |
| **Gross margin %** | Gross profit ÷ Net sales | 35.70% | 35.70% | ✅ Match |
| **Orders** | Distinct `OrderID` | 22K | **22,120** | ✅ Match |
| Order lines | Rows in `sales_raw` | n/a | 50,000 | Reference |
| Customers with orders | Distinct `CustomerID` in sales | n/a | 2,500 | Reference |
| Average order value | Net sales ÷ Orders | $2.70K | $2,699.74 | ✅ Match |
| Units sold | Σ Quantity | 150K | 149,864 | ✅ Match |
| **Sales target** | Σ `monthly_targets[SalesTarget]` | $58.82M | **$58,817,908.72** | ✅ Match |
| **Target achievement %** | Net sales ÷ Target | 101.53% | 101.53% | ✅ Match |
| Return rate % | Units returned ÷ Units sold | 3.30% | 3.30% (4,951 ÷ 149,864) | ✅ Match |
| Return value | Σ ReturnQty × net unit price | n/a | $1,977,192.10 (3.31% of net sales) | Reference |

## Regional check (customer region)

| Region | Net sales | Target | Achievement |
|---|---|---|---|
| North | $11,724,366 | $11,159,052 | 105.1% |
| East | $13,329,718 | $12,801,637 | 104.1% |
| Central | $10,962,732 | $10,515,790 | 104.2% |
| South | $12,315,001 | $11,968,371 | 102.9% |
| West | $11,386,482 | $12,373,059 | 92.0% |
| **Total** | **$59,718,298** | **$58,817,909** | **101.5%** |

The North row also matches the figures shown in the row-level-security test (view as `north_manager@example.com`).

## Data quality checks

| Check | Result |
|---|---|
| Duplicate sales lines | 0 |
| Null values in `sales_raw` | 0 |
| Returns that don't match a sales line | 0 |
| Customer rows vs unique customers | 2,520 rows → 2,500 unique (20 duplicates removed) |
| Null `AccountTier` | 54 → `Unassigned` |
| Target months covered | 18 (2025-01 to 2026-06), matching the sales date range |

## Method

Net sales = `Quantity × UnitPrice × (1 − DiscountPct)` per line, summed. Orders are counted as distinct `OrderID`, not rows. Return rate uses returned units over units sold. Region is taken from the de-duplicated, standardised customer table.
