# Ecommerce Financial Performance Analysis
### A financial analysis of 800,000+ ecommerce transactions covering revenue trends, market performance, product insights and customer segmentation (2010–2011)

---

## 🔍 Project Overview
This project analyses the financial performance of a UK-based ecommerce retailer using real transactional data. The analysis covers revenue trends, geographic market concentration, product performance and customer segmentation — delivering actionable insights through an interactive Excel dashboard.

**Headline Findings:**
- 23% of customers drive 80% of total revenue (Pareto principle confirmed)
- 83% of total revenue is concentrated in the UK market — a significant geographic dependency risk
- Revenue peaks consistently in Q4 (October–November) across both years, confirming strong seasonality
- REGENCY CAKESTAND 3 TIER is the highest revenue product at $286K — but does not appear in the top 20 by volume

---

## 📊 Dashboard
The Excel workbook consists of five tabs:
- **Revenue Trend** — Monthly revenue performance with MoM % change (2010–2011)
- **Country Analysis** — Revenue, transaction count and AOV by country
- **Product Performance** — Top 20 products by revenue vs top 20 by quantity sold
- **Customer Segmentation** — Pareto analysis of customer revenue contribution
- **Dashboard** — All key findings summarised in one executive view

---

## 🗂️ Dataset
| Detail | Info |
|---|---|
| Source | [UCI Machine Learning Repository — Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) |
| Records (raw) | 1,067,371 rows |
| Records (after cleaning) | 805,620 rows |
| Period | December 2009 – December 2011 |
| Countries | 37 |
| Unique Customers | 5,883 |

---

## 🛠️ Tools Used
- **Excel Power Query** — Data cleaning and transformation at scale
- **Excel Power Pivot** — Data modelling and relationship management
- **DAX** — Custom measures including MoM % Change, AOV, Revenue % of Total and cumulative customer segmentation
- **Excel PivotTables & Charts** — Analysis and visualisation
- **Excel Dashboard** — Executive summary view with KPI cards

---

## 🔧 Data Cleaning Decisions
All cleaning was performed in **Power Query** for full transparency and reproducibility:
- **Cancelled orders** removed — invoices beginning with "C" represent cancellations and were excluded
- **Negative quantities** removed — returns and adjustments excluded from revenue analysis
- **Null Customer IDs** removed — transactions without customer identifiers excluded from segmentation analysis
- **2009 data excluded from trend analysis** — dataset only contains December 2009 (one month), making year-over-year comparison misleading
- **December 2011 treated as partial** — dataset ends mid-December 2011, causing an artificial revenue drop in the final month

---

## 💡 Key Findings

### Revenue Trend
- Total revenue across the full period: **$17,743,429**
- Both 2010 and 2011 show identical seasonal patterns — flat summer, sharp Q4 spike
- November is consistently the peak month in both years
- Average Order Value: **$479.88**

### Country Analysis
- **United Kingdom generates 82.98% of total revenue** from 33,546 transactions
- **Netherlands has the highest AOV at $2,420** despite only 229 transactions — high value wholesale buyers
- **Top 10 countries represent 97% of total revenue** — extreme market concentration
- 37 countries represented but 27 contribute less than 1% of revenue each

### Product Performance
- **REGENCY CAKESTAND 3 TIER** — highest revenue product at $286,486
- **WORLD WAR 2 GLIDERS** — highest volume product at 109,169 units but low revenue — cheap high volume item
- **WHITE HANGING HEART T-LIGHT HOLDER** appears in both top 20 lists — star product combining high revenue and high volume
- Revenue top 20 and volume top 20 are largely different lists — pricing strategy insight

### Customer Segmentation
- **5,883 unique customers** across the dataset
- **Top 23% of customers (1,352) generate 80% of revenue** — Pareto principle confirmed
- Top single customer (ID 18102) accounts for 3.43% of total revenue alone
- Bottom 77% of customers contribute only 20% of revenue


