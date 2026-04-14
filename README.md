# Sales Performance Dashboard

> Identifying revenue drivers, regional gaps, and customer segment opportunities across 4 years of U.S. retail superstore data.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools Used](#tools-used)
- [Data Cleaning](#data-cleaning)
- [Dashboard Visuals](#dashboard-visuals)
- [Analysis & Key Insights](#analysis--key-insights)
- [Business Recommendations](#business-recommendations)
- [How to Use](#how-to-use)

---

## Project Overview

A fictional U.S. retail superstore has 4 years of transactional sales data but no centralized view of performance. This project builds a fully interactive Power BI dashboard to answer the question:

> *"Which products, regions, and customer segments are driving revenue?"*

**Secondary goals:**
- Detect seasonal sales trends to support inventory planning
- Identify underperforming sub-categories that drain profitability
- Surface segment-level behavioural differences to guide marketing strategy

---

## Business Problem

Leadership cannot easily answer:
- What is growing and what is declining?
- Which regions and customer segments should we prioritize?

This dashboard answers all of the above in a single, filterable view.

---

## Dataset

| Attribute | Detail |
|---|---|
| **Source** | [Kaggle — Superstore Sales Forecasting](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting) |
| **Rows** | 9,800 |
| **Columns** | 18 |
| **Period** | January 2015 – December 2018 |
| **Geography** | United States |

**Key columns:** `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Segment`, `Region`, `Category`, `Sub-Category`, `Product Name`, `Sales`

---

## Tools Used

| Tool | Purpose |
|---|---|
| **Microsoft Excel** | Initial data cleaning, formatting, and exploratory pivot analysis |
| **Power Query** | Data transformation, date table creation, and data modelling |
| **Power BI Desktop** | DAX measures, interactive dashboard, and visual storytelling |

---

## Data Cleaning

The following steps were performed in Excel and Power Query before building the data model:

- **Null check** — Scanned all columns for missing values; confirmed no nulls in key fields (`Sales`, `Order Date`, `Region`, `Category`)
- **Date formatting** — Standardised `Order Date` and `Ship Date` to a consistent short date format (`dd-mmm-yyyy`)
- **Currency formatting** — Formatted `Sales` as currency

---

## Dashboard Visuals

| Visual | Purpose |
|---|---|
| **KPI Cards** | Total Revenue, Total Orders, YoY Growth % |
| **Line Chart** | Monthly revenue trend across 2015–2018 |
| **Bar Chart** | Top sub-categories ranked by revenue |
| **Map Visual** | Sales concentration by U.S. state and region |
| **Donut Chart** | Revenue split by Customer Segment |
| **Bar Chart** | Average Order Value by Segment |
| **Slicers** | Year, Region, Category, Ship Mode — cross-filter all visuals |

### Dashboard Preview

![Sales Performance Dashboard](dash.png)

---

## Analysis & Key Insights

### KPI Summary

| Metric | Value | YoY Change |
|---|---|---|
| Total Revenue | $722.05K | +20.30% |
| Total Orders | 1,661 | +28.26% |
| Home Office Avg Order Value | $243 | Highest segment |
| Consumer Revenue Share | 50.76% | Largest segment |

> Orders grew faster than revenue (+28% vs +20%), meaning average transaction size is contracting — a trend that warrants monitoring.

---

### Revenue Trends — Seasonal Patterns

Revenue follows a consistent seasonal cycle across all four years:

- **February** is the weakest month — a candidate for targeted promotions
- Revenue plateaus from April through August before accelerating sharply in September
- **Q4 (October–December)** is the peak period, driven by holiday-season purchasing
- November and December consistently record the highest monthly revenue figures

---

### Top Sub-Categories by Revenue

Phones and Chairs dominate, each exceeding $320K. The top six sub-categories follow a Pareto distribution — accounting for a disproportionate share of total revenue.

| Rank | Sub-Category | Revenue |
|---|---|---|
| 1 | Phones | $327.78K |
| 2 | Chairs | $322.82K |
| 3 | Storage | $219.34K |
| 4 | Tables | $202.81K |
| 5 | Binders | $200.03K |
| 6 | Machines | $188.24K |

---

### Regional Performance

| Region | Revenue Rank | Notes |
|---|---|---|
| West | 1st | Highest revenue; concentrated in California |
| East | 2nd | Strong; New York and Pennsylvania dominant |
| Central | 3rd | Mid-tier revenue |
| South | 4th | Lowest revenue; comparatively stable margins |

---

### Customer Segment Analysis

| Segment | Revenue Share | Avg Order Value |
|---|---|---|
| Consumer | 50.76% | $225 (lowest) |
| Corporate | 30.44% | $233 |
| Home Office | 18.79% | $243 (highest) |

Consumer customers transact most frequently at lower order values. Corporate and Home Office customers transact less frequently but spend significantly more per order — two fundamentally different growth levers.

---

### Key Insights

**1. Q4 drives disproportionate revenue — the business is seasonally concentrated.**
November and December consistently peak across all four years. A structured promotional calendar aligned to this seasonal curve would directly impact annual revenue. February requires active demand stimulation through marketing and pricing strategies.

**2. Phones and Chairs are the twin revenue engines — and both are profitable.**
Phones ($327.78K) and Chairs ($322.82K) lead all sub-categories in revenue. Any supply disruption or pricing instability in these two sub-categories would have an outsized impact on overall business performance. These products should be prioritised for stock availability, competitive pricing, and promotional visibility.

**3. Consumer segment leads in volume; Corporate leads in order value — two distinct growth levers.**
The Consumer segment drives over 50% of revenue through transaction frequency. Corporate customers transact less often but spend approximately $18 more per order on average. This demands two distinct strategies: frequency optimisation for Consumer (loyalty programmes, repeat-purchase incentives) versus basket-size expansion for Corporate (account management, bundling, enterprise contracts).

---

## Business Recommendations

Based on the analysis, three priority actions are recommended:

1. **Protect the revenue engines** — Phones and Chairs are the two highest-revenue sub-categories. Prioritise stock availability, competitive pricing, and promotional visibility for these products at all times.

2. **Segment your marketing strategy** — Develop a Consumer retention programme (loyalty schemes, subscription models) separately from a Corporate growth programme (account management, volume pricing, enterprise contracts). These segments respond to fundamentally different value propositions.

3. **Build a Q4 demand plan** — Forecast inventory and staffing requirements for October–December based on the 4-year seasonal pattern. Launch promotional campaigns in September to capture early demand and avoid revenue left on the table during the peak period.

---

## How to Use

1. Download or clone this repository
2. Open `Sales Performance Dashboard.pbix` in **Power BI Desktop**
3. If prompted, update the data source path to point to `train.xlsx`
4. Use the slicers (Year, Region, Category, Ship Mode) to filter and explore the visuals interactively

---

*Dataset sourced from [Kaggle](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting).*
