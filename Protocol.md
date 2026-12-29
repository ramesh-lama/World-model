# Protocol: JEPA World Model vs. Saboo et al. (2021) on ADNI

**Status:** DRAFT, not frozen. **Frozen on:** ____ **By:** ____
Items marked **[decide]** are proposals to confirm before freezing. Later changes go in the log at the end.

## 1. Question
Does a learned world model predict 10-year cognition from baseline data better than the Saboo model, on the same participants and variables? We make no claims about workload, causality or compensation.

## 2. Data
- **Cohort:** the 160 participants in `adni_split0` (52 CN, 23 SMC, 58 EMCI, 27 LMCI; 1,015 visits; 3 to 10 visits each).
- **Variables:** hippocampal and prefrontal volume, amyloid SUVR, MMSE (0-10 scale), baseline age, sex, education, APOE. Nothing else.
- **Missing data:** MMSE is complete. Prefrontal volume is missing at 22% of visits, hippocampal volume at 25%, amyloid at 37%. Use masks; score only observed values.
- **To check:** whether the supplied `_norm` columns were scaled using all participants. If so, rescale per training fold or report it as a limitation.

## 3. Folds and seeds
- 5-fold CV by participant, about 64:16:20 train/val/test. Each participant is in exactly one test fold.
- Fold 0 is the existing split. Folds 1-4 divide the other 128 participants into test sets of 32, stratified by diagnosis. **[decide]**
- 3 seeds per fold (1, 2, 3) for every trained model. All seeds are reported. **[decide]**

## 4. Models
| ID | Model |
|---|---|
| A | Saboo, as published (every participant starts at cognition 10) |
| A+ | Saboo, starting from the observed baseline MMSE **[decide]** |
| S1-S3 | Last observation carried forward; mixed-effects growth model; GRU or Neural ODE |
| B | Pure JEPA world model |
| C | Hybrid world model (non-negative volumes, amyloid-driven loss) |

## 5. Prediction task
- **Primary:** predict every follow-up visit from **year 0 data only**.
- **Secondary:** next-visit prediction using all earlier visits, for models that support it.
- **Horizons:** years 1-2, 3-5 and 6-8. Years 9-10 are descriptive only: 17 participants have a year 9 visit and 4 have a year 10 visit. **[decide]**

## 6. Metrics
- **Primary:** MMSE mean absolute error over follow-up visits (year 0 excluded), averaged within each participant, then across participants.
- **Secondary:** RMSE; error by horizon and diagnosis; 90% interval coverage; error for volumes and amyloid.

## 7. Analysis
- **Two primary comparisons:** B vs. A and C vs. A, on pooled test-fold predictions, with errors averaged over seeds.
- Paired bootstrap over participants (10,000 resamples), with 97.5% CIs to allow for two comparisons. **[decide]**
- "Better than Saboo" requires a CI that excludes zero. "Useful" also requires beating S1 by the same test.
- Comparisons with A+, S2 and S3 are always reported, whatever the result.

## 8. Leakage rules
- Fit scaling, Saboo parameters and all tuning without test participants. Tune on validation MAE only.
- Never use a test participant's later visits as input to the primary task.
- Run the test folds once, after all model choices are final.

## 9. Gate: is Saboo reproduced?
Mean 5-fold test MAE of A is within 10% of the paper's reported value, using the paper's own scoring. Paper value: ____ **[decide]**

## 10. Data handling
Check the ADNI data use agreement before sharing any table with an AI service. Do not release participant-level data. Label all synthetic results as synthetic.

## 11. Disclosure: results seen before freezing
On 2026-12-29, model A was run on fold 0 with 3 seeds. Test MAE **including year 0** was 0.608, 0.511 and 0.514 (authors' recorded run: 0.469). S1 scored 0.340 (0.400 without year 0). Fold 0 is therefore not blind for A and S1, so the primary analysis will also be reported on folds 1-4 only.

## Change log
| Date | Change | Reason |
|---|---|---|
| | | |
