# Final Business Recommendation — Part 3: Regression-Based Business Insights

**Student:** Harsh Kolhe | **ID:** 2511742  
**Business Context:** Retail chain leadership wants to understand which factors drive monthly store sales.

---

## Executive Summary

A full multiple regression analysis across 320 store-month records identifies **footfall, marketing spend, staff count, inventory availability, store type, region, and holiday periods** as the most statistically significant drivers of monthly sales. The final model (M1) explains **83.8% of variance** in monthly sales (Adjusted R² = 0.8311), making it a reliable basis for business decision-making.

---

## 1. Factors Most Strongly Associated with Monthly Sales

### ✅ HIGH PRIORITY — Strong Statistical Evidence

| Factor | Coefficient | P-value | Business Meaning |
|--------|-------------|---------|-----------------|
| **Footfall** | +₹27.89 per visitor | <0.001 | Single strongest driver — driving store traffic is the #1 lever |
| **Airport Store Type** | +₹42,015 vs Residential | <0.001 | Location premium — airport stores structurally outperform |
| **Mall Store Type** | +₹30,238 vs Residential | <0.001 | Mall footfall advantage is real and large |
| **Marketing Spend** | +₹1.17 per ₹1 spent | <0.001 | Every marketing rupee generates positive returns |
| **Inventory Availability** | +₹3,112 per 1% | <0.001 | Out-of-stock = lost sales directly |
| **Staff Count** | +₹3,188 per staff | 0.010 | More staff enables more service capacity |
| **South Region** | +₹19,519 vs East | 0.006 | South region structurally outperforms East |
| **West Region** | +₹19,258 vs East | 0.002 | West outperforms East in raw sales |
| **Holiday Flag** | +₹14,744 in holiday months | 0.024 | Holiday periods significantly boost sales |
| **High Street Type** | +₹19,408 vs Residential | 0.001 | High Street locations outperform residential |
| **Customer Rating** | +₹13,389 per 1-pt | 0.005 | Better-rated stores sell more |

### ⚠️ LOW PRIORITY — Weak or Insignificant Evidence

| Factor | P-value | Recommendation |
|--------|---------|----------------|
| avg_discount_pct | 0.152 | Not statistically significant — avoid relying on this |
| North region (vs East) | 0.435 | No significant difference from East |

---

## 2. What Leadership Should Focus On

### Priority 1 — Drive Footfall (Highest ROI lever)
Footfall has the highest R² in simple regression (0.7363) and remains the top numerical coefficient in the full model. Invest in:
- Local SEO and Google Maps visibility
- Weekend event programming
- Community partnerships that bring people into the store

### Priority 2 — Protect and Grow Marketing Spend
Marketing spend shows a consistent positive return across all models. ROI appears positive — every ₹1 spent generates ₹1.17 in sales. Increase budgets in underperforming regions.

### Priority 3 — Maintain Inventory Availability Above 90%
Each 1% improvement in inventory availability adds ₹3,112 in monthly sales. Leadership should set a minimum inventory availability target of 92% across all stores.

### Priority 4 — Prioritise Airport and Mall Locations for Expansion
Airport stores earn ₹42,015 more per month than Residential stores — the largest structural advantage. New store openings should prioritise these location types.

### Priority 5 — Plan for Holiday Months
Holiday months add ₹14,744 in sales. Ensure stock, staff, and marketing are scaled up ahead of holiday periods.

### Priority 6 — Improve Customer Ratings
Each 1-point improvement in rating adds ₹13,389 in monthly sales. Investment in service training and customer experience has a measurable return.

---

## 3. Variables to Avoid Over-interpreting

- **avg_discount_pct** — Not statistically significant (p=0.15). Do not use discounting as a primary sales strategy based on this data.
- **North region dummy** — Not significantly different from East (p=0.44). Do not treat North as a distinct strategic priority based on this model alone.
- **customer_rating in simple regression** — Shows a counterintuitive negative sign in isolation. This is a spurious correlation; use only within the full model.

---

## 4. Recommended Business Actions

1. **Increase footfall-driving activities** — events, local marketing, loyalty schemes.
2. **Set inventory availability SLA at ≥92%** — assign store managers a KPI on this metric.
3. **Increase marketing budgets** for South and West regions where sales are already higher.
4. **Prioritise Airport and Mall sites** for next 5 new store openings.
5. **Pre-plan staffing and stock** for identified holiday months.
6. **Launch customer service improvement programme** tied to ratings targets.
7. **Investigate West region underperformers** — several West stores underperform model predictions; conduct store audits.

---

## 5. Risks and Limitations

| Risk | Detail |
|------|--------|
| **Correlation ≠ Causation** | High footfall may be caused by good location, not something easily engineered |
| **Omitted Variable Bias** | Store age, local competition density, demographic profile — not in the model |
| **Limited Time Window** | Only 4 months of data (Jan–Apr 2025) — seasonality not fully captured |
| **Small Sample** | 320 records may not represent all store contexts |
| **Linear Assumption** | Real relationships may be non-linear (e.g., discount effects may be U-shaped) |
| **Monthly Aggregation** | Weekly or daily patterns are hidden — flash sales effects not visible |

---

## 6. Why Regression Shows Association, Not Causation

Regression measures how strongly variables move together in the dataset. It does NOT prove that changing one variable will cause a change in another. For example:

- High footfall stores may also have better management, better location, and better inventory — all correlated, making it hard to isolate footfall's independent effect.
- Marketing spend may be higher in already-better-performing stores (reverse causality).
- A controlled experiment (like an A/B test) would be needed to establish true causal impact.

**Recommendation:** Use these regression findings to prioritise where to run experiments, not to make irreversible resource allocation decisions without further testing.

---

## Final Model Summary

| Item | Detail |
|------|--------|
| Final Model | M1 — Full Multiple Regression (13 variables) |
| R² | 0.838 |
| Adjusted R² | 0.8311 |
| Key Drivers | Footfall, Marketing Spend, Store Type (Airport/Mall), Inventory, Region |
| Not Significant | avg_discount_pct, reg_North |
| Recommendation | **LAUNCH operational improvements targeting footfall, inventory, and store type strategy** |
