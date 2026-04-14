# Supply Chain Analytics — Late Delivery Risk

**MSc Complex Systems Engineering & Management | TU Delft, 2025**

End-to-end analytics pipeline on the DataCo Supply Chain dataset (~180,000 orders). Covers exploratory, diagnostic, and predictive analysis of late delivery risk.

---

## Dataset

**DataCo Smart Supply Chain** — publicly available on Kaggle.  
180,519 rows × 53 columns covering orders, customers, shipments, and financials.

---

## What's in the notebook

### Exploratory Analytics
- Class balance of `Late_delivery_risk` (binary target)
- Distribution of shipping modes, markets, order status
- Missing value and outlier analysis

### Diagnostic Analytics (Section 3)
Statistical association tests between all features and the late delivery target:

| Variable type | Test | Effect size metric |
|---|---|---|
| Categorical (8 vars) | Chi-squared | Cramér's V |
| Continuous (9 vars) | Mann-Whitney U | Rank-biserial correlation |

- Bonferroni correction applied (α = 0.05/17 ≈ 0.0029)
- Data leakage guard: excluded `Delivery Status`, `shipping_gap`, `Days for shipping (real)`

**Top findings:**
- **Shipping Mode** is the strongest predictor (Cramér's V = 0.457) — First Class has a 95.3% late rate vs 38.1% for Standard Class
- **Days for shipment (scheduled)** is the strongest continuous predictor (|r| = 0.397) — tighter deadlines = higher late risk
- All financial features (price, sales, margin) have negligible effect sizes despite statistical significance

### Predictive Analytics
- Feature engineering and model selection for late delivery prediction
- Discussion of fairness implications and metric-gaming risks

---

## Key insight

With 180k rows, virtually any non-zero difference is statistically significant. This notebook focuses on **effect size** over p-values — a critical distinction when working with large datasets.

---

## Tech

- Python 3.11
- Pandas, NumPy, SciPy (statistical tests)
- Matplotlib, Seaborn
- Scikit-learn

---

*TU Delft | Responsible Data Analytics | 2025*
