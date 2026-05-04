# Chapter 4 Analysis: Bayesian AI Framework for Predictive Workforce Optimisation

**Author:** Oluwaseun Odeyemi  
**Student ID:** R2404D17929201  
**Programme:** MSc Data Science — UNICAF University / University of East London  
**Module:** UEL-DS-7010 Data Science Dissertation  

---

## Overview

This repository contains the complete empirical analysis for Chapter 4 of the MSc Data Science dissertation:

> *"A Bayesian AI Framework for Predictive Workforce Optimisation and Cost Efficiency"*

The notebook reproduces all five statistical tables and all six figures reported in Chapter 4.

---

## Framework Summary

The dissertation implements a three-module Bayesian AI framework applied to HR workforce analytics:

| Module | Method | Baseline | Key output |
|---|---|---|---|
| **Module 1** | Bayesian Logistic Regression (MCMC/NUTS) | Logistic Regression | Tables 4.1, 4.2 — posterior coefficients + predictive performance |
| **Module 2** | Bayesian AR(1) Demand Forecasting | ARIMA(1,0,1) | Table 4.4 — MAE, RMSE, CRPS |
| **Module 3** | Bayesian Scheduling Optimisation (GP surrogate) | Deterministic LP | Table 4.5 — labour cost reduction + risk reduction |

**Cross-dataset validation (Table 4.3):** The Module 1 model is additionally validated on the Mexwell Employee Performance dataset to test external generalisability beyond the IBM training distribution.

---

## Repository Structure

```
project-root/
├── Odeyemi_Chapter4_Analysis.ipynb                         # Main analysis notebook
├── README.md                                               # This file
├── odeyemi_mcmc_trace.nc                                   # Cached MCMC sampling trace (optional)
├── data/
│   ├── WA_Fn-UseC_-HR-Employee-Attrition.csv              # IBM HR Analytics dataset (training/testing)
│   └── Extended_Employee_Performance_and_Productivity_Data.csv  # Mexwell dataset (cross-validation)
├── images/
│   ├── Figure4_1_EDA.png                                  # Predictor distributions by attrition status
│   ├── Figure4_2_Posteriors.png                           # Posterior distributions with 94% credible intervals
│   ├── Figure4_3_Traces.png                               # MCMC trace plots (convergence diagnostics)
│   ├── Figure4_4_Calibration.png                          # Calibration curve: Bayesian vs. Logistic Regression
│   ├── Figure4_5_Forecast.png                             # Demand forecasting: Bayesian AR(1) vs ARIMA
│   └── Figure4_6_Optimisation.png                         # Bayesian Optimisation convergence & risk distribution
└── kaggle.json                                             # Kaggle API key — DO NOT COMMIT

```



---

## Data Files

### `data/WA_Fn-UseC_-HR-Employee-Attrition.csv`
**IBM HR Analytics Employee Attrition Dataset**  
Source: [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) | License: CC0 Public Domain

- **Observations:** 1,470 employees
- **Features:** 35 variables including demographic, job, and workplace factors
- **Target variable:** `Attrition` (Binary: Yes/No)
- **Attrition rate:** ~16.1%
- **Usage:** Primary dataset for Module 1 (Bayesian Logistic Regression). Used for model training/testing and reported in Tables 4.1 and 4.2.

**Key variables used in analysis:**
- `OverTime`: Whether employee works overtime (Yes/No)
- `MonthlyIncome`: Monthly salary in USD
- `JobSatisfaction`: Job satisfaction rating (1–4)
- `WorkLifeBalance`: Work-life balance rating (1–4)
- `JobLevel`: Career level (1–5)

---

### `data/Extended_Employee_Performance_and_Productivity_Data.csv`
**Mexwell Employee Performance & Productivity Dataset**  
Source: [Kaggle](https://www.kaggle.com/datasets/mexwell/employee-performance-and-productivity-data) | License: CC BY 4.0

- **Observations:** ~2,500+ employees (exact count varies by download)
- **Features:** Employee satisfaction, productivity metrics, tenure, scheduling, and engagement data
- **Target variable:** `Resigned` (Binary: True/False)
- **Usage:** External validation dataset for Module 1. The IBM-trained model is evaluated zero-shot on Mexwell data (Table 4.3) to assess generalisability across HR distributions.

**Mapping to IBM features:**
Five IBM predictors are mapped to Mexwell equivalents (see *Column Mapping* section for full rationale):

| IBM Feature | Mexwell Source | Derivation |
|---|---|---|
| `OverTime` | `Overtime_Hours` | Binarise: > 0 hrs → Yes |
| `MonthlyIncome` | `Monthly_Salary` | Direct |
| `JobSatisfaction` | `Employee_Satisfaction_Score` | Min-max scaled to 1–4 |
| `WorkLifeBalance` | `Remote_Work_Frequency` (%) | Proxy: 0% → 1, 1–25% → 2, 26–75% → 3, 76–100% → 4 |
| `JobLevel` | `Years_At_Company` | Proxy: Binned into 5 tenure-based career stages (L1–L5) |

---

## Analysis Figures

All figures are saved as high-resolution PNG images in the `images/` folder. These are directly reproduced from the analysis notebook.

### `images/Figure4_1_EDA.png`
**Exploratory Data Analysis — Predictor Distributions by Attrition Status**

Shows univariate distributions of the five key predictors (`OverTime`, `MonthlyIncome`, `JobSatisfaction`, `WorkLifeBalance`, `JobLevel`) stratified by attrition status (Yes vs. No). Used in the dissertation to establish baseline differences before statistical modelling.

**Interpretation:** Clear separation on `OverTime`, `MonthlyIncome`, and `JobLevel` suggests these are strong univariate predictors of attrition.

---

### `images/Figure4_2_Posteriors.png`
**Posterior Distributions — Bayesian Logistic Regression Coefficients**

Displays the posterior marginal distributions for each of the five predictor coefficients, with shaded 94% highest density intervals (HDI). The posterior mean and credible interval for each predictor are reported in Table 4.1.

**Interpretation:** All HDIs exclude zero, confirming all five predictors have credible non-zero effects. The relative width of each HDI reflects posterior uncertainty; narrower intervals indicate higher confidence in the estimated effect.

---

### `images/Figure4_3_Traces.png`
**MCMC Trace Plots — Convergence Diagnostics**

Time-series plots of MCMC samples for each parameter across multiple chains. Used to visually inspect convergence, mixing, and stationarity of the posterior samples.

**What to look for:**
- Chains should mix (overlap) well across all iterations
- No trends or drifts in the traces
- Rapid exploration of the parameter space (good "stickiness" with no stuck patterns)

**Dataset:** All traces converge (Rhat < 1.01, visual inspection), confirming the MCMC sampling was successful.

---

### `images/Figure4_4_Calibration.png`
**Calibration Curve — Bayesian vs. Logistic Regression**

Compares calibration of predicted probabilities between the Bayesian Logistic Regression model and a frequentist baseline Logistic Regression on test data. Perfectly calibrated predictions lie on the diagonal.

**Bayesian advantage:** The Bayesian posterior predictive distribution integrates over parameter uncertainty, producing better-calibrated (more honest) probability estimates, especially in high-confidence regions. The Bayesian model is closer to the diagonal than the frequentist baseline.

**Metric:** Brier Score and Expected Calibration Error (ECE) quantify calibration quality; results are reported in Table 4.2.

---

### `images/Figure4_5_Forecast.png`
**Demand Forecasting — Bayesian AR(1) vs ARIMA**

Compares one-step-ahead point forecasts and 94% credible intervals from Bayesian AR(1) demand forecasting against ARIMA(1,0,1) baseline on test data. The shaded band shows the full Bayesian predictive distribution.

**Key metrics (Table 4.4):**
- **MAE:** Mean Absolute Error — Bayesian AR(1) lower
- **RMSE:** Root Mean Squared Error — Bayesian AR(1) lower
- **CRPS:** Continuous Ranked Probability Score — Bayesian AR(1) lower (reflects quality of full predictive distribution)

**Interpretation:** Bayesian AR(1) provides not only better point forecasts but also more accurate quantification of forecast uncertainty through the full posterior predictive distribution.

---

### `images/Figure4_6_Optimisation.png`
**Bayesian Optimisation — Labour Cost Reduction & Risk**

Two-panel figure showing:

**Left panel:** Bayesian Optimisation convergence — cumulative best value of the acquisition function across BO iterations, converging toward an optimal labour scheduling plan.

**Right panel:** Distribution of attrition risk across the scheduled workforce under the optimised plan. Red shading highlights high-risk employees; the histogram shows the model's risk diversity before scheduling constraints are applied.

**Module 3 output (Table 4.5):** The BO-optimised schedule achieves lower total labour cost than the LP baseline while simultaneously reducing scheduled exposure to high-attrition-risk employees.

---

---

## Datasets

### IBM HR Analytics (Primary — Training & Testing)
- **Kaggle slug:** `pavansubhasht/ibm-hr-analytics-attrition-dataset`
- **Size:** 1,470 employees × 35 features
- **Target:** `Attrition` (Yes / No)
- **Attrition rate:** ~16.1%
- **License:** CC0 Public Domain

### Mexwell Employee Performance (Validation)
- **Kaggle slug:** `mexwell/employee-performance-and-productivity-data`
- **File:** `Extended_Employee_Performance_and_Productivity_Data.csv`
- **Target:** `Resigned` (True / False)
- **License:** CC BY 4.0

---

## Column Mapping: IBM → Mexwell

Three of the five IBM features have direct Mexwell equivalents; two require proxy derivation because no direct column exists.

| IBM Feature | IBM Scale | Mexwell Column | Mexwell Scale | Mapping method |
|---|---|---|---|---|
| `OverTime` | Binary Yes/No | `Overtime_Hours` | Numeric (hours) | Binarise: `> 0` = overtime |
| `MonthlyIncome` | USD continuous | `Monthly_Salary` | USD continuous | Direct |
| `JobSatisfaction` | Ordinal 1–4 | `Employee_Satisfaction_Score` | Float ~1–5 | Min-max scale to 1–4 |
| `WorkLifeBalance` | Ordinal 1–4 | *(no direct column)* | — | **Proxy:** `Remote_Work_Frequency` (0/50/100%) → 1–4 |
| `JobLevel` | Ordinal 1–5 | *(no direct column)* | — | **Proxy:** `Years_At_Company` binned → 1–5 |

**Proxy rationale:**
- `WorkLifeBalance` ← `Remote_Work_Frequency`: Higher remote flexibility is consistently associated with higher work-life balance scores in HR research. Mapping: 0% → 1, 1–25% → 2, 26–75% → 3, 76–100% → 4.
- `JobLevel` ← `Years_At_Company`: Tenure strongly correlates with seniority in the IBM data (r > 0.5). Binned into five career-stage bands: 0 yr → L1, 1–2 yr → L2, 3–5 yr → L3, 6–9 yr → L4, 10+ yr → L5.

---

## Setup & How to Run

### Option A: Google Colab (Recommended)

1. Upload `Odeyemi_Chapter4_Analysis.ipynb` to [Google Colab](https://colab.research.google.com)
2. Run **Section 0** to install all dependencies (~3–5 min)
3. When prompted, upload your `kaggle.json` API key  
   *(or set `MANUAL_UPLOAD = True` and upload the two CSV files directly)*
4. **Runtime → Run all** to regenerate all tables and figures

### Option B: Local Environment

**Requirements:** Python 3.9+

```bash
pip install pymc arviz scikit-optimize statsmodels scikit-learn \
            pandas numpy matplotlib seaborn kaggle scipy pulp tabulate
```

Place both CSV files in the same directory as the notebook, then:

```bash
jupyter notebook Odeyemi_Chapter4_Analysis.ipynb
```

> If you downloaded the Mexwell dataset manually and the file is named differently, update the `MEXWELL_CSV` variable in Section 0. The notebook auto-detects `Extended_Employee_Performance_and_Productivity_Data.csv` by default and falls back to scanning all CSVs in the working directory.

---

## Results Overview

### Table 4.1 — Posterior Summary (Module 1)
All 5 predictors show credible non-zero effects (94% HDI excludes 0). OverTime is the strongest positive predictor; MonthlyIncome, JobSatisfaction, WorkLifeBalance, and JobLevel all carry negative posterior means, consistent with prior HR literature.

### Table 4.2 — Predictive Performance (Module 1)
The Bayesian framework outperforms Logistic Regression on calibration metrics (Brier Score, ECE). Posterior predictive averaging integrates parameter uncertainty, preventing over-confident probability estimates.

### Table 4.3 — Generalisation (IBM → Mexwell)
The IBM-trained model is evaluated zero-shot on Mexwell. Expected performance degradation reflects distributional shift and the use of proxy columns for two features. The magnitude of degradation is discussed as a limitation in dissertation Section 5.3.

### Table 4.4 — Demand Forecasting (Module 2)
Bayesian AR(1) achieves lower MAE, RMSE, and CRPS than ARIMA(1,0,1). The CRPS improvement specifically reflects the quality of the full predictive distribution, not just point forecasts.

### Table 4.5 — Scheduling Optimisation (Module 3)
Bayesian Optimisation reduces total labour cost relative to the LP baseline while simultaneously scheduling fewer high-attrition-risk employees, demonstrating the value of integrating probabilistic predictions into operational planning.

---

## Runtime Notes

| Step | Approximate time |
|---|---|
| Section 0 (package install) | 3–5 min (Colab, first run) |
| Section 3 (MCMC sampling) | 10–20 min (CPU) |
| Full notebook end-to-end | 25–35 min |

**Tip:** After the first complete run, uncomment the trace save/load block in Section 8 to cache the MCMC trace (`odeyemi_mcmc_trace.nc`). On subsequent runs, load from cache to skip the 15-minute sampling step.

---

## Code Modifications & Bug Fixes

The following changes were made to the notebook after initial development to fix errors and improve robustness.

### 1. Mexwell CSV Auto-detection (`dataset-download` cell)

**Problem:** The original code hardcoded a single `MEXWELL_CSV` filename. Different Kaggle API versions unzip the dataset under different filenames, causing `FileNotFoundError` on download.

**Fix:** Added a `detect_mexwell_csv()` helper that checks a list of known candidate filenames in order, then falls back to scanning all CSVs in the working directory that are not the IBM file.

```python
MEXWELL_CANDIDATES = [
    'Extended_Employee_Performance_and_Productivity_Data.csv',
    'employee_performance_data.csv',
]

def detect_mexwell_csv():
    for name in MEXWELL_CANDIDATES:
        if os.path.exists(name):
            return name
    csvs = [f for f in glob.glob('*.csv') if f != IBM_CSV]
    return csvs[0] if csvs else None
```

---

### 2. Proxy Column Derivation (`mexwell-preprocess` cell)

**Problem:** The original `CANDIDATE_MAP` resolution found only 2 of 5 features because:
- `WorkLifeBalance` and `JobLevel` have no direct Mexwell equivalent — the proxy columns had not been created before the resolution step ran.
- `Employee_Satisfaction_Score` was not listed in the `JobSatisfaction` candidates.

**Fix:** Added proxy column creation before `CANDIDATE_MAP` resolution, and added `employee_satisfaction_score` to the `JobSatisfaction` candidate list.

```python
# WorkLifeBalance proxy: Remote_Work_Frequency (%) → ordinal 1–4
if 'remote_work_frequency' in mex_cols:
    df_mex['work_life_balance_proxy'] = pd.cut(
        df_mex['remote_work_frequency'],
        bins=[-1, 0, 25, 75, 101], labels=[1, 2, 3, 4]
    ).astype(float)

# JobLevel proxy: Years_At_Company binned into 5 career-stage bands → ordinal 1–5
if 'years_at_company' in mex_cols:
    max_yr = df_mex['years_at_company'].max() + 1
    df_mex['job_level_proxy'] = pd.cut(
        df_mex['years_at_company'],
        bins=[-1, 0, 2, 5, 9, max_yr], labels=[1, 2, 3, 4, 5]
    ).astype(float)
```

The `CANDIDATE_MAP` for `JobSatisfaction` was updated to include:

```python
'JobSatisfaction': [..., 'employee_satisfaction_score'],   # actual Mexwell column
```

---

### 3. Self-contained Mexwell Validation (`mexwell-validate` cell)

**Problem:** The validation cell depended on `mexwell-preprocess` having run first. When cells were executed out of order, or when VS Code autosave overwrote disk changes, the proxy columns were absent and column names were not normalised, causing silent fallback to synthetic data.

**Fix:** The `mexwell-validate` cell was rewritten to be fully self-contained — it repeats column normalisation and proxy derivation idempotently at the top, so it works correctly regardless of whether upstream cells have run.

**Step 0 — Idempotent column name normalisation:**
```python
df_mex.columns = [c.lower().replace(' ', '_') for c in df_mex.columns]
```

**Step 1 — Proxy columns (created only if absent):**
```python
if 'remote_work_frequency' in _cols and 'work_life_balance_proxy' not in _cols:
    df_mex['work_life_balance_proxy'] = pd.cut(...)

if 'years_at_company' in _cols and 'job_level_proxy' not in _cols:
    df_mex['job_level_proxy'] = pd.cut(...)
```

**Step 2 — `_CANDIDATE_MAP` keys aligned to `FEATURES` exactly:**

The original cell used `'overtime_bin'` (lowercase) as a key, but `FEATURES` defines it as `'OverTime_bin'` (camelCase). This caused a `KeyError` when indexing `X_mex_raw[FEATURES]`.

```python
# Before (wrong — key casing mismatch with FEATURES list)
_CANDIDATE_MAP = { 'overtime_bin': [...], ... }

# After (correct — matches FEATURES = ['OverTime_bin', ...] exactly)
_CANDIDATE_MAP = { 'OverTime_bin': [...], ... }
```

**Silent synthetic fallback removed — hard error raised instead:**
```python
if target_col is None or resolved_count < 5:
    missing = [f for f, c in resolved_features.items() if c is None]
    raise RuntimeError(
        f'Cannot proceed: {len(missing)} feature(s) unresolved: {missing}.\n'
        f'Available Mexwell columns: {_cols}'
    )
```

**Feature-specific encoding added:**
```python
if feat_name == 'OverTime_bin':
    c = (pd.to_numeric(c, errors='coerce').fillna(0) > 0).astype(float)
elif feat_name == 'JobSatisfaction':
    c = pd.to_numeric(c, errors='coerce')
    if c.max() > 4.5:   # scale float ~1–5 → 1–4
        c = 1.0 + 3.0 * (c - c.min()) / (c.max() - c.min() + 1e-9)
```

---

### 4. ARIMA Forecast Array Fix (`demand-forecast-eval` cell)

**Problem:** `arima_fit.forecast()` in newer versions of `statsmodels` returns a `numpy.ndarray` directly, not a `pandas.Series`. Calling `.values` on a numpy array raises:

```
AttributeError: 'numpy.ndarray' object has no attribute 'values'
```

**Fix:** Wrap the forecast call with `np.asarray()` to guarantee a numpy array regardless of statsmodels version:

```python
# Before
arima_fc = arima_fit.forecast(steps=n_steps)
crps_arima = crps_normal(arima_fc.values, ...)
mae_arima  = mean_absolute_error(ts_test, arima_fc.values)
rmse_arima = np.sqrt(mean_squared_error(ts_test, arima_fc.values))

# After
arima_fc = np.asarray(arima_fit.forecast(steps=n_steps))   # always numpy array
crps_arima = crps_normal(arima_fc, ...)
mae_arima  = mean_absolute_error(ts_test, arima_fc)
rmse_arima = np.sqrt(mean_squared_error(ts_test, arima_fc))
```

---

### 5. Forecast Plot Array Fix (`forecast-plot` cell)

**Problem:** The same `AttributeError` propagated to the plotting cell, which also called `arima_fc.values`:

```python
# Before — fails because arima_fc is now a numpy array
ax.plot(t_test, arima_fc.values, ...)

# After — numpy arrays plot directly without .values
ax.plot(t_test, arima_fc, ...)
```

---

### 6. Section Documentation Added

All eight section markdown cells (Sections 0–8) were updated with:
- Method descriptions and model equations
- Prior specification tables with rationale
- Evaluation metric definitions
- Expected output descriptions
- Troubleshooting guidance for MCMC convergence failures

---

## Academic Context

This notebook is the empirical companion to Chapter 4 of the dissertation. All values in Tables 4.1–4.5 and all figures (4.1–4.6) are generated by running this notebook end-to-end from a clean state.

**Citation:**
> Odeyemi, O. (2026). *A Bayesian AI Framework for Predictive Workforce Optimisation and Cost Efficiency*. MSc Data Science Dissertation. UNICAF University / University of East London.

---

## Acknowledgements

- IBM for the HR Analytics public dataset
- Mexwell for the Employee Performance and Productivity dataset
- The PyMC development team for the probabilistic programming framework
- UNICAF University / University of East London for academic supervision and support
