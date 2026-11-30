# Lab 06 · Multiple Linear Regression

**Course:** CS-3105 Machine Learning Lab
**Lab Instructor:** Engr. Muhammad Awais
**Student:** Sheikh Haseeb-ur-Rehman · **Roll No:** 2024-SE-31
**Outcome:** CLO 7 (C-3 Apply, PLO 4 Investigation): apply machine learning algorithms and assess their performance using appropriate evaluation metrics.

## What this lab does

Lab 05 predicted a used-car price from one input (age). This lab extends the model to many inputs, using the cleaned OLX Pakistan used-car ads (`pakistan_used_cars_clean.csv`):

1. **Corolla GLI with two features** (Tasks 1–3): `Age` and `KM_k` (km in thousands). The normal equation `b = (XᵀX)⁻¹Xᵀy` is solved by hand in NumPy and checked against `LinearRegression` with `np.allclose`. Age only, km only, and age + km are then compared on the same split.
2. **Six popular cars with text features** (Tasks 4–7): Mehran VXR, Alto, Cultus VXR, City IVTEC, Civic and Corolla GLI. The car model is one-hot encoded with `drop_first=True`, fuel is a 0/1 `CNG` column, and one 80/20 split (`random_state=42`) is used for every model. The age-only model and the full model are compared on the same test set, followed by a residual analysis, the five largest errors, and predictions for three new cars.
3. **Reflection** (Task 8): how multiple regression differs from Lab 05, what "holding other features fixed" means, why one dummy column is dropped, and when to report MAE or R².

## Repository contents

| File | Description |
|---|---|
| `Lab06.ipynb` | The notebook with all code, outputs, plots and written answers (Tasks 1–8) |
| `pakistan_used_cars_clean.csv` | The dataset (same cleaned file as Lab 05) |
| `README.md` | This file |

## How to run

1. Use Python 3.9 or newer with: `numpy`, `pandas`, `matplotlib`, `scikit-learn`, and Jupyter.
   ```
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```
2. Keep `pakistan_used_cars_clean.csv` in the **same folder** as `Lab06.ipynb` (on Colab: folder icon → Upload).
3. Open the notebook and choose **Restart and run all**. It runs top to bottom with no edits; the first code cell is the provided setup cell.

## Key results

| Check | Result |
|---|---|
| Corolla GLI ads after filtering (Task 1) | 719 |
| Correlation of Age and KM_k | r = 0.69 |
| Normal equation = scikit-learn (Task 2) | `np.allclose` → `True` |
| Corolla GLI model | ŷ = 23.68 − 0.990·Age − 0.0115·KM_k |
| Corolla GLI test MAE / R²: Age only vs Age + KM_k | 1.054 / 0.873 vs 1.033 / 0.876 |
| Six-car dataset (Task 4) | 3,828 ads |
| Split (Task 5) | 3,062 train / 766 test |
| Age only, test MAE / RMSE / R² (Task 6) | 3.08 / 3.88 / 0.54 |
| All 8 features, test MAE / RMSE / R² (Task 6) | 1.24 / 1.83 / 0.90 |
| Model_Civic coefficient (baseline: Alto) | +8.93 lakh |
| Predicted: 2016 Civic, 60,000 km, petrol | ≈ 20.0 lakh |
| Predicted: 2012 Mehran VXR, 90,000 km, CNG | ≈ 4.9 lakh |
| Predicted: 2017 Cultus VXR, 30,000 km, petrol | ≈ 12.4 lakh |

All prices are in **lakh PKR**. Metrics are computed on the **test set** only.

## Main findings

- **Age matters more than mileage** for Corolla GLI (r = −0.90 against −0.69), but the two features are correlated with each other, so km adds very little once age is in the model (MAE 1.054 → 1.033 lakh).
- **The car model is the biggest effect.** Compared with an Alto of the same age, km and fuel, a Civic is about 8.9 lakh dearer, a Corolla GLI 6.8, a City 5.2 and a Cultus 0.3, while a Mehran is about 3.0 lakh cheaper.
- **The extra features help a lot:** the typical miss (MAE) falls from 3.08 to 1.24 lakh, and R² rises from 0.54 to 0.90. R² is not "90 % of prices correct".
- **Limits of the model:** it assumes one shared slope for age and km for every car model, and a straight-line fall in price. The residuals form a U-shape, the model can predict a negative price for very old cars, and it underestimates 2017–2018 Civics (36 of 37 are listed at 27 lakh or more). The largest single error, a 2015 Civic listed at 2.00 lakh, looks like a data error.
- The model is only valid for years 2005–2018 and these six car models.

## Notes

- `Age` in this dataset is `2020 − Year` (a fixed reference year, not today's date), so new rows in Task 7 use the same reference year.
- `random_state=42` is used for every split so that the numbers can be checked against the lab's self-checks.
