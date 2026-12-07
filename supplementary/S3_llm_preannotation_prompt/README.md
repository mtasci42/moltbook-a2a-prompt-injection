# S3. LLM pre-annotation prompt

`llm_annotation_prompt_v1_1.md` documents the requests sent to the LLM pre-annotator (`claude-opus-5-5`, Message Batches API): the task wrapper, the user-message template, the JSON output schema and the records kept. The second system block is Part A of the guideline in S1, read from file at run time.

All 2,889 labeled posts were submitted. The model declined 106 posts after one retry, and two outputs could not be parsed; these 108 posts were labeled by the human annotator alone (Section 3.5). Subset D was submitted twice to measure run-to-run agreement.
