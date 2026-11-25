# Lab 05 · Simple Linear Regression

**Course:** CS-3105 Machine Learning Lab
**Lab Instructor:** Engr. Muhammad Awais
**Student:** Sheikh Haseeb-ur-Rehman · **Roll No:** 2024-SE-31
**Outcome:** CLO 7 (C-3 Apply, PLO 4 Investigation): apply machine learning algorithms and assess their performance using appropriate evaluation metrics.

## What this lab does

Builds a complete price predictor for one car, the **Toyota Corolla GLI**, from real OLX Pakistan used-car ads. The model predicts the asking price (in lakh PKR) from the car's age using **simple linear regression** fitted by the **least squares method**.

The workflow follows six steps: load and filter → choose X and y → split → fit → evaluate on the test set → use the model.

## Files

| File | Description |
|---|---|
| `Lab05.ipynb` | The completed notebook (Tasks 1–8, with outputs and written answers) |
| `pakistan_used_cars_clean.csv` | Cleaned OLX Pakistan used-car ads from Lab 03 (Open Data Pakistan, 2021), the copy given with the lab |
| `README.md` | This file |

Repo layout: `ML-Lab-<RollNo>/Lab05/`

## How to run

1. Put `pakistan_used_cars_clean.csv` in the same folder as `Lab05.ipynb` (in Colab: folder icon → Upload).
2. Open the notebook in Jupyter or Google Colab (Python 3.9+).
3. Run **Runtime → Restart and run all**.

**Libraries:** NumPy, pandas, matplotlib, scikit-learn.

## Tasks

| Task | Content |
|---|---|
| 1 | Load the data, filter to Corolla GLI / Cash / Year 2005–2018 / Price 5–40 lakh, summary statistics, correlation, scatter plot |
| 2 | `X = gli[["Age"]]` (2-D), `y = gli["Price_lakh"]`, 80/20 split with `random_state=42` |
| 3 | Least squares in NumPy on the training data only (means, slope b₁, intercept b₀) |
| 4 | `LinearRegression()` fitted on the training data, matched to Task 3 with `np.isclose` |
| 5 | MAE, MSE, RMSE and R² on the test set (by formula and with `sklearn.metrics`), train vs test R², mean baseline |
| 6 | Fitted-line plot, residual plot, the five largest test errors |
| 7 | Predictions for 2018, 2015, 2010 and 1995 cars |
| 8 | Written reflection |

## Results

**Data:** 20,484 ads in the full file, **796** after filtering. Age = 2020 − Year, so ages run from 2 to 15.
**Split:** 636 training ads and 160 test ads.
**Correlation (Age, Price):** r = −0.896.

**Fitted model:**

```
price (lakh PKR) = 23.97 − 1.146 × age
```

Each extra year of age lowers the expected price by about 1.15 lakh (≈ Rs 114,600).

**Test-set performance:**

| Metric | Model | Baseline (training mean) |
|---|---|---|
| MAE | 1.185 lakh | 3.504 lakh |
| MSE | 2.704 lakh² | n/a |
| RMSE | 1.644 lakh | n/a |
| R² | 0.845 | −0.006 |

Train R² is 0.790 and test R² is 0.845, so there is no sign of overfitting. The model's MAE is about 66 % lower than the baseline's.

**Predictions:**

| Car | Age | Predicted price |
|---|---|---|
| 2018 Corolla GLI | 2 | 21.67 lakh |
| 2015 Corolla GLI | 5 | 18.24 lakh |
| 2010 Corolla GLI | 10 | 12.51 lakh |
| 1995 Corolla GLI | 25 | −4.68 lakh (not believable) |

## Key findings

- A straight line is a sensible model: age alone explains about 80–85 % of the variation in price.
- The residual plot shows a mild curve (the line under-predicts at the newest and oldest ages) and a partial funnel at the highest predicted prices.
- The largest test error is a 2018 ad listed at 10.8 lakh against 21.7 predicted, most likely a data mistake (a wrong price or a down payment), not a model mistake.
- The 1995 prediction is negative because it is **extrapolation**: the model only saw ages 2–15. Use the model only inside that range.
- R² = 0.845 is **not** "85 % accuracy". For a car buyer, the clearer number is the MAE: a typical miss of about 1.2 lakh.

## Limitations

- Age is the only feature, so mileage, condition, city and seller are ignored.
- The relationship bends slightly, so a straight line is least reliable for nearly new cars.
- Asking prices (not final sale prices) are noisy, and some ads contain listing errors.
