# 📖 Data Dictionary — StellarMart Final Workbook

## Workbook: `StellarMart_Analysis_Final.xlsx`

---

## Sheet: `Cleaned_Data1` — Source Data (5,000 rows × 10 columns)

This is the cleaned, analysis-ready version of the original dataset.
All 46 category labeling errors have been corrected. Use this as the reference source.

| # | Column Name | Data Type | Description | Example | Notes |
|---|---|---|---|---|---|
| 1 | Transaction ID | Text | Unique identifier for each sale | TID000033 | All 5,000 are unique — no duplicates |
| 2 | Date of Sale | Date | Transaction date | 2024-05-16 | Range: Jan 2023 – Dec 2024 |
| 3 | Product Name | Text | Standardized product name | Biographies | 25 unique SKUs |
| 4 | Categories | Text | Standardized category label | Books | 5 values — see reference below |
| 5 | Region | Text | Geographic region | East | 4 values: East, North, South, West |
| 6 | Quantity Sold | Integer | Units sold per transaction | 5 | Range: 1–20, Mean: ~10.5 |
| 7 | Sale Price | Currency | Price per unit | $140.93 | Range: $5.02–$499.87 |
| 8 | Total Sales | Currency | Revenue = Qty × Price | $704.65 | Pre-calculated, verified clean |
| 9 | Month-Year | Text | Month and year label | 05 2024 | Format: MM YYYY — used for timeline grouping |
| 10 | Quarter to Year | Text | Quarter and year label | Q2 24 | Format: Qn YY — used for quarterly grouping |

---

## Sheet: `Working_Data` — Analysis Sheet (5,000 rows × 13 columns)

Same data as Cleaned_Data1 with 5 additional helper columns for time intelligence.
All pivot tables and charts source from this sheet via the named table `StellarMart_Data`.

| # | Column Name | Type | Formula | Example | Purpose |
|---|---|---|---|---|---|
| 1–8 | (same as Cleaned_Data1) | — | — | — | Base data |
| 9 | Year | Integer | `=YEAR([Date of Sale])` | 2024 | Year-over-year comparisons |
| 10 | Month_num | Integer 1–12 | `=MONTH([Date of Sale])` | 5 | Correct chronological sorting of months |
| 11 | Month_Name | Text | `=TEXT([Date of Sale],"MMMM")` | May | Human-readable chart labels |
| 12 | Season | Text | IF/OR formula | Spring | Seasonal analysis (Winter/Spring/Summer/Fall) |
| 13 | Quarter | Text Q1–Q4 | `=CHOOSE(ROUNDUP(MONTH/3,0),"Q1","Q2","Q3","Q4")` | Q2 | Quarterly grouping |

**Season assignment:**
- Winter: December, January, February
- Spring: March, April, May
- Summer: June, July, August
- Fall: September, October, November

---

## Sheet: `Pivot_Tables` — All 6 Pivot Tables

| Pivot # | Title (as labeled in sheet) | Rows | Columns | Values | Location |
|---|---|---|---|---|---|
| 1 | Revenue By Month | Months (Month_Name) | Year | SUM(Total Sales) | Top of sheet |
| 2 | Yearly Revenue & Order by Product Category / Revenue Growth by Category | Category | Year | SUM(Total Sales), COUNT orders, YoY% | Below Pivot 1 |
| 3 | Revenue Distribution by Region and YoY Revenue Growth by Region | Region | Year | SUM(Total Sales), YoY%, Share | Below Pivot 2 |
| 4 | Revenue Distribution Across Regions by Category | Region | Categories | SUM(Total Sales) | Below Pivot 3 |
| 5 | Revenue by Quarter and Quarterly share of Revenue | Quarter | Year | SUM(Total Sales), Share% | Below Pivot 4 |
| 6 | Top 10 Performing Products | Product Name | — | SUM(Total Sales) | Bottom of sheet |

---

## Sheet: `Sheet12` — Helper Data Tables

Contains three manual lookup/reference tables used as chart data sources:

**Table 1 — Category Combo Chart Source**
| Column | Values |
|---|---|
| Category | Books, Clothing, Electronics, Groceries, Home Appliances |
| 2024 Revenue | Linked from Pivot 2 |
| YoY Growth % | Linked from Pivot 2 (decimal — format as %) |

**Table 2 — Regional YoY Chart Source**
| Column | Values |
|---|---|
| Region | East, North, South, West |
| YoY Growth % | East: +21.7%, North: +0.8%, South: −3.7%, West: −1.0% |

**Table 3 — Regional Scatter Plot Source**
| Column | Values |
|---|---|
| Region | East, North, South, West |
| Total Revenue | $3.36M, $3.16M, $3.39M, $3.40M |
| Total Orders | 1,248 / 1,224 / 1,264 / 1,264 |

---

## Reference: Category Values (5 categories)

| Category | Transactions | Total Revenue | YoY Growth | Revenue Share |
|---|---|---|---|---|
| Books | 1,013 | $2,733,692 | +4.9% | 20.5% |
| Clothing | 970 | $2,644,460 | +15.3% | 19.9% |
| Electronics | 998 | $2,623,347 | +3.4% | 19.7% |
| Groceries | 1,006 | $2,675,154 | −5.6% | 20.1% |
| Home Appliances | 1,013 | $2,640,904 | +3.1% | 19.8% |

## Reference: Region Values (4 regions)

| Region | Transactions | Total Revenue | YoY Growth | Revenue Share |
|---|---|---|---|---|
| East | 1,248 | $3,364,969 | +21.7% | 25.3% |
| North | 1,224 | $3,158,750 | +0.8% | 23.7% |
| South | 1,264 | $3,392,166 | −3.7% | 25.5% |
| West | 1,264 | $3,401,672 | −1.0% | 25.5% |

## Reference: Top 10 Products

| Rank | Product | Category | Revenue |
|---|---|---|---|
| 1 | Jacket | Clothing | $751,065 |
| 2 | Fiction | Books | $736,276 |
| 3 | Microwave | Home Appliances | $712,591 |
| 4 | Eggs | Groceries | $699,444 |
| 5 | Refrigerator | Home Appliances | $688,864 |
| 6 | Non-Fiction | Books | $688,212 |
| 7 | Laptop | Electronics | $686,784 |
| 8 | Biographies | Books | $648,680 |
| 9 | Smartphone | Electronics | $641,373 |
| 10 | Milk | Groceries | $638,675 |
