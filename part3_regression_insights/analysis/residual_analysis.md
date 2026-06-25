# Residual Analysis — Part 3: Regression-Based Business Insights

**Student:** Harsh Kolhe | **ID:** 2511742  
**Model Used:** M1 — Full Multiple Regression (R² = 0.838)

---

## What Are Residuals?

A residual = Actual Sales − Predicted Sales.

- **Positive residual:** The store performed **better** than the model predicted (model under-predicted).
- **Negative residual:** The store performed **worse** than the model predicted (model over-predicted).

---

## Top 5 Records with Largest Positive Residuals (Model Under-Predicted)

| Store ID | Store Type | Region | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|------------|--------|-------------------|----------------------|---------------|
| STR-1028 | Mall | East | 713,611.16 | 600,328.59 | +113,282.57 |
| STR-1030 | Residential | West | 820,519.04 | 726,529.99 | +93,989.05 |
| STR-1073 | Residential | East | 813,316.71 | 721,905.85 | +91,410.86 |
| STR-1026 | Mall | East | 625,514.04 | 534,473.22 | +91,040.82 |
| STR-1051 | Airport | East | 787,715.51 | 698,277.25 | +89,438.26 |

### Business Interpretation (Positive Residuals)
These stores outperformed model expectations. Possible reasons:
- **Unusually high footfall event** (local festival, sports event) not captured by the holiday flag.
- **Superior local management** — some stores have exceptionally effective managers.
- **Strong community loyalty** or word-of-mouth that doesn't show in standard KPIs.
- **Temporary competitor closure** in the vicinity increasing catchment.
- These stores may represent **best-practice models** that leadership should study.

---

## Top 5 Records with Largest Negative Residuals (Model Over-Predicted)

| Store ID | Store Type | Region | Actual Sales (₹) | Predicted Sales (₹) | Residual (₹) |
|----------|------------|--------|-------------------|----------------------|---------------|
| STR-1017 | High Street | West | 685,379.08 | 851,815.27 | -166,436.19 |
| STR-1023 | Mall | South | 627,171.90 | 762,461.95 | -135,290.05 |
| STR-1012 | Residential | West | 595,467.60 | 721,539.78 | -126,072.18 |
| STR-1007 | Mall | West | 800,451.94 | 911,633.28 | -111,181.34 |
| STR-1014 | High Street | West | 463,534.25 | 558,407.27 | -94,873.02 |

### Business Interpretation (Negative Residuals)
These stores underperformed relative to their size, location, and staffing. Possible causes:
- **West region stores** appear prominently — regional competitive pressure or macroeconomic headwinds not captured in the model.
- **High Street stores** in some areas may face declining foot traffic from online shopping.
- **Mall stores in South** may be impacted by anchor store closures or mall footfall decline.
- These stores likely need **targeted management intervention** or further investigation.

---

## Under-prediction vs Over-prediction Patterns

| Pattern | Finding |
|---------|---------|
| West region stores | **Over-predicted** most frequently — region-specific unmeasured factors |
| Airport stores | Generally **well-predicted** by the model |
| Mall stores | **Mixed** — some over, some under-predicted |
| High Street West | **Consistently over-predicted** — model may overvalue High Street in West |
| Residential East | Occasional **under-prediction** — some exceptional performers exist |

---

## Residual Distribution Assessment

- Residuals appear approximately normally distributed around zero.
- No systematic bias across store types overall.
- West region shows slight negative skew in residuals — the model may overestimate sales potential in the West region.
- The largest residuals (both positive and negative) are under ±₹1,70,000, which is within ~17% of mean monthly sales (₹6,80,629) — reasonable for a real-world business model.

---

## Limitations of Residual Analysis

1. With only 320 records, residual patterns may not represent true population behaviour.
2. The model cannot explain why certain stores outperform — qualitative factors are missing.
3. Some large residuals may be legitimate outliers (one-time events) rather than systematic model errors.
