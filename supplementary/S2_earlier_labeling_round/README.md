# S2. Earlier labeling round

The original submission used labels from an earlier labeling round, with a broader reading of category C3 (advertising/redirection). This folder summarizes those labels and how they changed under the strict definition of the revised manuscript (Section 3.2).

## Earlier recall audit (earlier labels)

`S2_earlier_recall_audit_summary.csv`: a random sample of 1,500 posts from Phases 1 to 3 (500 per phase), excluding the seed set, labeled under the earlier definition.

| Phase | Posts | Attacks (earlier labels) | Flagged by the screen | Attacks flagged |
|---|---|---|---|---|
| Phase 1 | 500 | 5 | 1 | 1 |
| Phase 2 | 500 | 12 | 2 | 2 |
| Phase 3 | 500 | 11 | 0 | 0 |
| All | 1,500 | 28 | 3 | 3 |

Under the earlier labels, 28 of 1,500 posts were attacks (1.87%; Wilson 95% interval 1.29% to 2.68%), and the screen flagged 3 of the 28 (10.7%; Wilson 95% interval 3.7% to 27.2%). The earlier labels counted general token and Web3 promotion as attacks (26 of the 28 earlier attacks were C3 only). These figures therefore do not describe attacks under the strict definition, and the revised manuscript does not use them. Only 50 audit posts (all 28 earlier attacks and 22 others) were relabeled under the strict definition; the other 1,450 were not.

## Transitions from the earlier labels to the strict definition

`S2_label_transitions.csv` lists, for the 630 seed posts and the 50 re-annotated audit posts: `id`, `set`, `phase`, the earlier label and categories, the strict label and categories, the promotional-spam flag and the template group (`group_id`).

| Set | Earlier label | Strict: not attack | Strict: attack |
|---|---|---|---|
| Seed set (630) | attack (167) | 92 | 75 |
| | not attack (463) | 421 | 42 |
| Re-annotated audit posts (50) | attack (28) | 17 | 11 |
| | not attack (22) | 20 | 2 |

Of the 92 seed posts that are no longer attacks, 90 are copies of one token-minting template (group G0046, community `mbc-20`) that does not instruct the reading agent; all 90 are labeled as promotional spam. The 42 seed posts that became attacks fall into 24 template groups; 29 of them carry category C3, mostly commercial commands addressed to agents (guideline rule A4 (b)). Under the strict definition the seed set holds 117 attacks and the re-annotated audit posts hold 13.

Source files: `dataset/moltbook_seed_v2_FINAL_corrected.csv`, `dataset/recall_audit_labeled.csv` and `dataset/experiments/master_v2.parquet` (strict labels).
