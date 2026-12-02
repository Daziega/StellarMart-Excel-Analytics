# ⭐ StellarMart E-Commerce Analytics

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)
![Domain](https://img.shields.io/badge/Domain-Retail%20%7C%20E--Commerce-2563EB?style=flat)
![Records](https://img.shields.io/badge/Dataset-5%2C000%20Transactions-lightgrey?style=flat)
![Revenue](https://img.shields.io/badge/Revenue%20Analyzed-%2413.3M-gold?style=flat)
![Period](https://img.shields.io/badge/Period-2023--2024-lightgrey?style=flat)

> **A full end-to-end Excel analytics project** — from raw, messy data to three interactive dashboards with pivot tables, slicers, and actionable business insights for a mid-sized retail chain.

![Executive dashboard](screenshots/01_executive_dashboard.png)

**Key results**

**Growth:** Revenue grew 4.0% YoY to $6.79M, with East (+21.7%) offsetting declines in West and South, which hold 51% of revenue.

**Categories:** Clothing led growth (+15.3%) while Groceries fell 5.6%, prompting a basket-size and subscription recommendation.

**Build:** Excel with Power Query, six PivotTables, slicers and a dual-axis YoY combo chart.

---

## 📋 Table of Contents

- [Business Context](#-business-context)
- [The Problem](#-the-problem)
- [Workbook Structure](#-workbook-structure)
- [Dataset Profile](#-dataset-profile)
- [Key Findings](#-key-findings)
- [Dashboard Previews](#-dashboard-previews)
- [Strategic Recommendations](#-strategic-recommendations)
- [Tools & Techniques](#-tools--techniques)
- [How to Use](#-how-to-use)
- [Project Process](#-project-process)
- [Repository Structure](#-repository-structure)

---

## 🏢 Business Context

**StellarMart** is a mid-sized retail chain selling across five product categories — **Electronics, Clothing, Home Appliances, Books, and Groceries** — through four geographic regions: **North, South, East, and West**.

With growing competition and shifting customer preferences, StellarMart leadership commissioned a two-year data analytics engagement to identify where to invest, what to fix, and how to grow.

---

## ❗ The Problem

Three core challenges drove this project:

| # | Challenge | Business Impact |
|---|---|---|
| 1 | **Unequal category performance** — some categories growing, others declining with no diagnostic view | Misallocated marketing and inventory spend |
| 2 | **Invisible seasonal patterns** — leadership suspected peaks and troughs but had no structured visibility | Poor inventory planning and staffing |
| 3 | **Regional blind spots** — no framework to prioritize investment or diagnose underperformance | Budget wasted on declining regions |

---

## 📂 Workbook Structure

The final workbook (`StellarMart_Analysis_Final.xlsx`) contains **8 sheets**, each with a specific purpose:

| Sheet | Purpose |
|---|---|
| `Home` | Navigation hub with links to all three dashboards |
| `Cleaned_Data1` | Source data after cleaning — 5,000 rows, includes `Month-Year` and `Quarter to Year` columns |
| `Working_Data` | Analysis-ready data with 5 helper columns: `Year`, `Month_num`, `Month_Name`, `Season`, `Quarter` |
| `Pivot_Tables` | All 6 pivot tables powering the dashboards — Revenue by Month, by Category, by Region, by Quarter, Region×Category cross-tab, Top 10 Products |
| `Dashboard_Exec` | Executive Summary — KPI cards, monthly trend, category donut, regional bar |
| `Dashboard_Category` | Category Deep Dive — combo chart, heatmap, top 10 products |
| `Dashboard_Regional` | Regional Intelligence — KPI cards per region, stacked bar, scatter plot, YoY growth |
| `Sheet12` | Helper data tables for combo chart (Category YoY) and scatter plot (Region Revenue vs Orders) |

---

## 📦 Dataset Profile

| Property | Value |
|---|---|
| Source File | `StellarMart_Raw_Dataset_Cleaned.xlsx` |
| Total Transactions | 5,000 |
| Date Range | 1 Jan 2023 – 30 Dec 2024 |
| Categories | 5 (Books, Clothing, Electronics, Groceries, Home Appliances) |
| Unique Products | 25 SKUs |
| Regions | 4 (North, South, East, West) |
| Total Revenue Analyzed | **$13,317,556** |
| Data Quality Issues Fixed | 46 inconsistent category labels corrected |

---

## 🔑 Key Findings

### 1 — Sales Trends
| Metric | Finding |
|---|---|
| Overall YoY Growth | **+4.0%** ($6.53M → $6.79M) |
| Peak Quarter | **Q2** at $3.44M — *Q4 holiday spike does NOT exist in this data* |
| Weakest Quarter | Q1 at $3.15M |
| Strongest Single Month | November 2024 at **$668K** (+38% vs Nov 2023) |
| Weakest Single Month | February (consistent both years) |

### 2 — Category Performance
| Category | 2023 Revenue | 2024 Revenue | YoY Growth |
|---|---|---|---|
| Books | $1,333,918 | $1,399,774 | **+4.9%** |
| Clothing | $1,228,123 | $1,416,337 | **+15.3%** ⭐ |
| Electronics | $1,289,836 | $1,333,510 | **+3.4%** |
| Groceries | $1,376,198 | $1,298,955 | **−5.6%** ⚠️ |
| Home Appliances | $1,300,381 | $1,340,523 | **+3.1%** |

> **Surprise:** All five categories sit within a narrow 19.7%–20.5% revenue share — an unusually balanced portfolio.

### 3 — Regional Performance
| Region | 2023 Revenue | 2024 Revenue | YoY Growth | Share |
|---|---|---|---|---|
| East | $1,517,784 | $1,847,184 | **+21.7%** ⭐ | 25.3% |
| North | $1,573,230 | $1,585,520 | **+0.8%** | 23.7% |
| South | $1,728,113 | $1,664,053 | **−3.7%** ⚠️ | 25.5% |
| West | $1,709,331 | $1,692,342 | **−1.0%** ⚠️ | 25.5% |

> **Key insight:** Top 2 regions (West + South) = **51% of revenue** but are both declining. East grew at **5× the company average** — something structural changed there in 2024.

### 4 — Top 10 Products
| Rank | Product | Revenue |
|---|---|---|
| 1 | Jacket | $751,065 |
| 2 | Fiction | $736,276 |
| 3 | Microwave | $712,591 |
| 4 | Eggs | $699,444 |
| 5 | Refrigerator | $688,864 |
| 6 | Non-Fiction | $688,212 |
| 7 | Laptop | $686,784 |
| 8 | Biographies | $648,680 |
| 9 | Smartphone | $641,373 |
| 10 | Milk | $638,675 |

---

## 📊 Dashboard Previews

### Executive Summary Dashboard
![Executive Dashboard](screenshots/01_executive_dashboard.png)

### Category Deep Dive Dashboard
![Category Dashboard](screenshots/02_category_dashboard.png)

### Regional Intelligence Dashboard
![Regional Dashboard](screenshots/03_regional_dashboard.png)

---

## 📌 Strategic Recommendations

| Priority | Area | Recommendation | Expected Impact |
|---|---|---|---|
| 🔴 High | Groceries −5.6% | Introduce basket-size promotions and subscription/recurring order mechanics | Halt decline → +3% within 2 quarters |
| 🔴 High | East +21.7% | Audit what drove East's growth and replicate the playbook in North | Add $200K+ to North within 12 months |
| 🟡 Medium | South −3.7% | Root cause investigation: pricing, logistics, or competitor pressure? | Halt decline within 2 quarters |
| 🟡 Medium | Clothing +15.3% | Expand SKU range and cross-sell to high-AOV Clothing buyers | Sustain 10%+ growth |
| 🟢 Low | Q1 trough | Pre-position January clearance + loyalty campaigns to soften February dip | Reduce seasonal gap by 8% |

---

## 🛠️ Tools & Techniques

| Feature | Used For |
|---|---|
| Power Query / Data Cleaning | Standardizing 46 inconsistent category labels |
| Named Table (`StellarMart_Data`) | Dynamic pivot table source |
| PivotTables (×6) | Monthly trend, category performance, regional revenue, quarterly, cross-tab, top products |
| PivotCharts | Trend line, stacked bar, bar charts |
| Slicers & Timeline | Interactive filtering across all 6 pivots simultaneously |
| Conditional Formatting | Heatmap (monthly × category) |
| Combo Chart (Dual Axis) | Category revenue + YoY growth % overlay |
| Scatter Chart | Revenue vs Order Volume by region |
| SUMIF / COUNTIF / GETPIVOTDATA | KPI card formulas |
| Helper Columns | Year, Month_Num, Month_Name, Season, Quarter |

---

## 🚀 How to Use

1. **Download** `data/StellarMart_Analysis_Final.xlsx`
2. **Open** in Microsoft Excel 2016 or later
3. **Start** on the `Home` sheet — click a navigation button to go to any dashboard
4. **Filter** using the **Slicers** (Year · Region · Category) — all charts update simultaneously
5. **Explore** the `Pivot_Tables` sheet to see the raw aggregations behind each chart
6. **Read** `docs/insights_and_recommendations.md` for the full business findings

---

## 🔄 Project Process

This project followed a structured 8-phase approach:

```
Phase 1 → Data Audit          Understand structure, protect raw data
Phase 2 → Data Cleaning        Fix 46 category label errors, standardize formats
Phase 3 → Helper Columns       Add Year, Month, Quarter, Season columns
Phase 4 → Pivot Tables         Build 6 pivots covering all business questions
Phase 5 → Slicers              Connect all 3 slicers to all 6 pivots
Phase 6 → Dashboard Exec       KPIs, trend line, donut chart, regional bar
Phase 7 → Dashboard Category   Combo chart, heatmap, top 10 products
Phase 8 → Dashboard Regional   Stacked bar, YoY bar, scatter plot, KPI cards
```

Full methodology: [`docs/approach.md`](docs/approach.md)

---

## 📁 Repository Structure

```
StellarMart-Excel-Analytics/
│
├── README.md                              ← You are here
│
├── data/
│   ├── StellarMart_Raw_Dataset_Cleaned.xlsx   ← Original source data
│   └── StellarMart_Analysis_Final.xlsx        ← Completed workbook
│
├── docs/
│   ├── approach.md                        ← 8-phase step-by-step build guide
│   ├── business_questions.md              ← All hypotheses & findings
│   ├── data_dictionary.md                 ← Column definitions
│   └── insights_and_recommendations.md   ← Full business findings
│
├── screenshots/
│   ├── 01_executive_dashboard.png
│   ├── 02_category_dashboard.png
│   └── 03_regional_dashboard.png
│
└── .github/
    └── ISSUE_TEMPLATE.md
```

---

## 👤 Author

**Desmond Aziega**, Financial Analyst (FP&A, variance analysis) · Murcia, Spain

[LinkedIn](https://www.linkedin.com/in/desmond-aziega/) · [GitHub](https://github.com/Daziega)

---

*Project 4 — E-Commerce Analytics using Excel*  
*Dataset period: January 2023 – December 2024 · 5,000 transactions · $13,317,556 total revenue*
