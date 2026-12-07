# S7. Detailed results

Copies of the analysis outputs behind the tables and figures of the manuscript. Unless a column says otherwise, `group_*` metrics weight each template group equally, `post_*` metrics count each post once, intervals (`ci_low`, `ci_high`, `*_lo`, `*_hi`) are 95% group-bootstrap intervals with 2,000 resamples, and a paired difference is the model minus the reference on the same resamples. DistilBERT results are given per seed (`s0` to `s4`) or as mean and standard deviation over the five seeds.

## pool/ (training pool, pooled out-of-fold scores of nested cross-validation; Section 4.3)

- `pool_comparison.csv`: all models (Table 6). The row `TF-IDF+LR (archived)` uses the earlier vocabulary (S4).
- `pool_paired_vs_tfidf.csv`: paired differences against TF-IDF.
- `pool_ci.csv`: group ROC-AUC, PR-AUC and F1 with intervals for each model and DistilBERT seed (Table 6).
- `pool_category_recall.csv`: group recall by category for each model and DistilBERT seed, with posts and template groups per category (Table 7).

## phase4/ (later period; Sections 4.4 and 4.5)

- `testB_metrics_long.csv`: every metric for every model on Test B, with intervals (Table 8, upper rows).
- `testB_default_threshold.csv`: TF-IDF and the five DistilBERT seeds at their frozen thresholds and at the default threshold of 0.5 (Table 8; the default-threshold rows were added after the plan was fixed).
- `testB_paired_vs_tfidf.csv`: paired differences against TF-IDF on Test B; `diff_point` is the observed difference, `diff_boot_mean` the bootstrap mean.
- `testB_strata.csv`: flag rate, recall and FPR by stratum B1 to B4 (Table 9).
- `testB_category_recall.csv`: recall by category C1 to C3 (Table 9).
- `testB_sensitivity_excl_disputed.csv`: Test B results with and without the boundary-case attack (Section 4.4).
- `testA_rates.csv`: flags per 10,000 posts (Wilson intervals), FPR and realized precision on Test A (Table 10).

## robustness/ (Section 4.7)

- `robustness_by_model_family.csv`: for each model and perturbation (P1 to P5), clean and perturbed recall, the change in recall with paired-bootstrap interval over the 32 attack groups, the evasion rate, the change in FPR and the AUCs on the perturbed set (Table 12). P3 and P4 are averaged over three seeds.

## generalization/ (Section 4.6)

- `g7_summary.csv`: all generalization conditions (truncation to 500 characters, community holdouts, masking M1, M2 and M2del, n-gram variants, length-only model; also TF-IDF on the first 64 and 128 words, which the manuscript does not report) as value, difference from the frozen model and interval, for TF-IDF and per DistilBERT seed (Table 11).
- `size_matched_holdouts_summary.csv`: the `general` holdout compared with 20 random holdouts of the same size.
- `length_terciles_pool.csv`: ROC-AUC and PR-AUC within terciles of post length on the pool.
- `calibration_summary.csv`: Brier score, expected calibration error, mean score and base rate on the pool and Test B.
- `recalibration_summary.csv`: recalibration curve (Figure 6): for n labeled Test B posts and each method (`none`, threshold re-selection, Platt scaling), the median and 2.5 to 97.5 percentile range of group F1 over 500 draws, with recall, FPR, Brier score and the share of draws without an attack.

## context/ (Section 4.8)

- `context_features_summary.csv`: context-only model and TF-IDF with context features, on the pool and Test B; each cell gives the value and, in parentheses, the difference from TF-IDF with its interval.

## broad_definition/ (Section 4.8)

- `broad_metrics_long.csv`: all models against the broad labels (attack or promotional spam) and the strict labels, on the pool, Test B and Test A.
- `broad_paired_vs_strict_tfidf.csv`: TF-IDF trained on broad labels minus TF-IDF trained on strict labels, evaluated on broad labels.

Source paths in the repository: `dataset/experiments/preds/`, `phase4/`, `perturb/results/`, `g7/`, `g8/`, `ybroad/` and `results/`.
