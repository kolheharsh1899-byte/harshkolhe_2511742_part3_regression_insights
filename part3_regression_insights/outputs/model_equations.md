# Model Equations — Part 3: Regression-Based Business Insights

**Student:** Harsh Kolhe | **ID:** 2511742

---

## 1. Simple Regression Equations

### Model S1 — Marketing Spend
```
Monthly_Sales = 560,777.35 + 1.17 × marketing_spend
```
- **R² = 0.1672** — marketing spend alone explains only 16.7% of sales variance.
- Every ₹1 increase in marketing spend associates with ₹1.17 increase in monthly sales.
- Statistically significant (p < 0.001) but weak predictor alone.

### Model S2 — Footfall ⭐ Best Simple Model
```
Monthly_Sales = 446,410.58 + 35.68 × footfall
```
- **R² = 0.7363** — footfall alone explains 73.6% of sales variance.
- Every additional visitor to the store associates with ₹35.68 more in sales.
- Highly statistically significant (p < 0.001).

### Model S3 — Staff Count
```
Monthly_Sales = 400,551.47 + 16,984.03 × staff_count
```
- **R² = 0.6523** — staff count explains 65.2% of variance.
- Each additional staff member associates with ₹16,984 more in monthly sales.
- Likely reflects that larger stores (more staff) inherently generate more sales.

### Model S4 — Inventory Availability
```
Monthly_Sales = 484,814.26 + 2,217.83 × inventory_availability_pct
```
- **R² = 0.0131** — very weak alone (p = 0.04, barely significant).
- Becomes more valuable in the multiple regression model.

### Model S5 — Average Discount %
```
Monthly_Sales = 697,835.63 − 138,730.45 × avg_discount_pct
```
- **R² = 0.0083** — very weak and **not statistically significant** (p = 0.10).
- Do not use this variable in isolation for business decisions.

### Model S6 — Customer Rating
```
Monthly_Sales = [high intercept] − 5,446.27 × customer_rating
```
- **R² = 0.0008** — practically zero explanatory power (p = 0.62).
- Counter-intuitive negative sign is spurious — ignore for sales prediction.

---

## 2. Multiple Regression Equation — Full Model M1

```
Monthly_Sales = 27,217.61
              + 1.17  × marketing_spend
              + 27.89 × footfall
              + 3,187.73 × staff_count
              + 3,112.45 × inventory_availability_pct
              − 51,589.43 × avg_discount_pct
              + 13,389.48 × customer_rating
              + 14,744.34 × holiday_flag
              + 19,407.67 × st_HighStreet
              + 42,015.45 × st_Airport
              + 30,237.68 × st_Mall
              + 5,419.91  × reg_North
              + 19,519.27 × reg_South
              + 19,257.58 × reg_West
```

**R² = 0.838 | Adjusted R² = 0.8311**

---

## 3. Explanation of Each Coefficient

| Variable | Coefficient | Interpretation |
|----------|-------------|----------------|
| Intercept | 27,217.61 | Baseline estimate when all predictors = 0 (not directly meaningful) |
| marketing_spend | +1.17 | Each ₹1 of marketing spend → +₹1.17 in sales |
| footfall | +27.89 | Each additional store visitor → +₹27.89 in sales |
| staff_count | +3,187.73 | Each additional staff member → +₹3,188 in monthly sales |
| inventory_availability_pct | +3,112.45 | Each 1% better inventory → +₹3,112 in sales |
| avg_discount_pct | −51,589.43 | Higher discounts associated with lower sales (p=0.15, not significant) |
| customer_rating | +13,389.48 | Each 1-point rating increase → +₹13,389 in sales |
| holiday_flag | +14,744.34 | Holiday month → +₹14,744 more in sales vs non-holiday |
| st_HighStreet | +19,407.67 | High Street store earns ₹19,408 more than Residential (reference) |
| st_Airport | +42,015.45 | Airport store earns ₹42,015 more than Residential — highest type premium |
| st_Mall | +30,237.68 | Mall store earns ₹30,238 more than Residential |
| reg_North | +5,419.91 | North not significantly different from East (p=0.44) |
| reg_South | +19,519.27 | South earns ₹19,519 more than East region (reference) |
| reg_West | +19,257.58 | West earns ₹19,258 more than East region |

---

## 4. Dummy Variable Explanation

Categorical variables cannot be used directly in regression. They must be converted to binary (0/1) dummy variables.

### Store Type Dummies
| Store Type | st_HighStreet | st_Airport | st_Mall |
|------------|---------------|------------|---------|
| Residential | 0 | 0 | 0 |
| High Street | 1 | 0 | 0 |
| Airport | 0 | 1 | 0 |
| Mall | 0 | 0 | 1 |

### Region Dummies
| Region | reg_North | reg_South | reg_West |
|--------|-----------|-----------|----------|
| East | 0 | 0 | 0 |
| North | 1 | 0 | 0 |
| South | 0 | 1 | 0 |
| West | 0 | 0 | 1 |

---

## 5. Reference Categories

| Variable | Reference Category | Reason |
|----------|--------------------|--------|
| store_type | **Residential** | Most common baseline store type |
| region | **East** | Alphabetically first; used as baseline |

All dummy variable coefficients are interpreted **relative to their reference category**.

Example: `st_Airport = +42,015.45` means Airport stores earn ₹42,015 MORE per month compared to Residential stores, after controlling for all other variables.

---

## 6. Final Model Selected

**Model M1 — Full Multiple Regression** is the final recommended model.

**Reason:**
- Highest R² (0.838) and Adjusted R² (0.8311).
- Captures both numerical drivers (footfall, marketing, staff, inventory) AND categorical context (store type, region, holidays).
- 11 out of 14 variables are statistically significant at α = 0.05.
- Provides actionable business insights across multiple decision dimensions.

---

## 7. Reduced Model M2 (Alternative)

```
Monthly_Sales = intercept + β1×marketing_spend + β2×footfall + β3×staff_count + β4×inventory_availability_pct
```
- **R² = 0.8066 | Adj R² = 0.8041**
- Use when a simpler, purely numerical model is preferred.
- Suitable for quick operational monitoring dashboards.
