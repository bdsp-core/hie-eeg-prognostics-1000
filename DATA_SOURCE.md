# Data source & provenance — Prognostic EEG patterns in post-cardiac-arrest coma (1,000 patients)

## Paper
Dey RK, Yaramis A, Turley N, Mullan H, Chougule S, Gallagher K, Bayas G, Barot N, Drislane FW,
Shafi MM, Pang T, Goldenholz DM, Struck AF, Kim J, Zafar S, Lee JW, Amorim E, **Westover MB**.
*Prognostic Significance of EEG Patterns in Post-Cardiac Arrest Coma: A Multicenter
Retrospective Cohort Study of 1,000 Patients.* **Neurology (accepted; article WN9-2025-200289).**

Multicenter retrospective cohort of 1,000 comatose post-cardiac-arrest patients with
continuous EEG, examining the prognostic (true/false-positive) significance of EEG patterns
for outcome (CPC at discharge) and its temporal evolution over the first 72 hours.

## Committed data (de-identified)
- **`CardiacArrestPrognos_DATA_deidentified.csv`** — 1,000 patients × 191 columns (REDCap
  export): `Record ID`, **`BDSP Patient ID`** (the BDSP linkage), demographics, EEG-pattern
  annotations by time window (24/48/72 h / rest), and CPC outcomes.
- Derived results: `summary_table_with_exact_CI_2025_02_18.csv` (TPR/FPR/PPV/NPV with exact
  Clopper-Pearson 95% CIs), `ResultsTable.csv`, `Slopes.csv` (temporal trends),
  `Results_For_EEG_Report.csv`, `Table 2 demographics.xlsx`, and the five figures.

## De-identification
Direct identifier columns (MRN, first/last name, DOB) were already blank in the source
"corrected" export and are dropped here. The four date/time fields (`Date of arrest`,
`EEG start`, `EEG end`, `Discharge Date`) were **date-shifted by a consistent random
per-patient offset** (magnitude 30–1000 days) — this removes absolute dates while
**preserving all intervals exactly** (verified: arrest→EEG-start interval unchanged to 0.0 h;
0 cells where a shifted date equals its original). The `BDSP Patient ID` links to the BDSP
database. PHI-scanned: 0 names, 0 MRNs, 0 original dates.

## Lineage
REDCap multicenter cEEG cohort → de-identified export (`..._deidentified.csv`) →
`a0_CalculateStats_v3.ipynb` (per-pattern × time-window confusion matrices → TPR/FPR/PPV/NPV
with Clopper-Pearson CIs → linear-regression temporal trends) → summary/results CSVs + figures.
