# Reproduce — Prognostic EEG patterns in post-cardiac-arrest coma

Python 3.9+ with pandas, numpy, scipy, statsmodels, matplotlib, seaborn (and polars for the
demographics notebook). From the repo root, run the notebooks top-to-bottom:

```bash
jupyter nbconvert --to notebook --execute a0_CalculateStats_v3.ipynb   # main results + figures
jupyter nbconvert --to notebook --execute demographics_code.ipynb       # demographic tables
```

| Paper item | Source | Input (committed) | Output |
|---|---|---|---|
| Prognostic-significance stats (TPR/FPR/PPV/NPV + 95% CI) | `a0_CalculateStats_v3.ipynb` | `CardiacArrestPrognos_DATA_deidentified.csv` | `summary_table_with_exact_CI…csv`, `ResultsTable.csv` |
| Temporal trends (slopes, significance) | `a0_CalculateStats_v3.ipynb` | same | `Slopes.csv`, `Results_For_EEG_Report.csv` |
| Figures 1–5 | `a0_CalculateStats_v3.ipynb` | same | `EEG_Metrics_Figure_*.png` |
| Demographics (Table 2 / Table 3 stats) | `demographics_code.ipynb` | same | `Table 2 demographics.xlsx` |

Confidence intervals are exact **Clopper-Pearson**; temporal trends use linear regression with
significance at **α = 0.05** (bold/asterisked in the tables). The notebooks read the committed
de-identified CSV directly (no raw PSG/EEG needed).
