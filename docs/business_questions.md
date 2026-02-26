# 🔍 Business Questions, Hypotheses & Validation Results

## Project Scope
- **Dataset:** 5,000 transactions | Jan 2023 – Dec 2024 | $13,317,556 revenue
- **Categories:** Books, Clothing, Electronics, Groceries, Home Appliances
- **Regions:** East, North, South, West

---

## Objective 1 — Sales Trends Over Time

### Questions Asked

| # | Question | Answer |
|---|---|---|
| Q1.1 | What is total revenue per month across both years? | See Pivot 1 (Revenue By Month) — July leads in 2023, November in 2024 |
| Q1.2 | Which months are consistently high/low? | February = weakest; July and November = strongest |
| Q1.3 | How does YoY monthly growth look? | 2024 beat 2023 in 7 of 12 months; March–April 2024 notably declined |
| Q1.4 | Which quarter is strongest? | Q2 at $3.44M — not Q4 as assumed |
| Q1.5 | Is revenue growth accelerating or slowing? | Modest +4.0% overall; late-year 2024 showing acceleration (Nov +38%) |
| Q1.6 | Which season drives most revenue? | Fall and Spring are tied (~$3.44M each); Winter is weakest at $3.02M |

### Hypotheses & Results

| Hypothesis | Expected | Result | Evidence |
|---|---|---|---|
| H1.1: Q4 is the peak quarter | Holiday-season spike drives October–December | ❌ **Refuted** | Q2 = $3.44M vs Q4 = $3.33M. No holiday spike exists. |
| H1.2: Q1 is the weakest quarter | Post-holiday trough | ✅ **Confirmed** | Q1 = $3.15M, consistently lowest |
| H1.3: Year 2 revenue exceeds Year 1 | Positive growth trend | ✅ **Confirmed** | 2024: $6.79M vs 2023: $6.53M (+4.0%) |

---

## Objective 2 — Category Performance

### Questions Asked

| # | Question | Answer |
|---|---|---|
| Q2.1 | What is total revenue per category? | All 5 sit in a narrow band: $2.62M–$2.73M |
| Q2.2 | What is each category's revenue share? | All between 19.7%–20.5% — unusually balanced |
| Q2.3 | Which categories grew or declined YoY? | Clothing +15.3% (best); Groceries −5.6% (only decline) |
| Q2.4 | Which are the top 10 products by revenue? | Jacket, Fiction, Microwave lead — see data dictionary |
| Q2.5 | How does AOV differ by category? | Clothing highest ($2,726); Home Appliances lowest ($2,607) |
| Q2.6 | Does the Pareto 80/20 rule apply to products? | Weak Pareto: 72% of products drive 80% of revenue |

### Hypotheses & Results

| Hypothesis | Expected | Result | Evidence |
|---|---|---|---|
| H2.1: Electronics is the highest-revenue category | High-ticket items drive disproportionate revenue | ❌ **Refuted** | Books leads overall ($2.73M); Clothing leads in 2024 ($1.42M) |
| H2.2: Books is declining YoY | Digital alternatives eating market share | ❌ **Refuted** | Books grew +4.9%; 3 Books products in Top 10 |
| H2.3: Groceries has high frequency but low AOV | Commoditised, price-sensitive category | ❌ **Partially refuted** | Groceries AOV ($2,659) is mid-range, not the lowest |
| H2.4: 80/20 Pareto applies to products | 20% of SKUs drive 80% of revenue | ❌ **Refuted** | 72% of SKUs (18/25) drive 80% — revenue distributed broadly |

---

## Objective 3 — Regional Performance

### Questions Asked

| # | Question | Answer |
|---|---|---|
| Q3.1 | What is total revenue per region? | West leads ($3.40M), then South ($3.39M), East ($3.36M), North ($3.16M) |
| Q3.2 | What is each region's revenue share? | Relatively even: 23.7%–25.5% |
| Q3.3 | Which region showed highest YoY growth? | East by far: +21.7% |
| Q3.4 | How does category mix differ by region? | Remarkably similar — no region over-indexes in any category |
| Q3.5 | Is regional underperformance category-specific or systemic? | Systemic — all categories underperform proportionally in weak regions |

### Hypotheses & Results

| Hypothesis | Expected | Result | Evidence |
|---|---|---|---|
| H3.1: Top 2 regions = 50%+ of revenue | Geographic concentration | ✅ **Confirmed** | West + South = 51.0% of total revenue |
| H3.2: Highest revenue region ≠ highest growth region | Maturity/saturation effect | ✅ **Confirmed** | South was #1 revenue in 2023; East had highest growth in 2024 |
| H3.3: Category preference varies significantly by region | Different demographics drive different needs | ❌ **Refuted** | Category mix is near-identical across all 4 regions (±5%) |
| H3.4: Regional underperformance is systemic, not category-specific | Operations/pricing/brand, not product mix | ✅ **Confirmed** | North and South underperform evenly across all 5 categories |

---

## Surprise Findings (Not in Original Hypotheses)

These patterns emerged from the data unexpectedly:

| Finding | Why It Matters |
|---|---|
| Q4 has no holiday spike | StellarMart's entire Q4 planning assumption was wrong. Q2 preparation is more critical. |
| March–April 2024 declined vs 2023 (−14%, −15%) | Something disrupted Q2 2024 early in the year — supply issue, competitor action, or pricing change? |
| November 2024 surged +38% vs November 2023 | The year ended strongly. What drove this? If replicable, it's a major opportunity. |
| All 5 categories within 0.8% of each other in revenue share | Extraordinarily balanced portfolio — either a coincidence or a deliberate pricing strategy. |
| East region grew +21.7% with no known explanation | The most important unanswered question in this dataset. |

---

## KPI Reference Table

| KPI | Formula Used | Value |
|---|---|---|
| Total Revenue | `=SUM(StellarMart_Data[Total Sales])` | $13,317,556 |
| 2023 Revenue | `=SUMIF([Year],2023,[Total Sales])` | $6,528,458 |
| 2024 Revenue | `=SUMIF([Year],2024,[Total Sales])` | $6,789,099 |
| YoY Growth | `=(2024−2023)/2023` | +4.0% |
| Total Transactions | `=COUNTA([Transaction ID])` | 5,000 |
| Average Transaction Value | `=Total Revenue / Total Transactions` | $2,663.51 |
| Q2 Revenue Share | `=Q2 Revenue / Total Revenue` | 25.8% |
| East YoY Growth | `=(East 2024 − East 2023) / East 2023` | +21.7% |
| Clothing YoY Growth | `=(Clothing 2024 − Clothing 2023) / Clothing 2023` | +15.3% |
| Groceries YoY Growth | `=(Groceries 2024 − Groceries 2023) / Groceries 2023` | −5.6% |
