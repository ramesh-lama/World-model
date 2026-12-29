# Roadmap: JEPA World Model on the Existing (Saboo-type ADNI) Dataset

**Goal:** test whether a learned JEPA World Model predicts Alzheimer's progression better than, or differently from, Saboo et al. (2021), using the same participants and variables, with no new biomarkers.

**Not claimed:** the World Model is better; that the latent state is "workload"; any causal or functional-compensation result.

---

## 0. Scope and rules (fix before any code)

| Item | Decision |
|---|---|
| Variables | Hippocampal volume, prefrontal volume, florbetapir amyloid (SUVR), MMSE (scaled), baseline demographics |
| Excluded | Tau, fMRI, diffusion MRI, extra regions, new clinical scores |
| Participants | Saboo cohort: 160 ADNI participants (52 CN, 23 SMC, 58 EMCI, 27 LMCI), at least 2 follow-ups |
| Splits | One participant-level split, 5-fold CV, 64:16:20 train/val/test; same folds for every model |
| Horizons | Same prediction horizons for all models (e.g. next visit, +2 y, +5 y, up to 10 y) |
| Seed / logging | Fixed seeds, 3 to 5 repeats per fold, all configs logged |
| Data rule | Check the ADNI data use agreement before uploading ADNI tables to any AI service. Label synthetic data as synthetic everywhere. |

**Deliverable:** one-page protocol, frozen before results are seen.

---

## Phase 1: Data and baselines (weeks 1 to 3)

1. Build the visit table: participant, visit time, Δt, X_H, X_P, A, C, demographics, missing-value masks.
2. Quality checks: units, scaling, outliers, visit spacing, missingness per variable.
3. Reproduce the **Saboo baseline (Experiment A)** from the paper and public code. Confirm your numbers are close to the reported ones before going further.
4. Add **simple baselines**, which reviewers will ask for:
   - last observation carried forward
   - linear / mixed-effects growth model per variable
   - Neural ODE or GRU on the same inputs
5. Metrics: MAE, RMSE, prediction-interval coverage, per horizon and per diagnostic group.

**Exit criterion:** baselines run end to end with the frozen splits.

## Phase 2: Dry run on synthetic data (weeks 2 to 4, parallel)

1. Use the synthetic ADNI-inspired dataset (seed 42) to debug code only.
2. Corrected-equation datasets A and B plus the **power study** (n = 200 to 1600, 80% power), to learn how many participants the test needs.
3. Report any synthetic results as "synthetic, for pipeline testing."

**Exit criterion:** pipeline works; you know whether n = 160 can detect a meaningful difference.

## Phase 3: JEPA representation learning (weeks 4 to 7)

1. Encoder `Z_t = E(O_t)`, with `O_t = [X_H, X_P, A, C]` plus demographics.
2. Predictor `Ẑ_{t+1} = P(Z_t, Δt)`; EMA target encoder; stop-gradient loss.
3. Masking for missing variables; loss only on observed targets.
4. **Collapse monitoring:** latent variance, rank, and a linear probe from Z to observed variables.
5. Small architecture only (2 to 3 layers, latent size 8 to 32) because n is small. Strong regularisation (weight decay, dropout, early stopping on the validation set).

**Exit criterion:** no collapse; Z decodes current X, A, C better than chance and better than a baseline probe.

## Phase 4: World Model dynamics and heads (weeks 6 to 9)

1. Transition `Ẑ_{t+Δt} = F(Z_t, Δt)`; history-aware encoder `Z_t = E(O_0..O_t)` as a second variant.
2. Prediction heads `H_X`, `H_C`, `H_A` for future volumes, MMSE and amyloid.
3. **Experiment B** (pure World Model) and **Experiment C** (hybrid: non-negative volumes, amyloid-driven loss direction).
4. One-step versus multi-step rollout; train with scheduled sampling or rollout loss; track error growth.
5. Uncertainty: ensembles or quantile heads.

**Exit criterion:** B and C produce predictions for all horizons on all folds.

## Phase 5: Fair evaluation (weeks 9 to 11)

1. Compare A, baselines, B and C on identical test folds.
2. Report per horizon, per diagnostic group, and stability of multi-step prediction.
3. Paired tests across participants (bootstrap CI on MAE differences), not only mean scores.
4. **Ablations:** no history; no amyloid; no Δt; no masking; latent size.
5. Check that wins are not an artifact of leakage, tuning on test folds, or one lucky seed.

**Exit criterion:** a results table where every number has a confidence interval.

## Phase 6: Interpretation and limits (weeks 11 to 13)

1. Probe Z against known variables and diagnosis; visualise trajectories in latent space.
2. Check whether Z separates fast and slow progressors. Treat this as exploratory.
3. Write down what the data cannot answer: functional compensation, white-matter loss, unobserved regions, causality.
4. Failure analysis: where the World Model loses to Saboo or to the simple baselines, and why.

## Phase 7: Write-up (weeks 13 to 16)

- Framing: "Does learned latent dynamics outperform a hand-specified mechanistic simulator on the same data, and where does it fail?"
- Report null or mixed results honestly.
- Include a limitations section and a clear statement of what is simulated or hypothetical.
- Release code, configs and splits (not raw ADNI data).

---

## Decision gates

| Gate | Question | If no |
|---|---|---|
| After Phase 1 | Is the Saboo baseline reproduced? | Fix before continuing |
| After Phase 2 | Is the power study adequate for n = 160? | Reframe as exploratory, or seek more data |
| After Phase 3 | Does JEPA avoid collapse? | Simplify, add reconstruction loss, or use a Neural ODE baseline |
| After Phase 5 | Does B or C beat A with CI excluding zero? | Report as a comparison with trade-offs; do not claim superiority |

## Risks

1. **Small n (160):** neural models overfit. Mitigation: small models, ensembles, strong baselines, power study.
2. **Weak baselines:** reviewers will ask for mixed-effects and Neural ODE comparisons. Included in Phase 1.
3. **Misreading Z:** the latent state is not workload. State this in every figure and caption.
4. **Leakage:** split by participant; never use future data as input.

## Extension (after this roadmap)

Add real new information, not just a new model: larger ADNI cohorts, tau PET (ADNI3), and resting-state fMRI. This is the only route to testing questions about network spread or compensation.

## Deliverables checklist

- [ ] Frozen protocol (1 page)
- [ ] Visit table and splits
- [ ] Reproduced Saboo baseline
- [ ] Simple baselines
- [ ] JEPA encoder and predictor with collapse report
- [ ] World Model transition and heads (B and C)
- [ ] Results table with confidence intervals
- [ ] Ablations and failure analysis
- [ ] Limitations statement
- [ ] Manuscript draft

*Timeline is indicative; adjust to team size. Dates are weeks from project start.*
