# Model Comparison — Part 3: Regression-Based Business Insights

**Student:** Harsh Kolhe | **ID:** 2511742  
**Dataset:** business_regression_data.xlsx (320 records, 14 columns)

---

## Overview

Six simple regression models and two multiple regression models were built and compared to identify the strongest predictors of monthly sales for a retail chain.

---

## Simple Regression Models

| Model | Independent Variable | R² | Coefficient | P-value | Significant? | Usefulness |
|-------|---------------------|----|-------------|---------|--------------|------------|
| S1 | marketing_spend | 0.1672 | +1.17 | <0.001 | ✓ Yes | Moderate — useful but weak alone |
| S2 | footfall | 0.7363 | +35.68 | <0.001 | ✓ Yes | **Strong — best single predictor** |
| S3 | staff_count | 0.6523 | +16,984 | <0.001 | ✓ Yes | Strong — reflects store size/capacity |
| S4 | inventory_availability_pct | 0.0131 | +2,217.83 | 0.0406 | ✓ Yes (barely) | Weak alone — better in multi-model |
| S5 | avg_discount_pct | 0.0083 | -138,730 | 0.1040 | ✗ No | Not reliable — use with caution |
| S6 | customer_rating | 0.0008 | -5,446 | 0.6223 | ✗ No | Very weak individually |

**Key Observation:** Footfall (R²=0.7363) and staff_count (R²=0.6523) are by far the strongest individual predictors. Marketing spend has modest predictive power alone (R²=0.1672).

---

## Multiple Regression Models

### Model M1 — Full Model (13 Variables + Dummies)

- **Variables:** marketing_spend, footfall, staff_count, inventory_availability_pct, avg_discount_pct, customer_rating, holiday_flag + store_type dummies (3) + region dummies (3)
- **R² = 0.838**
- **Adjusted R² = 0.8311**
- **Significant Variables:** marketing_spend, footfall, staff_count, inventory_availability_pct, customer_rating, holiday_flag, st_Airport, st_Mall, st_HighStreet, reg_South, reg_West
- **Non-significant:** avg_discount_pct (p=0.15), reg_North (p=0.44), intercept (p=0.57)

### Model M2 — Reduced Model (4 Numerical Variables Only)

- **Variables:** marketing_spend, footfall, staff_count, inventory_availability_pct
- **R² = 0.8066**
- **Adjusted R² = 0.8041**
- **All 4 variables significant**
- Simpler but misses store type and regional effects

---

## Model Comparison Table

| Criterion | S2 (Footfall) | S3 (Staff) | M2 (Reduced) | M1 (Full) |
|-----------|---------------|------------|--------------|-----------|
| R² | 0.7363 | 0.6523 | 0.8066 | **0.838** |
| Adj R² | N/A | N/A | 0.8041 | **0.8311** |
| # Variables | 1 | 1 | 4 | 13 |
| Includes Store Type | No | No | No | Yes |
| Includes Region | No | No | No | Yes |
| Business Usefulness | Limited | Limited | Moderate | **High** |
| Risk of Overfitting | Low | Low | Low | Medium |
| Recommended | Partial | Partial | Secondary | **★ Primary** |

---

## Winner: Model M1 (Full Multiple Regression)

**Reason:** M1 explains 83.8% of variance in monthly sales, includes both numerical drivers and categorical context (store type, region), and correctly identifies statistically significant business levers. The marginal gain from M1 over M2 (3.1 percentage points in R²) is justified by the additional business insight it provides.

---

## Limitations of All Models

1. All models assume a **linear relationship** — real-world effects may be curved or conditional.
2. **Correlation ≠ Causation:** High footfall may be caused by a good location, not something leadership can directly control.
3. Models are trained on **320 records over 4 months** — may not generalize across seasons.
4. **monthly_profit** was excluded as a predictor (it is an outcome, not a driver).
5. Some important unmeasured variables (store age, local demographics, competitor count) are absent.
