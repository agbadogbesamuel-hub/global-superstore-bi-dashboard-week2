# Global Superstore — Executive BI Dashboard

**AnalystLab Africa Consulting | Data Analytics Internship Program — Week 2**

## 📌 Project Overview

This project delivers an interactive Power BI executive dashboard for a national/global retail company, using the [Global Superstore Dataset](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset) from Kaggle (51,290 orders, 2011–2014).

As a Junior Business Intelligence Analyst at AnalystLab Africa Consulting, the objective was to transform raw sales data into a professional, decision-ready dashboard that enables senior management to monitor sales performance, profitability, customer behavior, and regional performance — and to translate dashboard findings into actionable business recommendations.

## ❓ Business Questions Answered

1. What is the overall sales performance of the company?
2. Which regions generate the highest sales and profit?
3. Which customer segments contribute the most revenue?
4. Which product categories perform best?
5. Which products are the most profitable?
6. What trends can be observed over time?
7. What recommendations should management implement to improve business performance?

## 🗂️ Repository Structure

```
├── Global Superstore — Executive Sales Dashboard.pdf.pbix  # Power BI project file (data model, measures, report pages)
├── Global Superstore — Executive Sales Dashboard.pdf  # Static export of the dashboard (both pages)
├── BI_Overview_Report.pdf               # Business Intelligence Overview Report (Part 1)
├── Executive_Summary_Report.pdf         # Full executive summary: KPIs, insights, risks, recommendations
└── README.md
```

## 🔍 Methodology

1. **Data Preparation (Power Query)** — imported the CSV, corrected regional locale settings on `Sales`, `Discount`, `Profit`, and `Shipping Cost` (decimal parsing fix), validated data types (`Order Date`/`Ship Date` as Date, financial fields as Decimal Number), and checked for missing values and duplicates across 51,290 records.
2. **Data Modeling (DAX)** — built a dedicated Measures table with 5 core KPIs: `Total Sales`, `Total Profit`, `Total Orders` (DISTINCTCOUNT), `Average Sales`, and `Profit Margin`.
3. **Dashboard Development** — designed a 2-page report (*Executive Overview* and *Products & Profitability*) with 5 KPI cards, 8 visualizations (map, bar charts, column charts, line chart, donut chart, matrix), and synchronized slicers (Order Date, Market) for cross-page interactive filtering.
4. **Insight Generation** — translated dashboard patterns into five business insights, three business risks, and three business opportunities.
5. **Recommendations** — delivered six actionable, prioritized recommendations for management, each grounded in dashboard evidence.

## 📊 Key Findings

| Metric | Value |
|---|---|
| Total Sales | **12,642,501.91 €** |
| Total Profit | **1,467,457.29 €** |
| Total Orders | **25,035** |
| Average Sales per Order | **504.99 €** |
| Overall Profit Margin | **11.61%** |
| Top region — Sales & Profit | **Central** (2.82M€ sales · 311K€ profit) |
| Top segment | **Consumer** (~51% of total sales) |
| Only loss-making sub-category | **Tables** (-8.46% margin, -64,083.39 € on 757K€ sales) |
| Most profitable sub-category (margin) | **Labels** (20.45% margin) |
| Sales growth Q1 → Q4 | **2.0M€ → 4.3M€** (strong seasonality) |

**Top insight:** Profitability is highly concentrated — one region (Central), one segment (Consumer), and a handful of sub-categories drive most of the value, while a single sub-category (Tables) actively destroys margin despite significant sales volume.

## ✅ Recommendations (Summary)

1. Urgently audit the profitability of the Tables sub-category.
2. Reinforce commercial investment in the Central region and study its replicability.
3. Develop targeted campaigns for high-margin, low-volume sub-categories (Labels, Paper, Accessories).
4. Plan proactively for Q4 seasonality (inventory, logistics, staffing).
5. Rebalance the segment mix toward Corporate and Home Office.
6. Implement a quarterly margin-by-sub-category monitoring routine using this dashboard.

Full details, dashboard screenshots, and interpretation are available in `Executive_Summary_Report.pdf` and `BI_Overview_Report.pdf`.

## 🛠️ Tools & Techniques

- Microsoft Power BI Desktop
- Power Query (data cleaning & transformation)
- DAX (custom measures)
- Interactive dashboard design: KPI cards, map, bar/column/line/donut charts, matrix with row-level detail, synchronized slicers

## ▶️ How to Open

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (Windows).
2. Open `Global Superstore — Executive Sales Dashboard.pdf.pbix`.
3. If prompted, refresh the data source connection to your local copy of the [Global Superstore Dataset](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset).

## 👤 Author

Josfrid AGBADOGBE, Data Analytics Intern, AnalystLab Africa Consulting
*Week 2 — Business Intelligence & Interactive Dashboard Development*
