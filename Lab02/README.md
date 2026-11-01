# Lab 02: NumPy for Numerical Computing

**Course:** CS-3105 Machine Learning Lab
**Instructor:** Engr. Muhammad Awais
**Student:** Sheikh Haseeb-ur-Rehman (Roll No: 2024-SE-31)
**CLO 5 / PLO 5:** Use Python programming and tools to perform data handling and basic operations (Modern Tool Usage)

## About this lab

This lab practises NumPy for numerical computing: creating arrays, random numbers, reshaping, indexing and slicing, boolean masks, working along an axis, and treating an image as an array. Tasks 6 to 8 apply these skills to real Pakistani data (census, climate and inflation).

The main rule was **no Python loops where a NumPy function exists**, so everything is vectorised (`reshape`, `clip`, `where`, `argmax`, `unique`, `sum(axis=...)`, masks and slicing).

## Files

```
ML-Lab-<RollNo>/
└── Lab02/
    ├── Lab02.ipynb    # solved notebook (with outputs)
    └── README.md      # this file
```

## How to run

1. Install the requirements: `pip install notebook numpy`
2. Open a terminal in the `Lab02` folder and run `jupyter notebook`
3. Open `Lab02.ipynb`
4. Choose **Kernel -> Restart & Run All** (in Colab: **Runtime -> Restart and run all**)

Only NumPy is needed. The data cell at the top must run first and is unchanged from `Lab02_Starter.ipynb`. The random tasks use `np.random.seed` (2026 and 42), so the random outputs are the same on every run.

## Datasets (given in the starter notebook)

| Name | Description | Source |
|---|---|---|
| Census 2023 | Population of 7 units in 2023 and 2017 | PBS, 7th Population and Housing Census |
| Climate | Mean daily max temperature (°C) and rainfall (mm), 5 cities x 12 months | PMD / WMO 1991-2020 normals |
| Inflation | Year-on-year CPI inflation (%), FY2024 and FY2025 (Jul-Apr) | Pakistan Economic Survey 2024-25, Fig 7.1 |
| Marks | Marks of 10 students in one lab section | Sample class data |

## Tasks

| Task | Topic | Main NumPy tools |
|---|---|---|
| 1 | Setup | `import numpy as np`, `np.__version__` |
| 2 | Class register: creating arrays | `zeros`, `ones`, `full`, `arange`, `reshape`, `eye` |
| 3 | Randomness and reproducibility | `random.seed`, `rand`, `randn`, `randint`, `unique(return_counts=True)` |
| 4 | Spacing and reshaping | `arange`, `linspace`, `reshape`, `sum(axis=1)`, `argmax` |
| 5 | Exam hall seating plan | 2-D indexing and slicing, `sum`, `std` |
| 6 | Census 2023 | `sum`, broadcasting, `argmax`, boolean masks |
| 7 | Climate of five cities | `mean(axis=0/1)`, `argmax(axis=1)`, masks, column slicing `rain[:, 6:9]` |
| 8 | Inflation FY2024 vs FY2025 | masks, row arithmetic, nested `np.where` |
| 9 | Grace marks | `clip`, masks, `np.where`, z-scores |
| 10 | An image is an array | slicing, `[:, ::-1]`, `clip`, masks |
| 11 | Reflection | Markdown |

Every printed output is labelled with its task ID and units, for example `T7b: annual mean max temperature (°C): ...`.

## Key results

**Census (Task 6)**
- Total population of the 7 units: 247,541,947 (the widely reported 241.5 million leaves out AJK and Gilgit-Baltistan).
- Most populous unit: Punjab (51.58 % of the total). Units above 20 million: Punjab, Sindh, Khyber Pakhtunkhwa.
- Fastest growing 2017-2023: Balochistan (3.19 % per year). Slowest: AJK (1.15 % per year), about half the rate of the next slowest unit (Gilgit-Baltistan, 2.28 %).

**Climate (Task 7)**
- Highest annual mean maximum: Karachi (32.51 °C), even though its hottest month (35.7 °C) is the coolest peak of the five cities.
- Hottest month overall: Peshawar in June (39.6 °C). Lahore and Karachi each tie between May and June, and `argmax` returns May.
- Wettest city in the monsoon: Islamabad (763.0 mm). Quetta gets only 6.0 % of its yearly rain in the monsoon.

**Inflation (Task 8)**
- Average inflation fell from 26.22 % (FY2024) to 4.87 % (FY2025).
- Biggest monthly drop: January, 25.9 percentage points. Prices still rose in FY2025, only much more slowly.

**Other tasks**
- Task 3: estimated P(six) = 0.1657 against 1/6 = 0.1667, and 265 double sixes in 10,000 rolls (overlapping pairs).
- Task 9: pass rate after 5 grace marks is 90 % (9 of 10). Students at index 0 and 6 pass only because of the grace marks.
- Task 10: the 7 has 10 white pixels (the grey bar covers one pixel of the vertical stroke); dtype `int64`, shape `(8, 8)`.

## Notes

- Z-scores use `np.std`, which is the population standard deviation (divides by N).
- The double-six count uses overlapping pairs, so three sixes in a row count as two.
- `argmax` returns the first maximum when there is a tie.
- T3b continues the same seeded random stream as T3a, so both are reproducible.
