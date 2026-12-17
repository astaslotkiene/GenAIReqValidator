
# GenAIReqValidator: data and results

Data and result files of the article

> A. Slotkienė, M. Čenys, Checkable requirements compliance validation with Graph RAG-based LLMs: a formal decision model and an industrial case study.

The article defines semantic, content and data compliance of a requirement as decision rules over the requirement and the context that graph retrieval-augmented generation (Graph RAG) retrieves from the domain documentation. A Graph RAG-based LLM assessed 31 industrial requirements of a VPN product in 34 configurations, each run twice, and two independent experts scored the same requirements. This repository contains the requirements, the scores of both experts and the result files of the 34 configurations. The section "Recomputing the measures" states which measures of the article follow from these files.

The result files were taken from the repository of the validation tool, commit 3e5a12c of 10 May 2026. The runs were made in the first half of 2026 with the models listed in Table 6 of the article.

## Contents

| Path | Content |
|---|---|
| `data/reqs_full.json` | The 31 requirements (REQ-1 to REQ-31) in the wording of their authors |
| `expert_scores/expert1_scores.json` | Scores of the first expert, the gold standard (the "expert scores" of the article) |
| `expert_scores/expert2_scores.json` | Scores of the second expert, used for the agreement between the experts |
| `results/results_*.json` | One result file per configuration (34 files) |
| `mr_checks.py` | Script that recomputes the tests of the metamorphic relations MR1 and MR2 |

## Requirements and expert scores

`data/reqs_full.json` maps each requirement identifier to the text of the requirement.

Each expert file gives, for every requirement, one scoring option for `Content compliance`, `Semantic compliance` and `Data compliance`. The scoring options of content and data compliance are pass, intermediate and failed, and those of semantic compliance are passes and failed. The spelling differs between the files as follows.

| Scoring option in the article | Expert files | Result files |
|---|---|---|
| pass (content and data compliance) | `Pass` | `Pass` |
| passes (semantic compliance) | `Passes` (first expert), `Pass` (second expert) | `Passes` |
| intermediate | `Intermediate` | `Intermediate` |
| failed | `Fail` | `Failed` |

The second expert also used `Intermediate` for semantic compliance, an option that the criterion does not define. The article counts these scores as failed.

## Result files

Each file `results/results_<name>.json` contains the following fields.

| Field | Content |
|---|---|
| `experiment` | Name of the configuration |
| `config` | Parameters of the configuration (see the next table) |
| `Setup Time (s)`, `Evaluation Time (s)`, `Total Time (s)` | Setup time (construction of the knowledge graph), evaluation time of the configuration and their sum |
| `graph_metrics` | `Total Nodes`, `Total Edges`, `Node Degree`, `Graph Density`, `Graph Connectivity` and `LLC Size` (size of the largest connected component) of the knowledge graph |
| `gold_standard` | For each criterion, the counts `TP`, `FP`, `FN`, `TN` and `Precision`, `Recall`, `F1` of the assessments against the scores of the first expert, with the non-compliant class as positive, as computed by the validation tool |
| `results` | One record per requirement, criterion and run (31 x 3 x 2 = 186 records) |

Parameters in `config`:

| Parameter | Meaning in the article |
|---|---|
| `chunk_size`, `overlap`, `new_after_n_chars` | Chunk size, overlap and soft limit, in characters |
| `synonyms_file` | Concept dictionary (14 concepts, or 26 concepts in the expanded version) |
| `remove_single_occurrence` | Entity removal |
| `extract_param_values` | Parameter-value extraction (present only where it is switched on) |
| `top_k` | Number of hits |
| `depth` | Search depth |
| `prompt_style` | Prompting technique |
| `runs` | Number of runs (2) |
| `skip_build` | `true` where the configuration reused an existing knowledge graph |

Fields of a record in `results`:

| Field | Content |
|---|---|
| `Requirement ID`, `Requirement` | Identifier and text of the requirement |
| `Criterion` | `content_compliance`, `semantic_compliance` or `data_compliance` |
| `Run` | 1 or 2 |
| `Assessment` | Compliance assessment returned for the criterion |
| `Evaluation` | Output of the LLM with the assessments and the reasons for the three criteria, which are assessed in one call |
| `Context` | Retrieved context as a list of text segments |
| `Faithfulness`, `Context Relevance`, `Answer Relevance`, `Retrieval Quality`, `Similarity Score` | RAG metrics of the assessment |
| `Requirement Eval Time (s)` | Evaluation time of the requirement |
| `Experiment`, `RAG` | Name of the configuration and the retrieval method (`Graph RAG`) |

Notes:

- `Node Degree` stores the number of edges divided by the number of nodes. The node degree of Section 3.3 of the article, the mean number of edges incident to a node, is twice this value.
- Where a configuration reused an existing knowledge graph (`skip_build` is `true`), the stored setup time is close to zero. The article reports setup times only for configurations that built their own graph.
- The predicate values that the article uses for rule adherence (Section 5.2) were annotated from the reasons in `Evaluation` of `results_baseline.json`. The annotation is not part of this repository.

## Result files and configurations of the article

| File (`results_<name>.json`) | Configuration |
|---|---|
| `baseline` | B0: chunk size 1,000, overlap 200, soft limit 800, dictionary with 14 concepts, five hits, search depth 1, tree-of-thoughts prompting |
| `chunk_300` to `chunk_900` | Chunk size 300 to 900 |
| `overlap_100`, `overlap_150` | Overlap 100 and 150 |
| `nac_600`, `nac_1000` | Soft limit 600 and 1,000 |
| `synonyms_expanded` | Expanded concept dictionary (26 concepts) |
| `rso_true` | Entity removal |
| `param_value_extraction` | Parameter-value extraction |
| `depth_2`, `depth_3`, `depth_4` | Search depth 2, 3 and 4 |
| `topk_3`, `topk_4`, `topk_6`, `topk_7` | Three, four, six and seven hits |
| `style_zero_shot`, `style_few_shot`, `style_chain_of_thought`, `style_cot_few_shot` | Zero-shot, few-shot and chain-of-thought prompting, and chain-of-thought prompting with worked examples |
| `depth3_chunk700`, `depth3_topk6`, `depth3_zero_shot`, `depth3_pvextract` | Search depth 3 combined with chunk size 700, six hits, zero-shot prompting or parameter-value extraction |
| `combined_optimal`, `combined_optimal_few_shot`, `combined_optimal_zero_shot` | C1 with tree-of-thoughts, few-shot and zero-shot prompting |
| `depth3_chunk700_topk6_zero_shot` | C2 |

## Recomputing the measures

Most measures of Section 3.3 of the article follow from the fields above. Coverage and rule adherence need material that is not part of this repository.

- Agreement with the expert scores compares `Assessment` with the score of the first expert for every requirement, criterion and run, which gives 62 assessments per configuration and criterion. An assessment or score other than pass or passes marks a non-compliant requirement.
- The human reference level is the agreement between the two expert files, computed with the same measures.
- The run-to-run agreement is the share of requirement-criterion pairs whose `Assessment` is identical in runs 1 and 2.
- Faithfulness and the descriptive RAG metrics are the stored fields. Coverage is computed from `Context` and the domain documents, which are not part of this repository.
- The sign tests, the cluster bootstrap and the cross-validated selection use only the assessments and the scores of the first expert. The bootstrap intervals and the cross-validated values depend on the random seed.
- Rule adherence needs the predicate values stated in the reasons (see the notes above).


## Availability of the validation tool

The source code of the validation tool is available from the authors on reasonable request.

## How to cite

Please cite the article given at the top of this page. The repository can be cited as

> A. Slotkienė, M. Čenys, GenAIReqValidator: data and results, GitHub repository, 2026, https://github.com/astaslotkiene/GenAIReqValidator.

## Terms of use

The requirements originate from an industrial partner. The files are provided for the verification and reproduction of the results of the article. Please contact the corresponding author about any other use.
