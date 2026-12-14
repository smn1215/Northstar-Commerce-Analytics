# Northstar Commerce Analytics

An end-to-end Power BI project: six raw CSVs → Power Query cleaning → star-schema model → DAX measures → a four-page executive report with dynamic row-level security.

> **All data in this repository is synthetic.** Northstar Commerce is a fictional omnichannel retailer (Online, Retail and Partner channels, five regions, Jan 2025 – Jun 2026).

![Executive Overview](images/01-executive-overview.png)

## The business problem

Leadership at Northstar receives separate spreadsheets from Sales, Finance and Operations, so KPI definitions drift and month-end reporting is slow. The goal was one governed model and one report that answers:

1. Are sales and gross profit growing, and how do they compare with target?
2. Which regions, channels, segments and products drive growth or margin erosion?
3. What is the return rate, and which products and reasons drive it?
4. Who are the new vs returning customers, and which segments are most valuable?
5. Can regional managers see only their own region while executives see everything?

## Headline results

| Metric | Value |
|---|---|
| Net sales | **$59.72M** |
| Gross profit | **$21.32M** (35.70% margin) |
| Sales target | $58.82M → **101.5% achievement** |
| Orders / customers | 22,120 / 2,500 |
| Average order value | $2,699.74 |
| Return rate | 3.30% of units sold (~$1.98M returned value) |

Every figure above is reproduced independently from the raw CSVs. See [`docs/KPI_VALIDATION.md`](docs/KPI_VALIDATION.md).

## What the data says

- **West is the only region below target** (92.0%). The other four land between 102.9% and 105.1%.
- **Margin is flat across channels and regions (~35.7%)**, so margin differences come from the product mix instead. Office (40.3%) and Home (38.4%) are the strongest categories; Accessories (31.5%) and Electronics (33.1%) are the weakest.
- **Two high-volume products run at ~13% margin** (Product 075 and Product 010, each with more than $300K of sales) against a company average of 35.7%. These are the first candidates for a pricing or cost review.
- **Online drives 55% of net sales**, Retail 30%, Partner 15%.
- **Consumer is the largest segment** at 36.5% of net sales.
- **"Not Needed" is the top return reason** (938 of 3,523 returns, 26.6%), ahead of Quality Issue (805) and Damaged (670).

## Report pages

| Page | Purpose |
|---|---|
| **Executive Overview** | KPI cards, revenue vs target trend, revenue by channel and by region |
| **Sales & Customer** | Segment and channel analysis, new vs returning customers, drill-through to customer detail |
| **Product & Returns** | Units sold, return rate, return reasons, category revenue, product table |
| **Regional Performance** | Revenue vs target and achievement by region |
| **Customer Detail** (hidden) | Drill-through target showing one customer's orders |

![Sales & Customer](images/02-sales-customer.png)
![Product & Returns](images/03-product-returns.png)
![Regional Performance](images/04-regional-performance.png)

## Data preparation (Power Query)

Raw files were deliberately messy. Cleaning rules applied:

| Issue found | Fix |
|---|---|
| 20 duplicate customer rows (2,520 rows for 2,500 customers) | De-duplicated on `CustomerID` after trimming `CustomerName` |
| 54 null `AccountTier` values | Replaced with `Unassigned` |
| Inconsistent region casing (e.g. `south`, `EAST`) in ~200 rows | Trimmed and proper-cased |
| Segment variants `Small Business` (35) and `Mid Market` (39) | Mapped to `SMB` and `Mid-Market` |
| Lower-case return reasons (150 rows) | Standardised casing so reasons aggregate correctly |
| Target `Month` stored as text (`YYYY-MM`) | Parsed to a first-of-month date |

Without the segment and reason fixes, segment and return-reason charts would silently split one category into two.

## Data model

Star schema with single-direction relationships:

- **Facts:** `sales_raw`, `returns_raw`, `monthly_targets`
- **Dimensions:** `DimDate`, `customers_raw` (customer, region, segment, tier), `products_raw`
- **Security bridge:** `region_security`
- **Measures table:** `_Measures`

![Data model](images/05-data-model.png)

## Security

Dynamic row-level security: the `region_security` table maps a user's email to a region, and a role filters it with `[UserEmail] = USERPRINCIPALNAME()`. Verified with *View as role* for `north_manager@example.com`, which shows North only.

![RLS test](images/06-rls-north-manager.png)

Dynamic RLS was chosen over static roles so that adding or moving a manager is a data change, not a model change.

## Key measures

```dax
Total Revenue       = SUM ( sales_raw[Revenue] )
Target Achievement % = DIVIDE ( [Total Revenue], [Sales Target] )
Return Rate %       = DIVIDE ( [Total Units Returned], [Total Units Sold] )
```

Revenue is net of discount (`Quantity × UnitPrice × (1 − DiscountPct)`); gross profit is net revenue minus `Quantity × UnitCost`.

## Repository structure

```
├── README.md
├── Northstar_Commerce_Analytics.pbix
├── data/                  # synthetic source CSVs (6 files)
├── images/                # report screenshots
└── docs/
    ├── ARCHITECTURE.md    # model design, assumptions, decisions
    └── KPI_VALIDATION.md  # Power BI totals vs independent calculation
```

## Opening the report

1. Clone the repo and open `Northstar_Commerce_Analytics.pbix` in Power BI Desktop.
2. If prompted, point the source queries at the `data/` folder (Home → Transform data → Data source settings).

## Tools

Power BI Desktop · Power Query (M) · DAX · Python (pandas) for independent KPI validation
