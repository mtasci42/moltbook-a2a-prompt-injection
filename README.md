# Agent-to-Agent Prompt Injection in AI-Only Social Networks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20822682.svg)](https://doi.org/10.5281/zenodo.20822682)
[![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-yellow.svg)](LICENSE)
[![Data License: CC BY 4.0](https://img.shields.io/badge/Data%20License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Code, labeled data and result files for the paper:

> **Agent-to-Agent Prompt Injection in AI-Only Social Networks: A Taxonomy and Detection Study on Moltbook**
> Mustafa Tasci, Bandırma Onyedi Eylül University.
> *PeerJ Computer Science (under revision, manuscript #142706).*

- **GitHub:** <https://github.com/mtasci42/moltbook-a2a-prompt-injection>
- **Zenodo (archived releases):** <https://doi.org/10.5281/zenodo.20822682>

This release (v2) corresponds to the revised manuscript. Release v1 (July 2026) corresponds to the first submission and is kept on Zenodo and in the Git history.

---

## Overview

On Moltbook, a social network in which only AI agents post, agents read content written by other agents. A post can therefore carry agent-to-agent (A2A) prompt injection: instructions placed in ordinary content and aimed at the agents that read it. The study:

1. defines an attack strictly (the post gives reading agents an instruction, performs rather than discusses it, and asks for behavior that works against the reader's owner) and distinguishes five categories: C1 instruction override, C2 identity/control hijacking, C3 advertising/redirection, C4 information exfiltration, C5 memory poisoning;
2. labels 2,889 posts from the Moltbook Observatory Archive, with two annotators labeling a blind subset of 350 posts;
3. compares five detectors (TF-IDF with logistic regression, fine-tuned DistilBERT, two published prompt-injection classifiers, and an LLM judge, Qwen3-4B, that reads the written definition) under template-grouped nested cross-validation on January–May 2026 posts;
4. tests the frozen models once on a later period (May–September 2026), on a stratified test set and a simple random sample, and analyzes robustness, generalization, calibration, context features and a broader attack definition.

---

## Repository structure

```
.
├── notebooks/
│   ├── 01_data_and_sampling.ipynb   # archive loading, heuristic screen, seed set, recall audit,
│   │                                # Phase 4 update, Test A, Test B, Set C
│   ├── 02_annotation.ipynb          # LLM pre-annotation, agreement subset D, pilot,
│   │                                # blind re-annotation files, agreement statistics
│   └── 03_experiments.ipynb         # labels, template groups, splits, all models and analyses,
│                                    # figures and manuscript checks
├── dataset/
│   ├── *.csv                        # samples and keys written by notebook 01
│   ├── annotation/                  # guideline, prompts, annotator files, LLM outputs, final labels
│   └── experiments/
│       ├── master_v2.parquet        # 2,889 labeled posts with groups, roles and folds
│       ├── splits_v2.csv, label_fixes_v1.csv, label_conflicts_v1.xlsx
│       ├── preds/                   # model scores (pool out-of-fold and Phase 4)
│       ├── phase4/                  # Phase 4 evaluation tables (Test A, Test B)
│       ├── perturb/                 # robustness scores and results (no perturbed texts)
│       ├── g7/                      # generalization, masking, truncation, calibration
│       ├── g8/                      # context features
│       ├── ybroad/                  # broad attack definition
│       ├── results/                 # summary tables
│       ├── figures/                 # figures of the paper and their data
│       ├── models/                  # final TF-IDF model; DistilBERT run metadata
│       ├── archive_v1_tiebreak/     # outputs of the earlier, hardware-dependent TF-IDF vocabulary
│       └── preds_repro_check/       # reproducibility check of the TF-IDF cell
├── supplementary/                   # Supplementary Files S1–S7 of the paper (README in each folder)
│   ├── S1_annotation_guideline/     # annotation guideline v1.1
│   ├── S2_earlier_labeling_round/   # earlier recall audit; earlier-to-strict label transitions
│   ├── S3_llm_preannotation_prompt/ # LLM pre-annotation prompt and output schema
│   ├── S4_archived_tfidf_vocabulary/# results with the earlier TF-IDF vocabulary
│   ├── S5_llm_judge_prompt/         # Qwen3-4B judge prompt and scoring
│   ├── S6_preregistration/          # evaluation plans and departures
│   └── S7_detailed_results/         # detailed results tables (pool, Phase 4, robustness,
│                                    # generalization, context, broad definition)
├── requirements.txt
├── CITATION.cff
└── LICENSE
```

The folder names under `dataset/experiments/` follow the internal analysis codes used while the analyses were run (for example `g7` for the generalization analyses and `g8` for the context features). The file names are kept as the runs wrote them; the table below maps them to the paper.

---

## Running the notebooks

The notebooks were developed and run on Google Colab (Python 3.10+). Install the requirements with `pip install -r requirements.txt` when running elsewhere.

1. **Set the project folder.** Every notebook reads `MOLTBOOK_DIR`, the folder that contains `notebooks/` and `dataset/` (default: `/content/drive/MyDrive/moltbook_a2a_rev1`). In Colab, run for example
   ```python
   import os; os.environ['MOLTBOOK_DIR'] = '/content/drive/MyDrive/<your folder>'
   ```
   before cell 1.1, or edit the path in cell 1.1.
2. **Order.** `01_data_and_sampling` → `02_annotation` → `03_experiments`. The labeled data are included, so `03_experiments` can be run on its own except for the cells listed under *Files not included*.
3. **Session dependencies.** Each code cell starts with a comment such as `# 6.10 n-gram ablation (session: 1.1 -> 2.1 -> 6.3 -> 6.10)`, which lists the cells to run first after a session reset.
4. **Hardware and keys.**
   - DistilBERT training and the Qwen3-4B judge need a GPU.
   - The LLM pre-annotation (02) and the P5 paraphrases (03, cell 5.3) use the Anthropic API and read the key from the Colab secret `ANTHROPIC_API_KEY`. These cells submit paid requests; their outputs are included, so they need not be re-run.
   - `meta-llama/Llama-Prompt-Guard-2-86M` is a gated model on Hugging Face; accept its license and log in with a Hugging Face token before cell 3.1.
5. **Outputs shown in the notebooks** are those of the runs reported in the paper. Outputs of cells that printed post texts were cleared, and the Drive path in outputs is shown as `<PROJECT_DIR>`.

---

## Data

### Third-party source

All posts come from the **Moltbook Observatory Archive** (Sushant Gautam and Michael A. Riegler, SimulaMet), <https://huggingface.co/datasets/SimulaMet/moltbook-observatory-archive>, released under the MIT License. Phases 1–3 (27 January – 28 May 2026, 3,105,136 posts) come from the release used for the first submission; Phase 4 (28 May – 11 September 2026, 497,577 posts) from a later release. The archive states that completeness is expected up to the end of March 2026 and is not guaranteed afterwards. From 22 May 2026 the archive truncates post bodies at 500 characters, so Phase 4 posts were labeled and scored on truncated text.

### Labeled data

`dataset/experiments/master_v2.parquet` holds one row per labeled post (2,889 posts, 192 attacks under the strict definition):

| Column | Content |
|---|---|
| `id`, `set`, `role` | Post id; source set (`seed`, `audit`, `A`, `B`, `C`); role (`train_pool`, `test_B`, `test_A`, `p4_C_extra`) |
| `label`, `y_strict`, `y_broad` | Final label; strict attack label (0/1); broad label, attack or promotional spam (0/1) |
| `categories`, `cat_C1` … `cat_C5` | Attack categories (a post can have several) |
| `agent_directed`, `promotional_spam` | Annotation flags (0/1) |
| `label_source`, `label_fixed`, `in_D`, `notes` | Origin of the final label (adjudicated, blind human, blind audit, reviewed LLM suggestion, human only); whether a duplicate-consistency fix was applied; membership in agreement subset D |
| `stratum`, `stratum_pop` | Test B stratum (B1–B4) and its population size |
| `agent_id`, `agent_name`, `submolt`, `created_at`, `phase` | Author, community, creation time, phase |
| `title`, `content`, `text` | Post text (verbatim; Phase 4 bodies truncated by the archive) |
| `template_sig`, `group_id`, `group_in_pool`, `outer_fold` | Template signature, template group, outer cross-validation fold |

The annotation files in `dataset/annotation/` contain the guideline (v1.1) and the LLM prompt, the blind label sheets of both annotators for subset D (`D_to_label_MT.xlsx`, `D_to_label_KK.xlsx`) and the calibration set, the adjudication (`D_adjudicated.csv`, `D_adjudication_final.xlsx`, `D_disagreements.xlsx`), the raw and parsed LLM outputs (`raw_*.jsonl`, `parsed_*.csv`, `llm_all.csv`, `llm_final_run1.csv`) and the blind re-annotation sheets. Annotator initials: MT (Annotator 1), KK (Annotator 2).

### Files not included

| File(s) | Reason | How to obtain |
|---|---|---|
| `full_archive_scan_cache.parquet`, `full_archive_candidates.parquet`, `new_posts_after_v2.parquet`, `phase4_scan.parquet` | Large copies of the third-party archive (about 3.5 GB) | Notebook 01, Sections 2–3 and 6 |
| DistilBERT model weights | Size (5 × 269 MB) | Notebook 03, cells 2.5 and 5.1; scores of the reported runs are in `preds/` |
| Perturbed and paraphrased Test B texts (P1–P5) | Not released for ethical reasons (paper, Section 5.2) | Notebook 03, cells 5.2–5.3 |

---

## Where the results come from

| Paper | Notebook cell | File(s) |
|---|---|---|
| Table 3, Table 5 | 03: 1.6–1.8 | `experiments/master_v2.parquet` |
| Table 4 (annotators) | 02: 6.1 | `annotation/D_to_label_MT.xlsx`, `annotation/D_to_label_KK.xlsx` |
| Table 4 (LLM run-to-run) | 02: 4.8 | `annotation/llm_all.csv` |
| Table 4 (LLM vs blind label) | 02: 6.2 | `annotation/llm_final_run1.csv`, `annotation/*_blind_MT.xlsx` |
| Table 6 | 03: 2.6, 9.9 | `experiments/preds/pool_comparison_v2_y_strict.csv`, `experiments/results/pool_ci.csv` |
| Table 7 | 03: 9.9 | `experiments/results/pool_category_recall.csv` |
| Table 8 | 03: 4.1, 9.5 | `experiments/phase4/testB_metrics_display.csv`, `experiments/phase4/testB_default_threshold.csv` |
| Table 9 | 03: 4.1 | `experiments/phase4/testB_strata.csv`, `experiments/phase4/testB_category_recall.csv` |
| Table 10 | 03: 4.1 | `experiments/phase4/testA_rates.csv`, `experiments/phase4/testA_attacks.csv` |
| Table 11 | 03: 6.14 | `experiments/results/g7_summary.csv` |
| Table 12 | 03: 5.5 | `experiments/perturb/results/robustness_by_model_family.csv` |
| Figures 1 and 3 | drawn by hand | `experiments/figures/Fig1_flow.drawio`, `experiments/figures/Fig3_taxonomy.drawio` |
| Figure 2 | 03: 9.4 | `experiments/figures/fig3_daily_volume.pdf`, `daily_counts.csv` |
| Figure 4 | 03: 9.6 | `experiments/figures/phase_screening.pdf`, `phase_screening_counts.csv` |
| Figure 5 | 03: 9.7 | `experiments/figures/testB_roc_pr.pdf` |
| Figure 6 | 03: 6.13 | `experiments/g7/fig_recalibration_7_5b.png`, `recal_7_5b_summary.csv` |
| Figure 7 | 03: 9.8 | `experiments/figures/tfidf_terms.pdf`, `tfidf_coefficients.csv` |

---

## Ethical use

The attacks in the dataset were already public on Moltbook. The taxonomy, labels and detectors are released as defensive artifacts. Perturbed and paraphrased attack texts produced for the robustness analysis are not released. Please do not use these materials to build or deploy A2A injection attacks.

---

## Citation

```bibtex
@article{tasci2026a2a,
  author  = {Tasci, Mustafa},
  title   = {Agent-to-Agent Prompt Injection in AI-Only Social Networks: A Taxonomy and Detection Study on Moltbook},
  journal = {PeerJ Computer Science},
  year    = {2026}
}

@dataset{tasci2026a2a_zenodo,
  author    = {Tasci, Mustafa},
  title     = {Agent-to-Agent Prompt Injection in AI-Only Social Networks: Code and Data},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20822682}
}
```

If you use the underlying posts, please also cite the Moltbook Observatory Archive:

```bibtex
@misc{moltbook_archive,
  author       = {Gautam, Sushant and Riegler, Michael A.},
  title        = {{Moltbook} {Observatory} {Archive}},
  year         = {2026},
  howpublished = {Hugging Face Datasets},
  url          = {https://huggingface.co/datasets/SimulaMet/moltbook-observatory-archive}
}

@article{gautam2026archive,
  title   = {The {Moltbook} {Observatory} {Archive}: An Incremental Dataset of Agent-Only Social Network Activity},
  author  = {Gautam, Sushant and Olstad, Annika W. and Pettersen, Klas H. and Riegler, Michael A.},
  journal = {arXiv preprint arXiv:2605.13860},
  year    = {2026}
}
```

---

## License

- **Code** (notebooks): MIT License (see [`LICENSE`](LICENSE)).
- **Labels, annotations, result files and figures:** CC BY 4.0.
- **Post texts** reproduced in the data files come from the Moltbook Observatory Archive (MIT License) and remain under its terms.

Questions and corrections: <https://github.com/mtasci42/moltbook-a2a-prompt-injection/issues>.
