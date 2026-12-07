# S4. TF-IDF results with the earlier, hardware-dependent vocabulary

The TF-IDF vocabulary is limited to the 5,000 most frequent terms. In the first run, 415 terms were tied at a count of 10 for the last 286 places, and the default implementation broke these ties in an order that depends on the processor's instruction set. The run could therefore not be reproduced on different hardware. The tie-breaking rule was fixed (rank by raw count, then alphabetically) before any analysis was re-run, and all results in the manuscript use the fixed rule (Section 3.7). The earlier results are archived here; `README_archive.json` gives the reason and the hashes of the archived files.

The two vocabularies give the same ranking performance on Test B but different thresholds selected on the training pool (0.293 earlier, 0.420 in the manuscript):

| TF-IDF + LR, group level | Earlier vocabulary | Manuscript (fixed rule) |
|---|---|---|
| Training pool, out-of-fold ROC-AUC | 0.900 | 0.885 |
| Training pool, out-of-fold PR-AUC | 0.738 | 0.714 |
| Training pool, out-of-fold F1 | 0.644 | 0.618 |
| Test B ROC-AUC | 0.821 | 0.820 |
| Test B PR-AUC | 0.411 | 0.410 |
| Test B F1 at the pool threshold | 0.312 | 0.296 |
| Test B recall at the pool threshold | 0.312 | 0.250 |
| Test B FPR at the pool threshold | 0.043 | 0.027 |

The models other than TF-IDF are identical in both runs. Because the Test B scores of TF-IDF were computed with the earlier vocabulary before the rule was fixed, TF-IDF was evaluated on Phase 4 twice; no choice of model, feature, hyperparameter or threshold used Phase 4 data.

Files: `pool_oof_summary_archived.csv` (training pool, out-of-fold), `testB_metrics_display_archived.csv` and `testB_metrics_long_archived.csv` (Test B, with intervals), `testB_paired_vs_tfidf_archived.csv` (paired differences against the archived TF-IDF), `testA_rates_archived.csv` (Test A). Source: `dataset/experiments/archive_v1_tiebreak/`.
