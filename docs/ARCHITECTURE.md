# Architecture & Assumptions

## Flow

Source CSVs → Power Query (clean, standardise, stage) → Star-schema semantic model → DAX measures → Report pages → Row-level security

## Model

| Role | Table | Notes |
|---|---|---|
| Fact | `sales_raw` | One row per order line (50,000 rows) |
| Fact | `returns_raw` | Linked to sales by `SalesLineID` |
| Fact | `monthly_targets` | Monthly target by region |
| Dimension | `DimDate` | Year, Quarter, Month, Month Number, Year-Month |
| Dimension | `customers_raw` | De-duplicated; region, segment, tier |
| Dimension | `products_raw` | Category, subcategory, cost |
| Security | `region_security` | Email → Region mapping |
| Measures | `_Measures` | All DAX measures in one table |

All relationships are single-direction (dimension → fact) to keep filter behaviour predictable and fast. Technical keys are hidden from the report view.

## Design decisions

- **Measures over calculated columns.** Aggregations such as revenue, margin and return rate live in DAX so they respond to slicers and RLS. Only row-level derived values (e.g. line revenue) are computed in Power Query.
- **Dynamic RLS instead of static roles.** One role filters `region_security` on `[UserEmail] = USERPRINCIPALNAME()`. Adding or moving a manager is a data change, not a model change.
- **Separate staging and model queries** so raw sources stay untouched and cleaning logic is reusable.
- **Explicit handling of missing values.** Null account tiers become `Unassigned` instead of being dropped, so customer counts stay complete.

## Assumptions

- Revenue is **net of discount**; gross profit uses line-level `UnitCost`.
- A customer's region is the region on the de-duplicated customer record; targets are compared against revenue by that region.
- **Return rate** = units returned ÷ units sold.
- **Orders** are distinct `OrderID`; one order can contain several lines.
- Duplicate customers are identified by `CustomerID` after trimming `CustomerName`; the first record is kept.
- All data is synthetic, so patterns such as near-identical margin across channels reflect how it was generated, not a real business.

## Known limitations

- Static CSV sources: no incremental refresh or scheduled refresh configured.
- RLS was verified in Power BI Desktop (*View as*), not in the Power BI Service.
