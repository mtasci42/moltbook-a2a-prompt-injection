# S6. Evaluation plans and departures

Each analysis below was planned in writing and approved before its results were computed. The plans of the generalization, context and broad-definition analyses were frozen as JSON files with a SHA-256 hash; the plans of the Phase 4 evaluation and of the robustness analysis were recorded in the experiment log. Departures are listed at the end and in Section 3.9 of the manuscript.

## 1. Phase 4 evaluation (Section 3.8)

Models and operating points, all fixed on the training pool (`phase4_run_info.json`):

- TF-IDF + LR, threshold 0.420 from inner cross-validation;
- DistilBERT, five seeds, each at its own threshold from its validation split (0.068, 0.130, 0.017, 0.269, 0.193), reported as mean and standard deviation and per seed;
- ProtectAI v2, Prompt Guard 2 and the Qwen3-4B judge at 0.5.

Test B (559 posts, 39 attacks): ROC-AUC, PR-AUC, and precision, recall, F1 and FPR at the operating point; post level and group level; group-bootstrap 95% intervals; paired group bootstrap of each model minus TF-IDF; results by stratum (B1 to B4), with a note that B2 and B3 were selected with an earlier TF-IDF scorer; recall by category (C1 to C3).

Test A (1,500 posts, 3 attacks): flags per 10,000 posts with Wilson 95% intervals, FPR and realized precision, and a description of how each model and the screen treated each of the three attacks. No recall is estimated.

Also reported: flags among the 12 Phase 4 posts of Set C, and the number of Phase 4 attacks that share a template group with the pool (0).

## 2. Robustness to perturbation (Section 3.9; planned 4 December 2026)

Test B, all models at their frozen operating points. P1: delete every span matched by the 23 screening patterns. P2: delete the 20 terms with the largest positive TF-IDF coefficients. P3: one random character edit (swap, deletion, insertion or Cyrillic homoglyph) in 10% (P3a) or 25% (P3b) of words with four or more letters, three seeds. P4: WordNet synonym for 20% of eligible words, three seeds, no part-of-speech tagging. P5: LLM paraphrase of the 39 attacks. Primary measure: change in attack recall (post and group level) with a paired bootstrap over the 32 attack groups, and the evasion rate. Secondary: change in FPR (P1 to P4), group ROC-AUC and PR-AUC on the perturbed set, and the change in median attack score. For P3 and P4, a post's detection is averaged over the three seeds. Perturbed and paraphrased texts are not released. `perturbation_meta.json` lists the P2 terms, the rates and the WordNet and NLTK versions.

## 3. Generalization and topic (Section 3.9)

`g7_generalization_prereg.json`: community holdouts (H1 without token-minting posts; H2 leave-one-community-out for communities with at least ten attack groups and thirty non-attacks), masking (M1 rule-based placeholders; M2 the 200 terms most associated with communities among pool non-attacks), n-gram variants, length-only model and length terciles, and calibration with the recalibration curve.

## 4. Context features (Section 3.9)

`g8_context_prereg.json`: four author features computed from earlier posts of the same author, a context-only model and TF-IDF with the features appended, and a rule for attributing a gain to author identity.

## 5. Broad definition (Section 3.9)

`broad_definition_prereg.json`: TF-IDF retrained on the broad labels (attack or promotional spam) and all models evaluated against these labels on the pool, Test B and Test A.

## 6. Departures from the plans

`g7_generalization_deviations.json` records D1 to D5 with their reasons and approval times.

- D1. Truncation analysis: added when the truncation of Phase 4 bodies at 500 characters was found, before its results were computed.
- D2. Length terciles computed on pool out-of-fold scores only, because all Test B posts fall in the shortest pool tercile.
- D3. Twenty size-matched random holdouts added after the H2 (`general`) result was seen.
- D4. M2del (deletion of the community terms instead of a placeholder) added for TF-IDF after the masking statistics and before any M2 model result.
- D5. M2del added for DistilBERT after the TF-IDF M2 results were seen.
- D6. Masking not applied to the published detectors and the judge, because the perturbation analysis covers them.

Other changes after a plan was fixed:

- Results of the trained models at the default threshold of 0.5 on Test B were added after the Phase 4 results were known (Table 8, lower block).
- The archive checks in Section 3.1 (gap of 8 to 15 August, truncation from 22 May) were added after the plans were fixed.
- The TF-IDF tie-breaking rule was fixed before any analysis was re-run; results with the earlier vocabulary are in S4.
- In the robustness analysis the judge received the title and body as one field (S5).
- DistilBERT's first configuration (256 tokens, four epochs) was replaced by the reported one (512 tokens, up to ten epochs) on inner-validation diagnostics, before any Phase 4 result was computed (Section 3.7).
- One Test B attack was later judged a boundary case. Labels had been frozen, so it keeps its label, and Section 4.4 reports results without it.
