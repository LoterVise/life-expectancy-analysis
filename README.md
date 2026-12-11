# Global Life Expectancy (WHO): what drives a longer life?

A data science project based on the Kaggle dataset [Life Expectancy (WHO)](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who),
completed as part of the **Cisco NetAcad — Data Science Essentials with Python** course.

The dataset tracks health, immunization, and socioeconomic indicators across 193 countries from 2000 to 2015.
The task is to analyze what drives national life expectancy and predict it for unseen countries
(regression, evaluated by MAE, RMSE, and R²).

## Results

Evaluated with 5-fold country-grouped cross-validation (`GroupKFold`) and a held-out 20% test split of **37 unseen countries** (`GroupShuffleSplit`, zero country overlap):

| Model | 5-Fold CV MAE (yrs) | Test MAE (yrs) | Test RMSE (yrs) | Test R² |
|---|---:|---:|---:|---:|
| Baseline (always predicts median) | 7.30 | 8.66 | 11.05 | -0.3068 |
| Ridge Regression | 2.89 | 2.71 | 3.55 | 0.8650 |
| Random Forest | 2.17 | 1.97 | 2.74 | 0.9199 |
| **HistGradientBoosting** | **2.10** | **1.89** | **2.54** | **0.9308** |

The final model predicts life expectancy for **unseen countries** within **±1.89 years** on average,
compared with ±8.66 years by guessing the median, explaining **93.1%** of variance (`R² = 0.9308`).

## Main findings

- **Development gap narrowed slightly:** median life expectancy is **79.3 years** in Developed countries vs **69.0 years** in Developing ones (~10.3-year gap). Between 2000 and 2015, Developing nations grew faster (**+5.1 years**, `64.6 → 69.7`) than Developed nations (**+3.9 years**, `76.8 → 80.7`).
- **Socioeconomic development leads:** `Income composition of resources` (HDI, Spearman `ρ = +0.90`) and `Schooling` (`ρ = +0.82`) have the strongest positive correlation with life expectancy. `GDP per capita` (`ρ = +0.64`) follows the classic **Preston Curve** — huge gains at low income levels that flatten above ~$15k–$20k.
- **Adult mortality and HIV/AIDS are the sharpest drags:** `HIV/AIDS` (`ρ = -0.75`) and `Adult Mortality` (`ρ = -0.65`) pull countries into the lowest life expectancy cluster (40–60 years).
- **Immunization aligns with longer life:** in Developing countries, moving from `< 70%` to `95%+` average coverage (Polio, Diphtheria, Hepatitis B) corresponds to **+12.3 years** in median life expectancy (`61.1 → 73.3` years).
- **What the model relies on most (Permutation Importance):** `Income composition (HDI)` (`+2.83 yrs` MAE when shuffled), `Adult Mortality` (`+1.89 yrs`), and `HIV/AIDS` (`+1.44 yrs`).

## Approach

Everything is in [`notebooks/life_expectancy_analysis.ipynb`](notebooks/life_expectancy_analysis.ipynb):

1. **Exploration (EDA)** — column formatting issues, missing values, WHO source anomalies, and four testable hypotheses (H1–H4).
2. **Data cleaning** — standardized all 22 columns to `snake_case`, removed 10 microstates missing the target (leaving a balanced panel of **183 countries × 16 years = 2,928 rows**), converted impossible zeros in `schooling` (26) and `HDI` (130) to `NaN`, and recovered **1,021 missing values** (`2,669 → 1,648`) via chronological per-country interpolation (`ffill`/`bfill`). Remaining country-wide gaps were left untouched prior to splitting to avoid data leakage.
3. **Visualization** — five presentation-ready charts exported to [`charts/`](charts/) verifying H1–H4.
4. **Modeling** — dropped near-duplicate columns (`infant_deaths`, `thinness_5_9_years`), compared four `scikit-learn` pipelines with `GroupShuffleSplit` and 5-fold `GroupKFold` by country; `HistGradientBoosting` handles remaining `NaN` natively without inventing global medians. Diagnostics and permutation importance saved to `charts/`.
5. **Storytelling & limitations** — actionable takeaways and honest documentation of WHO data quality artifacts (`bmi` scale shift, occasional `adult_mortality` decimal shifts, 2000–2015 scope, correlation ≠ causation).

## How to run

```bash
# 1. Clone the repository
git clone https://github.com/LoterVise/life-expectancy-analysis.git
cd life-expectancy-analysis

# 2. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # Windows (PowerShell)
# source .venv/bin/activate    # macOS / Linux

# 3. Install the dependencies
pip install -r requirements.txt

# 4. Open the notebook and run all cells
jupyter notebook notebooks/life_expectancy_analysis.ipynb
```

Running the notebook end to end reproduces all tables, metrics, and the 7 charts in `charts/`.

## Project structure

```text
├── notebooks/
│   └── life_expectancy_analysis.ipynb   # full analysis: EDA → cleaning → visualization → modeling → storytelling
├── data/
│   └── Life Expectancy Data.csv         # raw WHO Kaggle dataset (2000–2015)
├── charts/                              # 7 exported high-DPI charts (01–07)
├── requirements.txt                     # Python dependencies
├── .gitignore
└── README.md
```
