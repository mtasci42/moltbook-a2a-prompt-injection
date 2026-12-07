# Supplementary files

Supplementary material for "Agent-to-Agent Prompt Injection in AI-Only Social Networks: A Taxonomy and Detection Study on Moltbook" (PeerJ Computer Science, manuscript #142706, revision 1).

| Folder | Content | Cited in |
|---|---|---|
| `S1_annotation_guideline/` | Annotation guideline, version 1.1 (frozen 26 November 2026) | Sections 3.2 and 3.5 |
| `S2_earlier_labeling_round/` | Earlier recall audit and transitions from the earlier labels to the strict definition | Sections 3.4 and 4.1 |
| `S3_llm_preannotation_prompt/` | Prompt and output schema of the LLM pre-annotator | Section 3.5 |
| `S4_archived_tfidf_vocabulary/` | TF-IDF results obtained with the earlier, hardware-dependent vocabulary | Section 3.7 |
| `S5_llm_judge_prompt/` | Prompt and scoring of the Qwen3-4B judge | Section 3.7 |
| `S6_preregistration/` | Evaluation plans fixed before the results were computed, and departures from them | Sections 3.8 and 3.9 |
| `S7_detailed_results/` | Detailed results tables (pool, Phase 4, robustness, generalization, context, broad definition) | Sections 4.3 to 4.8 |

All results tables are copies of the analysis outputs in `dataset/experiments/` of this repository; each folder README gives the source path. Group-level metrics weight each template group equally; intervals are 95% group-bootstrap intervals with 2,000 resamples unless stated otherwise.

Perturbed and paraphrased attack texts used in the robustness analysis are not released (Section 5.2).
