# Nykaa Customer Retention Analysis

An end-to-end Power BI project that analyzes Nykaa's customer acquisition and retention performance. The report combines customer, order, product, and marketing-channel data to identify repeat-purchase patterns and support a more effective Q4/Q1 marketing budget allocation.

## Dashboard

![Nykaa Customer Retention Dashboard](assets/Nykaa_Dashboard.png)

The interactive Power BI dashboard presents revenue, acquisition, repeat-purchase, and cost KPIs, along with retention views by acquisition channel, welcome offer, city tier, category, and order type.

## Key Findings

- **2,000** customers were acquired during the campaign period.
- **603** acquired customers became repeat buyers.
- **30.15%** of acquired customers made a repeat purchase, below the **40%** retention target.
- **₹2.18 million** in revenue was recorded across 3,028 orders.
- The reported marketing spend across the channel table is **₹597,450**.
- Blended customer acquisition cost is approximately **₹298.73**.
- Referral, organic, influencer, and paid advertising channels show materially different retention outcomes.
- Welcome-offer depth and product category are associated with meaningful differences in repeat behavior.

## Dashboard Preview

| KPI area | Analysis |
| --- | --- |
| Revenue | Net revenue after discounts |
| Customers | Number of newly acquired customers |
| Repeat customers | Customers with at least one repeat order |
| Repeat rate | Repeat customers divided by acquired customers |
| CAC | Marketing spend divided by acquired customers |

## Data Model

![Nykaa Power BI Data Model](assets/Nykaa_Data_Model.png)

The model uses a fact-and-dimension structure:

```text
Channels (1) ──── (M) Customers (1) ──── (M) Orders (M) ──── (1) Products
```

| Table | Relationship key | Cardinality |
| --- | --- | --- |
| Channels to Customers | Acquisition Channel | 1:M |
| Customers to Orders | Customer ID | 1:M |
| Products to Orders | Product ID | 1:M |

The relationships filter from the dimension tables to the Orders fact table.

## Project Structure

```text
Nykaa-Customer-Retention-Analysis/
├── README.md
├── assets/
│   ├── Nykaa_Dashboard.png
│   └── Nykaa_Data_Model.png
├── dashboard/
│   └── Nykaa_Customer_Retention.pbix
└── data/
    ├── Channels.csv
    ├── Customers.csv
    ├── Orders.csv
    └── Products.csv
```

## Dataset

| File | Records | Purpose |
| --- | ---: | --- |
| `Channels.csv` | 4 | Marketing channel, channel type, spend, and spend description |
| `Customers.csv` | 2,000 | Customer profile, acquisition channel, city, tier, age group, and welcome offer |
| `Orders.csv` | 3,028 | Order date, customer, product, quantity, discount, and order type |
| `Products.csv` | 29 | Product name, brand, category, and MRP |

The source CSV files use UTF-8 BOM encoding and contain no folder-dependent transformation scripts.

## Analytical Questions

1. Which acquisition channels produce the highest repeat-purchase rates?
2. How does welcome-offer depth affect customer retention?
3. Which city tiers and customer segments are most likely to repurchase?
4. How do Skincare, Haircare, Makeup, Fragrance, and Bath & Body categories differ in repeat behavior?
5. Where should marketing spend be shifted to improve return on acquisition?

## Power Query and Modeling

The source tables were profiled and cleaned in Power Query:

- Validated column quality, distribution, and profile results.
- Standardized text and removed inconsistent whitespace.
- Confirmed customer and product IDs as lookup keys.
- Converted monetary and numeric fields to appropriate data types.
- Converted date fields to date types.
- Converted discount percentages to percentage values.
- Established one-to-many relationships with single-direction filtering.
- Kept transaction-level calculations in DAX rather than duplicating them as unnecessary calculated columns.

## Core DAX Measures

```dax
Net Revenue =
SUMX (
    Orders,
    Orders[Quantity] *
    ( RELATED ( Products[MRP (₹)] ) *
      ( 1 - Orders[Discount %] / 100 ) )
)
```

```dax
Acquired Customers =
DISTINCTCOUNT ( Customers[Customer ID] )
```

```dax
Repeat Customers =
CALCULATE (
    DISTINCTCOUNT ( Orders[Customer ID] ),
    Orders[Order Type] = "Repeat Order"
)
```

```dax
Repeat Rate =
DIVIDE ( [Repeat Customers], [Acquired Customers], 0 )
```

```dax
Customer Acquisition Cost =
DIVIDE (
    SUM ( Channels[Spend Jun-Aug (₹)] ),
    [Acquired Customers],
    0
)
```

## Recommendations

- **Prioritize high-retention channels:** Compare incremental referral, organic, and influencer spend against repeat-purchase and acquisition-cost performance before reallocating paid-budget.
- **Reassess deep welcome discounts:** Measure the margin retained after discount and repeat-order contribution, rather than optimizing only for first-order acquisition.
- **Improve post-purchase journeys:** Build replenishment and cross-sell workflows for repeat-oriented categories, especially Skincare and Haircare.
- **Validate paid-channel efficiency:** Track channel-level CAC together with repeat rate and first-to-repeat purchase time so low-repeat channels are not rewarded solely for lead volume.
- **Use holdouts:** Test budget changes through controlled cohorts before making permanent reallocations.

## How to Open the Report

1. Install Microsoft Power BI Desktop.
2. Clone or download this repository.
3. Open `dashboard/Nykaa_Customer_Retention.pbix`.
4. If Power BI reports missing source files, use **Transform data > Data source settings**.
5. Point the CSV sources to the local `data/` folder.
6. Select **Close & Apply** to refresh the model.

## Validation Notes

- The dashboard image and data-model image are included in `assets/`.
- The repository contains no additional raw, cleaned, PDF, or DAX subfolders; the structure above reflects the actual workspace.
- The **603** repeat-customer KPI and **30.15%** repeat rate are consistent with 603 repeat buyers out of 2,000 acquired customers.
- The channel table totals **₹597,450**, slightly less than a rounded **₹600,000** spend mentioned in the original project narrative.
- Verify threshold and CAC interpretations in Power BI, as the underlying source data and report visuals should remain the primary source of truth.

## Tools

- Microsoft Power BI
- Power Query
- DAX
- CSV
