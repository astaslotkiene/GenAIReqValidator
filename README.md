# GenAIReqValidator: data and results

Data and result files of an experiment on requirements compliance validation with a Graph RAG-based LLM.

## Experiment

In the experiment, a Graph RAG-based LLM assessed 31 industrial requirements of a VPN product for semantic compliance, content compliance and data compliance. For each requirement, the validation tool retrieved context from a knowledge graph of the domain documentation with graph retrieval-augmented generation (Graph RAG) and returned a compliance assessment with its reasons for each of the three criteria. The requirements were assessed in 34 configurations, which differ in the construction of the knowledge graph, the retrieval of the context or the prompting technique, and each configuration was run twice. Two independent experts scored the same requirements.

This repository contains the requirements, the scores of both experts and the result files of the 34 configurations. The result files were taken from the repository of the validation tool, commit 3e5a12c of 10 May 2026. The runs were made in the first half of 2026.

## Contents

| Path | Content |
|---|---|
| `data/reqs_full.json` | The 31 requirements (REQ-1 to REQ-31) in the wording of their authors |
| `expert_scores/expert1_scores.json` | Scores of the first expert, the gold standard |
| `expert_scores/expert2_scores.json` | Scores of the second expert |
| `results/results_*.json` | One result file per configuration (34 files) |

## Requirements and expert scores

`data/reqs_full.json` maps each requirement identifier to the text of the requirement.

Each expert file gives, for every requirement, one scoring option for `Content compliance`, `Semantic compliance` and `Data compliance`. The scoring options of content and data compliance are pass, intermediate and failed, and those of semantic compliance are passes and failed. The spelling differs between the files as follows.

| Scoring option | Expert files | Result files |
|---|---|---|
| pass (content and data compliance) | `Pass` | `Pass` |
| passes (semantic compliance) | `Passes` (first expert), `Pass` (second expert) | `Passes` |
| intermediate | `Intermediate` | `Intermediate` |
| failed | `Fail` | `Failed` |

The second expert also used `Intermediate` for semantic compliance, an option that the criterion does not define.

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

| Parameter | Meaning |
|---|---|
| `corpus_paths` | Folder of the domain documents from which the knowledge graph is built |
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

- `Node Degree` stores the number of edges divided by the number of nodes. The mean number of edges incident to a node is twice this value.
- Where a configuration reused an existing knowledge graph (`skip_build` is `true`), the stored setup time is close to zero.

## Configurations

The file `results_baseline.json` holds the baseline configuration. Every other configuration differs from the baseline only in the parameters named in the table.

| File (`results_<name>.json`) | Configuration |
|---|---|
| `baseline` | Baseline with chunk size 1,000, overlap 200, soft limit 800, dictionary with 14 concepts, five hits, search depth 1 and tree-of-thoughts prompting, without entity removal and parameter-value extraction |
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
| `combined_optimal`, `combined_optimal_few_shot`, `combined_optimal_zero_shot` | Chunk size 400, overlap 100, soft limit 1,000, entity removal, six hits and search depth 2, with tree-of-thoughts, few-shot and zero-shot prompting |
| `depth3_chunk700_topk6_zero_shot` | Chunk size 700, search depth 3, six hits and zero-shot prompting |

## Not part of this repository

The domain documents and the source code of the validation tool are not part of this repository. The source code of the validation tool is available from the authors on reasonable request.

## Terms of use

The requirements originate from an industrial partner. The files are provided for the verification and reproduction of the results of the experiment. Please contact the authors about any other use.
