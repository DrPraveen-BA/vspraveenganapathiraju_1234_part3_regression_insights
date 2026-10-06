<div align="center">

# 📈 What Drives Monthly Store Sales

**Multiple linear regression on 320 store-months to find the levers that really move sales.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

<sub>Capstone project for the **BITSoM Business Analytics with Gen & Agentic AI** program.</sub>

</div>

![Preview](screenshots/02_driver_importance.png)

## ⚡ Key results

- Model explains **~86% of sales variation** (R² 0.857) and generalises (test R² 0.825)
- **Footfall and marketing spend** are the strongest levers
- **Discounting does not drive sales** (p = 0.22) — a candidate for budget reallocation
- Inventory availability, customer rating and staffing all significantly lift sales

<details>
<summary><b>📘 Full project write-up</b> (problem, data, method, assumptions, limitations)</summary>

# Part 3 - Regression Insights (What Drives Monthly Store Sales)

**Student:** V S Praveen Ganapathiraju  
**Student ID:** 1234  
**Repository:** `vspraveenganapathiraju_1234_part3_regression_insights`

---

## 1. Business problem
A retail chain wants to know **which factors actually drive monthly store sales** so it can
allocate marketing, staffing, inventory and discounting where they pay off. We fit a multiple
linear regression on a panel of store-months with `monthly_sales` as the dependent variable,
quantify each driver (size, direction, significance), validate the model, and turn the results
into recommendations.

## 2. Dataset used
- **File:** `data/business_regression_data.xlsx` (instructor-provided, unchanged).
  - Sheet `store_performance`: **320 store-months x 14 columns** - `monthly_sales` (target),
    `marketing_spend`, `footfall`, `avg_discount_pct`, `staff_count`,
    `inventory_availability_pct`, `competitor_distance_km`, `holiday_flag`, `customer_rating`,
    `region`, `store_type`, plus `monthly_profit` (secondary).
  - Sheet `data_dictionary`: column definitions (confirms `monthly_sales` is the dependent variable).
- Missing values: `competitor_distance_km` (6), `customer_rating` (8) - imputed with the median.

## 3. Tools used
Python 3.14 - pandas, numpy, **statsmodels** (OLS, VIF), **scikit-learn** (train/test validation),
scipy, matplotlib, seaborn; Jupyter Notebook. Pinned versions in `requirements.txt`.

## 4. Steps performed
1. Imputed the two columns with missing values (median); one-hot encoded `region` and
   `store_type` (drop-first).
2. Reviewed correlations of numeric features with sales.
3. Fitted an **OLS regression** (all predictors) - R-squared, adjusted R-squared, F-test,
   coefficients with p-values and 95% confidence intervals.
4. Checked **multicollinearity** with VIF.
5. Computed **standardised betas** to rank drivers on a common scale.
6. Ran **residual diagnostics** (residuals vs fitted, Normal Q-Q, Durbin-Watson).
7. Validated **out-of-sample** with an 80/20 train/test split (test R-squared, RMSE).

Executable analysis: `notebooks/part3_regression_insights.ipynb` (rendered: `.html`).

## 5. Key outputs
| Output | Location |
|--------|----------|
| Full OLS summary | `outputs/ols_summary.txt` |
| Coefficients (with p-values, CIs) | `outputs/coefficients.csv` |
| Standardised driver importance | `outputs/standardized_betas.csv` |
| VIF (multicollinearity) | `outputs/vif.csv` |
| Metrics + significant drivers | `outputs/regression_metrics.json` |
| Charts | `outputs/*.png`, `screenshots/*.png` |

## 6. Model performance
- **R-squared = 0.857**, adjusted R-squared = 0.850 - the model explains ~86% of the variation
  in monthly sales. F-test p-value approximately 1e-119 (model is highly significant).
- **Out-of-sample test R-squared = 0.825**, RMSE approximately 41,685 - it generalises well, not
  just over-fitting.

## 7. Business insights (significant drivers, p < 0.05)
- **Footfall and marketing spend are the strongest, most reliable levers.** Each additional
  visitor is worth approximately +27 in sales; each 1 unit of marketing spend returns
  approximately +1.21 in sales.
- **Operational quality pays off:** higher `inventory_availability_pct` (+3,062 per percentage
  point), `customer_rating` (+12,509 per rating point) and `staff_count` (+3,508 per staff
  member) all significantly raise sales.
- **Discounting does NOT drive sales** (`avg_discount_pct`, p = 0.22) - promotions are not lifting
  the top line and likely erode margin; the discount strategy should be reviewed.
- **Holidays help:** holiday periods add approximately +15,157 in sales.
- **Location & format matter:** West (+25,291) and South (+21,089) regions outsell the East
  baseline; Residential (-44,695) and High Street (-24,476) formats sell less than the Airport
  baseline.
- **Competitor distance is negative** (-3,438 per km): stores farther from competitors sell
  *less*, suggesting competitors cluster in high-demand catchments - isolation is not an advantage.

## 8. Recommendations
1. Invest in the proven levers: **footfall generation and marketing** (largest standardised betas).
2. Protect **inventory availability and service quality (rating)** - both significant sales drivers.
3. **Rethink discounting** - no measurable sales benefit; redirect budget to marketing/experience.
4. Use region/format effects for **site selection and format decisions**.

## 9. Assumptions made
- Relationships are linear and additive; median imputation is acceptable for the few missing values.
- Significance threshold alpha = 0.05.
- `monthly_sales` is the dependent variable (per the data dictionary).

## 10. Known limitations
- **High multicollinearity** (VIF up to ~77 for staff_count, inventory, footfall and rating):
  these scale together with store size, so individual coefficient *magnitudes* are uncertain even
  though direction and overall fit are robust. A size-adjusted or regularised model would refine them.
- Observational data - coefficients show association, **not proven causation**.
- Only 4 months per store; store-level fixed effects and time autocorrelation are not modelled.
- The negative competitor-distance effect needs local-market context before acting on it.

## 11. Screenshots
All in `screenshots/`:
- `01_correlation_heatmap.png` - feature correlations
- `02_driver_importance.png` - standardised driver importance (green = significant)
- `03_residual_diagnostics.png` - residuals vs fitted + Normal Q-Q
- `04_actual_vs_predicted.png` - out-of-sample fit
- `05_coefficient_table.png` - coefficient table with p-values

## 12. How to reproduce
```
pip install -r requirements.txt
jupyter notebook notebooks/part3_regression_insights.ipynb
```

</details>

---

<div align="center">

By <a href="https://github.com/DrPraveen-BA">Dr Praveen GVS</a> · Part of my <a href="https://github.com/DrPraveen-BA?tab=repositories&q=vspraveenganapathiraju">business analytics capstone series</a> · ⭐ if you found it useful

</div>
