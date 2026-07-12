# Prognostic significance of EEG patterns in post-cardiac-arrest coma (1,000 patients)

De-identified data and analysis code for:

> Dey RK, Yaramis A, Turley N, … Amorim E, **Westover MB**. *Prognostic Significance of EEG
> Patterns in Post-Cardiac Arrest Coma: A Multicenter Retrospective Cohort Study of 1,000
> Patients.* **Neurology (accepted; WN9-2025-200289).**

A 1,000-patient multicenter study of how continuous-EEG patterns predict outcome after cardiac
arrest, and how their prognostic value changes over the first 72 hours. Reproduces the
true/false-positive prognostic statistics (exact Clopper-Pearson CIs) and temporal-trend analyses.

## Reproduce
Python + Jupyter — see **[REPRODUCE.md](REPRODUCE.md)**:
```bash
jupyter nbconvert --to notebook --execute a0_CalculateStats_v3.ipynb
```

## Data
`CardiacArrestPrognos_DATA_deidentified.csv` (1,000 × 191) — `BDSP Patient ID` linkage;
**no names, MRNs, or absolute dates** (dates shifted per-patient, intervals preserved). See
**[DATA_SOURCE.md](DATA_SOURCE.md)**.

## License
See [LICENSE](LICENSE).
