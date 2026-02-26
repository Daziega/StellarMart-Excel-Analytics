# 🔧 Project Approach — 8-Phase Methodology

## StellarMart Analytics | Excel Build Process

This document explains the structured approach used to transform raw StellarMart transaction data into three interactive dashboards. Each phase has a clear goal and deliverable.

---

## Phase 1 — Data Audit & File Setup (~20 min)

**Goal:** Understand the raw data structure, protect the original, and identify quality issues.

### What Was Done
- Opened `StellarMart_Raw_Dataset_Cleaned.xlsx` and identified 2 sheets: the 5,000-row data sheet and a product name mapping reference sheet
- Documented all 10 source columns (Transaction ID, Date of Sale, Product Name, Categories, Region, Quantity Sold, Sale Price, Total Sales, Month-Year, Quarter to Year)
- Identified **46 rows with inconsistent category labels** (e.g., "Electronic" vs "Electronics", "Clothes" vs "Clothing") — resolved in the Categories column of Working_Data
- Created a protected `Raw_Data` copy and a working copy `Cleaned_Data1`

---

## Phase 2 — Data Cleaning (~30 min)

**Goal:** Standardise all category labels and ensure date columns are usable for analysis.

### What Was Done
- Standardised all category labels to 5 clean values: Books, Clothing, Electronics, Groceries, Home Appliances
- Verified `Date of Sale` column converted correctly from text to date format
- Confirmed: 0 missing values, 0 duplicate Transaction IDs, 5,000 clean rows
- Added `Month-Year` (format: MM YYYY) and `Quarter to Year` (format: Qn YY) columns to `Cleaned_Data1`

---

## Phase 3 — Helper Columns in Working_Data (~20 min)

**Goal:** Add time intelligence columns that allow pivot tables to group data by year, month, quarter, and season.

### Helper Columns Added (columns I–M in Working_Data)

| Column | Formula | Output |
|---|---|---|
| Year | `=YEAR([Date of Sale])` | 2023 or 2024 |
| Month_num | `=MONTH([Date of Sale])` | 1–12 |
| Month_Name | `=TEXT([Date of Sale],"MMMM")` | January–December |
| Season | IF/OR formula | Winter/Spring/Summer/Fall |
| Quarter | `=CHOOSE(ROUNDUP(MONTH/3,0),"Q1","Q2","Q3","Q4")` | Q1–Q4 |

### Named Table
Data formatted as named table `StellarMart_Data` — enables dynamic pivot table updates when new rows are added.

---

## Phase 4 — Build 6 Pivot Tables (~60 min)

**Goal:** Create all analytical summaries on a dedicated `Pivot_Tables` sheet.

| # | Pivot Title | Rows | Columns | Values |
|---|---|---|---|---|
| 1 | Revenue By Month | Month_Name | Year | SUM(Total Sales) |
| 2 | Yearly Revenue & Order by Product Category | Categories | Year | SUM(Total Sales), COUNT orders, YoY% |
| 3 | Revenue Distribution by Region and YoY Growth | Region | Year | SUM(Total Sales), YoY%, Share% |
| 4 | Revenue Distribution Across Regions by Category | Region | Categories | SUM(Total Sales) |
| 5 | Revenue by Quarter and Quarterly Share | Quarter | Year | SUM(Total Sales), Share% |
| 6 | Top 10 Performing Products | Product Name | — | SUM(Total Sales), Top 10 filter |

---

## Phase 5 — Slicers & Interactivity (~15 min)

**Goal:** Add 3 slicers and connect each to all 6 pivot tables simultaneously.

### Slicers Added
- **Year** (2023, 2024)
- **Categories** (Books, Clothing, Electronics, Groceries, Home Appliances)
- **Region** (East, North, South, West)

### Connection Method
For each slicer: Right-click → Report Connections → checked all 6 pivot tables. All three slicers control all charts on all three dashboards simultaneously.

---

## Phase 6 — Executive Summary Dashboard (~60 min)

**Goal:** Build the top-level management view with KPIs and trend analysis.

**Sheet:** `Dashboard_Exec`

### Components Built
1. **4 KPI Cards** — Total Revenue ($13.3M), Total Transactions (5,000), Avg Transaction Value ($2,664), YoY Revenue Growth (+4.0%)
2. **Monthly Revenue Trend Line Chart** — 2023 vs 2024 overlaid, dual-coloured lines
3. **Category Revenue Donut Chart** — Grand totals from `Sheet12` helper table (not from pivot directly, to avoid dual-ring issue)
4. **Regional Revenue Clustered Bar Chart** — 2023 vs 2024 per region, colour-coded by growth direction

---

## Phase 7 — Category Deep Dive Dashboard (~45 min)

**Goal:** Drill into category-level performance with combo charts and heatmap.

**Sheet:** `Dashboard_Category`

### Components Built
1. **Category Combo Chart** — Clustered bars (2024 revenue per category) + line (YoY growth %) on dual axis. Source: `Sheet12` helper table
2. **Monthly × Category Heatmap** — Conditional formatting (Green–Yellow–Red color scale) applied to pivot cross-tab
3. **Top 10 Products Horizontal Bar Chart** — Sourced from Pivot 6, sorted descending, Top 10 filter applied

---

## Phase 8 — Regional Intelligence Dashboard (~40 min)

**Goal:** Analyse regional performance, category mix, and growth patterns.

**Sheet:** `Dashboard_Regional`

### Components Built
1. **4 Regional KPI Cards** — One per region showing total revenue and YoY growth with directional indicators
2. **Region × Category Stacked Bar Chart** — Sourced from Pivot 4 (cross-tab)
3. **Regional YoY Growth Horizontal Bar Chart** — Sourced from `Sheet12` regional growth table
4. **Revenue vs Order Volume Scatter Chart** — Sourced from `Sheet12` region totals table; data labels added manually

---

## Helper Sheet: `Sheet12`

A dedicated helper sheet created to provide clean, pre-calculated data for charts that needed specific aggregations not easily pulled from pivot tables directly:

- **Table 1:** Category 2024 Revenue + YoY Growth % (for Combo Chart)
- **Table 2:** Regional YoY Growth % (for YoY bar chart)
- **Table 3:** Regional Total Revenue + Total Orders (for scatter plot)

---

## Key Technical Decisions

| Decision | Rationale |
|---|---|
| Used `Sheet12` for combo/scatter chart data | Pivot tables return two datasets when Year is in columns — `Sheet12` provides clean single-column data that charts need |
| Donut chart uses grand total, not pivot | Pivot with Year in columns creates multi-ring donut; `Sheet12` reference table forces single-ring display |
| Month_num column in Working_Data | Without it, months sort alphabetically (April, August...) instead of chronologically |
| Named table `StellarMart_Data` | Pivot tables auto-expand when new rows are added — critical for future data updates |
