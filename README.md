# 📈 Sales Performance Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=for-the-badge&logo=powerbi)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📌 Project Overview

This is my second Power BI project — a **Sales Performance Dashboard** focused on deepening skills in data cleaning, advanced analytical techniques, and interactive dashboard design.

Where the first project established foundations, this project pushed further into **uncovering trends, patterns, and actionable insights** from sales data — and presenting them in a form that non-technical decision-makers can use immediately.

---

## 🛠️ Tools & Techniques Used

| Tool / Feature | Purpose |
|---|---|
| Power BI Desktop | Dashboard development |
| Power Query | Data cleaning, shaping, and transformation |
| DAX Measures | Advanced KPIs and calculated metrics |
| Interactive Slicers | User-driven filtering by period, region, category |
| Drill-through | From summary to detail in one click |
| Trend Analysis Visuals | Line charts with moving averages |
| Comparative Analysis | Period-over-period performance visuals |

---

## 🔢 How the Project Was Built

### Step 1 — Data Cleaning with Power Query
Applied systematic cleaning steps:
- Removed blank rows and duplicate entries
- Standardized inconsistent product category and region labels
- Converted date fields and ensured time intelligence compatibility
- Created conditional columns for sales banding (Low / Medium / High)
- Unpivoted wide-format monthly data into a clean long format for analysis

### Step 2 — Advanced Data Analysis
Went beyond surface-level totals to identify:
- **Sales trends** — growth or decline patterns over time
- **Regional performance gaps** — which regions are consistently underperforming
- **Product category analysis** — contribution percentage per category
- **Top and bottom performers** — ranked product and salesperson views

### Step 3 — DAX Measure Development
Built a library of reusable measures:
- `Total Sales`, `Total Profit`, `Profit Margin %`
- `Sales Growth % (MoM)`, `Sales Growth % (YoY)`
- `Running Total Sales` — cumulative performance tracking
- `Rank by Sales` — dynamic ranking using `RANKX`
- `Sales vs Target Variance` — performance against goal

### Step 4 — Dashboard Construction
Designed for clarity and usability:
- KPI cards for instant high-level reading
- Area/line charts for trend visualization
- Clustered bar charts for regional and category comparison
- Matrix visual for salesperson performance table
- Slicers for time period, region, and product category filtering
- Drill-through pages for detailed record-level views

---

## 📊 What the Dashboard Tells Decision-Makers

| Business Question | Dashboard Answer |
|---|---|
| Is sales growing or declining? | Trend line with MoM growth % |
| Which region is falling behind target? | Regional variance chart |
| Who are the top-performing salespeople? | Ranked matrix visual |
| What is our profit margin by category? | Category margin breakdown |
| How does this quarter compare to last? | YoY comparison visual |
| Where should we focus sales efforts? | Underperforming segment filter |

---

## 💼 Real-World Applications

The skills and structure in this dashboard apply directly to:

- **Terminal revenue tracking** — container handling charges by vessel, period, and service type
- **Freight forwarding sales management** — lane-by-lane revenue performance and client growth
- **Port commercial department reporting** — berth utilization revenue and cargo mix analysis
- **Shipping agency performance dashboards** — vessel call revenue and trend reporting
- **Logistics sales teams** — account manager performance, pipeline conversion tracking

---

## 📈 Decision-Making Value

This dashboard supports:
- **Sales strategy alignment** — data confirms or challenges gut-feel decisions about which markets to prioritize
- **Underperformer identification** — regions or products dragging down overall performance become visible
- **Bonus and incentive planning** — ranked salesperson data supports fair, data-backed reward decisions
- **Quarterly business reviews** — ready-to-present visuals remove hours of manual report building
- **Target-setting for next period** — trend data informs realistic yet ambitious goal setting

---

## 🔍 What Could Be Improved

- **Target/budget data integration** — add a targets table to show actual vs. plan gap clearly
- **Customer segmentation** — group customers by revenue tier for account prioritization
- **Cohort analysis** — track how different customer groups perform over time
- **Anomaly detection** — flag unusual spikes or drops automatically using Power BI AI features
- **Automated refresh** — connect to a live database instead of static file for real-time updates
- **Tooltip pages** — add rich hover-over detail pages for each visual

---

## 🎓 What I Learned

- How to use Power Query for more than basic cleaning — reshaping data structure entirely
- Writing RANKX and running total DAX functions — measures that require context awareness
- The value of drill-through in making a dashboard genuinely interactive, not just visual
- How comparative analysis (MoM, YoY) is what transforms a report into decision support
- Dashboard design iteration — first versions rarely work; usability requires revision

---

<img width="997" height="867" alt="image" src="https://github.com/user-attachments/assets/81487017-d0e9-412b-b9e5-bd8e95e98033" />
