# Retail Sales & Profitability Analysis (Excel)

An end-to-end Excel analytics project: data cleaning, formula-driven analysis, an interactive dashboard and a what-if model that quantifies how much profit a retailer can recover.

> **Data note:** the dataset is **simulated** to mimic real retail behaviour: festive-season peaks, category margins, discount and return patterns. The workbook works unchanged with a real order extract that has the same columns.

![Dashboard](dashboard.png)

## Business problem
An omnichannel retailer (website, mobile app, marketplace) sells six product categories across five regions. Revenue spikes every festive season, but management suspects heavy discounting and product returns are eroding profit. **Goal: find where profit leaks and estimate what fixing it is worth.**

## Dataset
| Item | Value |
|---|---|
| Period | Jan to Dec 2025 |
| Raw records | 2,080 (50 duplicates, 30 missing regions, 40 inconsistent region labels) |
| Clean orders | 2,000 from 459 customers |
| Dimensions | 5 regions, 6 categories, 3 channels, 3 customer segments |
| Net revenue / profit | ₹1.63 Cr / ₹19.2 lakh (11.8% margin) |

Data dictionary: [clean_orders.csv](clean_orders.csv)

## Source fields [clean_orders.csv](clean_orders.csv)
| Field | Description |
|---|---|
| Order ID | Unique order reference |
| Order Date | Order date (2025) |
| Customer ID | Unique customer reference |
| Customer Segment | Consumer, Small Business or Corporate |
| Region | North, South, East, West or Central |
| Category | Electronics, Home & Kitchen, Fashion, Beauty, Sports, Grocery |
| Channel | Website, Mobile App or Marketplace |
| Quantity | Units ordered |
| Unit Price / Unit Cost | Per-unit selling price and cost (₹) |
| Discount % | Discount given on list price |
| Returned? | Yes if the order was returned |
| Delivery Days | Days from order to delivery |

[raw_orders.csv](raw_orders.csv) has the same fields before cleaning (duplicates, blank regions, inconsistent region text).

## Calculated fields (in the workbook)
| Field | Formula |
|---|---|
| Gross Sales | Quantity × Unit Price × (1 − Discount) |
| Net Revenue | Gross Sales, or 0 if the order was returned |
| Profit | Gross Sales − Quantity × Unit Cost; returned orders lose 8% of Gross Sales (return handling, editable) |
| Discount Band / Delivery Band | Grouping fields for the analysis tables |
| Loss-Making Order | 1 when Profit is negative |


## Key findings
| # | Finding |
|---|---|
| 1 | Orders discounted **25-30% run at a -5.5% margin** (35% are loss-making) versus 22.8% for undiscounted orders. |
| 2 | **Central region** earns a 5.1% margin versus 12.6% elsewhere. It has the slowest delivery (5.8 days), a 14.7% return rate and 25% of orders at 25-30% discount. |
| 3 | **Slow delivery drives returns:** 6+ day deliveries have a 14.1% return rate versus 8.9% for 1-3 days. |
| 4 | **Electronics** is 65% of revenue but earns only a 3.5% margin. Beauty (45%) and Fashion (39%) are far more profitable. |
| 5 | **Q4 (Oct-Dec)** brings 36% of annual revenue; November is the peak month. |
| 6 | The **top 20% of customers** generate 72% of revenue; 30% of customers bought only once. |

## Recommendations and projected impact
All assumptions are editable (blue cells on the `Scenarios` sheet) and the results recalculate.

| Lever | Assumption | Projected profit uplift |
|---|---|---|
| Cap discounts at 20% | 10% of affected orders are lost anyway | **+10.3%** (₹1.99 lakh) |
| Cut returns | 20% fewer returns via delivery SLA and better product info | **+3.3%** (₹0.64 lakh) |
| Win back one-time customers | 15% place one more order | **+1.0%** (₹0.20 lakh) |
| **Combined** | | **+14.7%** (₹2.83 lakh) |

These are modelled estimates, not realised results. The `Scenarios` sheet also has a sensitivity grid (discount cap vs share of orders lost).

## Workbook guide [Retail_Sales_Profitability_Analysis.xlsx](Retail_Sales_Profitability_Analysis.xlsx)
| Sheet | Contents |
|---|---|
| Summary | Problem, method, findings, recommendations, resume bullets |
| Dashboard | 6 KPI cards, 6 charts, Region and Category dropdown filters |
| Analysis | Tables by region, category, discount band, delivery time, channel, segment, month; margin heatmap; region diagnostics; customer segmentation |
| Scenarios | Editable assumptions, 3 improvement levers, sensitivity grid |
| Customers | Customer-level revenue, profit and type (one-time, occasional, loyal) |
| Data | Cleaned orders plus calculated fields |
| Raw_Data | Original extract with duplicate, missing and format flags |
| Cleaning_Log | Cleaning steps, reconciliation check, data dictionary |

## Excel skills demonstrated
`SUMIFS` `COUNTIFS` `AVERAGEIFS` `SUMPRODUCT` `INDEX/MATCH` `IF/IFERROR` `TEXT` `TRIM/PROPER/EXACT` · data validation (dropdown filters) · conditional formatting · charts and KPI cards · what-if and sensitivity analysis · data cleaning and reconciliation. The workbook holds about 28,700 formulas and no hardcoded results.

## How to use it
1. Download `Retail_Sales_Profitability_Analysis.xlsx` and open it in Microsoft Excel.
2. Go to the **Dashboard** sheet and use the **Region** and **Category** dropdowns; the KPI cards and monthly chart update.
3. Go to the **Scenarios** sheet and change the blue assumption cells (discount cap, return reduction, win-back rate); every result recalculates.
4. Follow the logic on the **Data** sheet (calculated columns N to V) and the **Analysis** sheet (SUMIFS / COUNTIFS tables).
5. `data/` holds the same orders as CSV files if you want to load them into another tool.

## Repository structure
```
├── Retail_Sales_Profitability_Analysis.xlsx
├── data/            raw_orders.csv, clean_orders.csv
├── images/          dashboard.png
└── README.md
```

## Limitations
- Simulated data: patterns reflect the assumptions used to generate it, not a real company.
- Scenario levers are estimated independently and added; overlap between them is small but not modelled.
- Return handling cost (8% of sale value) and volume-loss rates are assumptions, not observed values.
