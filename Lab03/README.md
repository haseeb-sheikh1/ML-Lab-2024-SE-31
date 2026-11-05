# Lab 03 · Pandas for Data Manipulation and Cleaning

**Course:** CS-3105 Machine Learning Lab
**Instructor:** Engr. Muhammad Awais
**Name:** Sheikh Haseeb-ur-Rehman
**Roll No:** 2024-SE-31
**CLO / PLO:** CLO 6 · C-4 Analyze · PLO 2 Problem Analysis

## Overview

This lab uses pandas to load, explore, clean and analyse a real dataset: **24,973 used-car ads from OLX Pakistan** (9 columns). The work follows four steps: array to table, get data out, clean it, ask questions.

Source: "Pakistan Used Cars" (OLX_Car_Data_CSV), Open Data Pakistan, opendata.com.pk, 2021. The practice copy has some prices rewritten as `Rs 1,430,000` and some city names re-cased or padded.

## Folder contents

```
ML-Lab-2024-SE-31/
└── Lab03/
    ├── Lab03.ipynb                    # the notebook (all tasks, outputs saved)
    ├── pakistan_used_cars.csv         # raw input data
    ├── pakistan_used_cars_clean.csv   # cleaned output (Task 5), used in Lab 04
    └── README.md
```

## Tasks completed

| Task | What it covers |
|---|---|
| **1 · Load and first look** | Shape, `head()`, column names, dtypes; found that `Price` is stored as text because of `Rs` and commas |
| **2 · Retrieve data** | Columns, `iloc`/`loc`, boolean masks with `&`, sorting; explained why `Price > 1_000_000` fails on text |
| **3 · Clean the data** | All six types of dirty data fixed in order, ending with the self-check shape |
| **4 · Analyse** | `Price_lakh` and `Age` columns, top brands and cities, median price by fuel, Corolla GLI depreciation, most expensive ads, Cash vs Installment |
| **5 · Save** | Cleaned DataFrame written to `pakistan_used_cars_clean.csv` |
| **6 · Reflection** | Written in a Markdown cell |
| **Bonus (not graded)** | Highest median price brand, 5x model-median flag, "New" cars older than 2015 |

## Cleaning summary (Task 3)

| Step | Problem | Fix | Result |
|---|---|---|---|
| (a) | Missing values | Dropped ads with no `Brand` or `Model`; filled `Registered City`, `Fuel`, `Transaction Type` with `"Unknown"`; left `Year` and `KMs Driven` as NaN | 2,448 rows removed |
| (b) | Formatting | `.str.strip().str.title()` on cities; removed `Rs` and commas from `Price` | 106 city spellings reduced to 62 |
| (c) | Wrong data type | `Price` to `int64`, `Year` to `Int64` | Price filters now work |
| (d) | Inconsistent categories | `Sukkar` to `Sukkur`, `Corrolla Altis` to `Corolla Altis` | 62 cities reduced to 61 |
| (e) | Duplicates | `drop_duplicates()` | 2,028 exact duplicates removed |
| (f) | Invalid values | Impossible or placeholder `KMs Driven` set to NaN; fake and impossible prices dropped | 2,852 KMs values set to NaN; 13 ads dropped |
| (g) | Self-check | Final shape printed and asserted | **(20484, 9)** |

## Key findings

- **Depreciation:** a Corolla GLI loses about **1.37 lakh (roughly Rs 137,000) per year**, about 7.7% of its value, with the biggest drops in the newest years.
- **Fuel type:** median price is highest for Hybrid (16.3 lakh), then Diesel (13.0), Petrol (8.8), CNG (3.9) and LPG (1.6).
- **Market concentration:** Suzuki makes up about 42% of ads and Karachi about 75%.
- **Suspicious ad:** a 2007 Toyota Surf listed at 410 lakh, about 20 times the typical Surf price, looks like a typing error.
- **Installment/Leasing ads:** their median price (3.0 lakh) is lower than Cash (6.9 lakh) even though the cars are newer, so the listed price is probably a down payment or instalment, not the full price.

## Output file

`pakistan_used_cars_clean.csv` has **20,484 rows and 11 columns**: the 9 cleaned original columns plus `Price_lakh` and `Age` from Task 4.

## How to run

**Requirements:** Python 3.9+ (the notebook was run with pandas 3.x), `pandas`, `numpy`, and Jupyter or Google Colab.

1. Put `Lab03.ipynb` and `pakistan_used_cars.csv` in the same folder. In Colab, use the folder icon on the left, then Upload.
2. Open the notebook and choose **Runtime → Restart and run all** (in Jupyter: **Kernel → Restart & Run All**).
3. The notebook prints a labelled output for every task (for example `T3g:`, `T4e:`) and writes `pakistan_used_cars_clean.csv`.

## Notes

- Every output is labelled with its task id (for example `print("T4e:", ...)`).
- No loops over rows are used; all steps are vectorised pandas.
- `"Sheikhüpura"` is probably a misspelling of `"Sheikhupura"`. It was left unchanged because the task does not list it.
- The final CSV still contains 128 repeated rows. They appear only after impossible `KMs Driven` values are set to NaN, which happens after duplicates are dropped, as the task order requires.
