# MPT attributes

Data, results and prompts of the paper *Multimodal Physiology Toolbox: a unified waveform interpreter for cardiorespiratory physiomarker extraction and knowledge-graph-grounded summarisation* (Choudhary et al.).

This repository contains the attributes of the Multimodal Physiology Toolbox (MPT), but no source code:
- extracted physiomarker results;
- the physiomarker knowledge base and its knowledge graph;
- the raw generated patient clinical summaries;
- all prompts;
- per-report metrics and claim-level verdicts;
- LLM-judge outputs;
- figures and tables;
- pdf medical report;
- MPT Q&A transcription example.

A web-based interactive dashboard of the MPT toolbox will be made publicly available at https://mpt.kamaleswaran.com/.

All data derive from the 53 recordings of the [BIDMC PPG and Respiration dataset](https://physionet.org/content/bidmc/1.0.0/) (PhysioNet; Open Data Commons Attribution License v1.0). Records are named `bidmc01`–`bidmc53` as in the source dataset. The waveforms themselves are not redistributed here; download them from PhysioNet.

## Layout

| Folder | Contents |
|---|---|
| `physiomarkers/bidmc_physiomarker_tables/` | One summarised physiomarker table per record (`bidmcNN_physiomarkers.csv`). This is the input of every summary experiment. |
| `physiomarkers/rerun_noise_and_surrogates/` | Physiomarker tables re-extracted from clean waveforms, under additive noise at 10 and 0 dB SNR and under motion bursts (`clean`, `awgn10`, `awgn0`, `motion`), and with ECG and RESP removed (`ppg_only`, surrogate validity). |
| `physiomarkers/feature_inventory/` | Per record: channels, timing and the full list of physiomarker and feature columns (200 physiomarkers, 1,340 features). |
| `physiomarkers/window_fiducials/` | Fiducial points used for the 30-s window agreement (NumPy `.npz`). |
| `physiomarkers/validity/` | Agreement of MPT heart, pulse and respiratory rate with the monitor and with manual breath annotations (per record, per 30-s window and summary), and surrogate validity. |
| `physiomarkers/physiomarker_list.csv`, `feature_count.json`, `runtime_*` | Physiomarker list (series or recording-level); feature count; runtime and memory per record. The validation status of each physiomarker (Supplementary Table S2) is in `tables/scirep_validation_status.csv`. |
| `knowledge_base/` | Physiomarker knowledge base, v1.0.0 (main experiments) and v1.0.1 (QTc card describes the Fridericia correction; used for the ablation). Also the compiled knowledge graph of each version (node and edge lists) and the plain-text rendering of each KB used in prompts. |
| `generated_summaries/<experiment>/<model>/<strategy>/<record>_r<run>.json` | Raw generated summaries (see "Summary files" below). |
| `generated_summaries/prototype_v1/` | Original prototype outputs: GPT-4o and GPT-4o-mini, five runs per record, Markdown. |
| `generated_summaries/examples_bidmc05/` | All strategies for one record, as Markdown, with the data summary they were given. |
| `prompts/templates/` | System and user prompt of every strategy and of the LLM judge, with placeholders. |
| `prompts/rendered/<experiment>/<strategy>/<record>.json` | The exact prompt sent for each record and strategy, re-rendered from the stored inputs and checked against them. Prompts do not depend on the model. |
| `evaluation/report_metrics/` | Per-report metrics of every experiment (erroneous-claim rate, status accuracy, value accuracy, key-vital recall, error counts by type, and so on). |
| `evaluation/claim_level_verdicts/` | One row per atomic claim: feature, stated value and status, reference value and status, and the verdict of the claim checker. |
| `evaluation/end_to_end/` | Input-level physiomarker errors and key-vital status agreement for the waveform-noise experiment. |
| `evaluation/judge/` | Blinded LLM-judge results: per bullet and per report for gpt-oss-120b and Qwen3-32B, inter-judge agreement, and the raw judge outputs (`raw/<judge>/`). |
| `evaluation/retrieval/` | Retrieval recall of feature and rule cards per record and in summary. |
| `figures/` | Figs 2–5 and Supplementary Figs S1–S2 (PDF, PNG and, where available, SVG). |
| `tables/` | Source data of the tables (CSV) and their LaTeX renderings. `tables/numbers/registry.json` holds every number quoted in the paper. |
| `models.csv` | LLMs used: Ollama model-weight digests and OpenAI snapshot names. |
| `CHECKSUMS.sha256` | SHA-256 of every file. |
| `medical_report.pdf` | pdf medical report. |
| `MPT QA Transcript.pdf` | MPT Q&A transcription example. |

## Experiments

| Folder | Experiment |
|---|---|
| `main` | Main comparison: 6 LLMs × 5 grounding strategies × 53 records, temperature 0, plus the no-LLM template (Table 2, Fig. 4) |
| `ablation` | Information-matched ablations and RAG variants: 4 open-weight LLMs × 7 arms × 53 records (Table 2, lower block; Table S10) |
| `pert_cf_hr`, `pert_cf_rr`, `pert_artifact`, `pert_drop_resp_abp` | Perturbation tests: counterfactual heart rate, counterfactual respiratory rate, injected implausible values, and RESP and ABP removed (Fig. 3) |
| `e2e_clean`, `e2e_awgn10`, `e2e_awgn0`, `e2e_motion` | End-to-end waveform noise (Table S6) |
| `stability` | Run-to-run stability at temperature 0.7, three runs (Table S5) |
| `main_kag_ollama040_check` | Check of the Ollama version change for the open-weight KAG summaries (Methods) |

Strategies:
- `zero`: no reference knowledge.
- `static`: the original MPT prompt with reference ranges; the prototype used the same prompt.
- `rag`: hybrid BM25 and dense retrieval.
- `cag`: the whole knowledge base in the prompt.
- `kag`: knowledge-graph facts.
- `template`: no LLM.

Ablation arms:
- `static_status`: static prompt plus a deterministic status column.
- `kag_no_rules`: KAG without pattern findings.
- `rag_bm25`: BM25-only retrieval.
- `rag_rules`: hybrid retrieval plus rule queries.

The prompts of `stability` and `main_kag_ollama040_check` are identical to those of `main`, so they are not repeated under `prompts/rendered/`.

## Summary files

Each JSON file in `generated_summaries/` has these fields:

| Field | Contents |
|---|---|
| `report` | The generated summary (Markdown). KAG and template reports end with the evidence table. |
| `meta` | KB version, number of facts, findings and quality flags, model version, token counts, latency and, for RAG, the retrieved document IDs |
| `data_summary` | The patient data summary given to the model |
| `facts`, `findings` | Facts [F#] and pattern findings [P#] of the knowledge-graph reasoner for this input |
| `record`, `run`, `model_spec`, `strategy`, `experiment`, `temperature`, `seed` | Run identifiers |
| `perturbation` | The perturbation applied, if any |
| `input_row` | The (perturbed) physiomarker row that the summary was generated from |

## Notes

- Summaries are research outputs, not clinical advice. They were generated from de-identified public data and were not reviewed by clinicians.
- Reference ranges in the knowledge base are adult resting ranges; see the paper for their limitations.
- The claim-level verdicts come from a rule-based claim parser; see the paper for its limitations.

## Citation

Please cite the paper (citation to be added on publication) and the BIDMC dataset (Pimentel et al., *IEEE Trans. Biomed. Eng.* 64(8), 1914–1923, 2017; Goldberger et al., *Circulation* 101(23), e215–e220, 2000).
