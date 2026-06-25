# Part 3: Regression-Based Business Insights & Model Interpretation

**Student Name:** Harsh Kolhe  
**Student ID:** 2511742  
**Repository:** `harshkolhe_2511742_part3_regression_insights`

---

## 1. Business Problem Summary

A retail chain leadership team wants to understand what factors drive monthly sales performance across stores. They are considering business actions such as increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions.

The task is to use regression analysis to identify which factors are most strongly associated with monthly sales and provide a data-driven business recommendation.

---

## 2. Dataset Description

| Property | Value |
|----------|-------|
| File | `business_regression_data.xlsx` |
| Total Records | 320 store-month observations |
| Stores | Multiple retail stores across 4 regions |
| Time Period | Jan 2025 – Apr 2025 (4 months) |
| Dependent Variable | `monthly_sales` |
| Numerical Predictors | marketing_spend, footfall, staff_count, inventory_availability_pct, avg_discount_pct, customer_rating, competitor_distance_km, holiday_flag |
| Categorical Predictors | region (4 levels), store_type (4 levels) |
| Missing Values | competitor_distance_km (some nulls → filled with median), customer_rating (8 nulls → filled with median) |

---

## 3. Dependent and Independent Variables

| Role | Variable | Type |
|------|----------|------|
| **Dependent (Y)** | monthly_sales | Numerical |
| Independent | marketing_spend | Numerical |
| Independent | footfall | Numerical |
| Independent | staff_count | Numerical |
| Independent | inventory_availability_pct | Numerical |
| Independent | avg_discount_pct | Numerical |
| Independent | customer_rating | Numerical |
| Independent | holiday_flag | Binary (0/1) |
| Independent (dummy) | store_type | Categorical → 3 dummies |
| Independent (dummy) | region | Categorical → 3 dummies |

---

## 4. Regression Approach

### Simple Regression Models (6 models)
Each model uses one independent variable to predict monthly_sales:

| Model | Variable | R² | P-value | Useful? |
|-------|----------|----|---------|---------|
| S1 | marketing_spend | 0.1672 | <0.001 | Moderate |
| S2 | footfall | **0.7363** | <0.001 | ✅ Best single predictor |
| S3 | staff_count | 0.6523 | <0.001 | ✅ Strong |
| S4 | inventory_availability_pct | 0.0131 | 0.041 | Weak alone |
| S5 | avg_discount_pct | 0.0083 | 0.104 | ✗ Not significant |
| S6 | customer_rating | 0.0008 | 0.622 | ✗ Not significant alone |

### Multiple Regression Models (2 models)
- **M1 — Full Model:** 13 variables including 3 numerical + all dummies → **R² = 0.8380, Adj R² = 0.8311**
- **M2 — Reduced Model:** marketing_spend, footfall, staff_count, inventory_availability_pct → **R² = 0.8091, Adj R² = 0.8066**

### Final Model Selected: M1 (Full Multiple Regression)

---

## 5. Dummy Variable Approach

Categorical variables converted to binary dummy variables:

### Store Type (Reference = Residential)
| Store Type | Dummy Variable |
|------------|---------------|
| High Street | st_HighStreet (1 if High Street, else 0) |
| Airport | st_Airport (1 if Airport, else 0) |
| Mall | st_Mall (1 if Mall, else 0) |
| **Residential** | **Reference category (all dummies = 0)** |

### Region (Reference = East)
| Region | Dummy Variable |
|--------|---------------|
| North | reg_North (1 if North, else 0) |
| South | reg_South (1 if South, else 0) |
| West | reg_West (1 if West, else 0) |
| **East** | **Reference category (all dummies = 0)** |

Residual category (Residential for store_type, East for region) is excluded to avoid perfect multicollinearity (dummy variable trap).

---

## 6. Model Comparison Summary

| Model | Type | Variables | R² | Adj R² | Recommended |
|-------|------|-----------|-----|--------|-------------|
| S2: Footfall | Simple | 1 | 0.7363 | N/A | Partial |
| S3: Staff | Simple | 1 | 0.6523 | N/A | Partial |
| M2: Reduced | Multiple | 4 | 0.8091 | 0.8066 | Secondary |
| **M1: Full** | **Multiple** | **13** | **0.8380** | **0.8311** | **★ PRIMARY** |

Full comparison: `analysis/model_comparison.md`

---

## 7. Final Model Selected

**Model M1 — Full Multiple Regression (13 variables)**

**R² = 0.8380 | Adjusted R² = 0.8311**

### Statistically Significant Variables (p < 0.05):
| Variable | Coefficient | Business Meaning |
|----------|-------------|-----------------|
| marketing_spend | +1.17 | Each ₹1 of marketing → +₹1.17 in sales |
| footfall | +27.89 | Each visitor → +₹27.89 in sales |
| staff_count | +3,187.73 | Each staff member → +₹3,188 in sales |
| inventory_availability_pct | +3,112.45 | Each 1% inventory → +₹3,112 in sales |
| customer_rating | +13,389.48 | Each 1-point rating → +₹13,389 in sales |
| holiday_flag | +14,744.34 | Holiday month → +₹14,744 extra |
| st_Airport | +42,015.45 | Airport stores earn ₹42,015 more than Residential |
| st_Mall | +30,237.68 | Mall stores earn ₹30,238 more than Residential |
| st_HighStreet | +19,407.67 | High Street stores earn ₹19,408 more than Residential |
| reg_South | +19,519.27 | South earns ₹19,519 more than East |
| reg_West | +19,257.58 | West earns ₹19,258 more than East |

### Not Statistically Significant (p > 0.05):
- avg_discount_pct (p = 0.152) — do not rely on discounting
- reg_North (p = 0.435) — not significantly different from East

---

## 8. Business Recommendation

1. **Drive footfall** — strongest lever with highest individual R² (0.7363)
2. **Protect marketing spend** — every ₹1 generates ₹1.17 in sales
3. **Maintain inventory availability ≥ 92%** — each 1% adds ₹3,112
4. **Prioritise Airport and Mall locations** for expansion — ₹42K and ₹30K structural advantage
5. **Improve customer ratings** — each 1-point improvement adds ₹13,389
6. **Pre-plan for holiday months** — +₹14,744 boost
7. **Avoid relying on discounting** — not statistically significant predictor

Full recommendation: `outputs/final_recommendation.md`

---

## 9. Assumptions and Limitations

### Assumptions
- Linear relationship between predictors and monthly_sales
- Missing values in competitor_distance_km and customer_rating filled with median
- Residential used as reference category for store_type (most common baseline)
- East used as reference category for region (alphabetical baseline)
- Tolerance of ₹1.00 used for sales/profit mismatch flagging

### Limitations
- Only 320 records across 4 months — may not capture full seasonality
- Linear assumption may not hold for all variables (e.g., discount effects may be curved)
- Footfall and staff count may be correlated with store size — not independent
- No master reference data for validating product names or geographies
- Correlation does not imply causation — findings should inform experiments, not direct decisions

---

## 10. Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/simple_regression_output.png` | Footfall scatter + regression line + all 6 simple model results |
| `screenshots/multiple_regression_output.png` | Full model coefficient table + significant variables bar chart |
| `screenshots/residuals_preview.png` | Actual vs Predicted scatter + residual distribution histogram |
| `screenshots/model_comparison_preview.png` | R² comparison table + bar chart across all 6 models |

---

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```
