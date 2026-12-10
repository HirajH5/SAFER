# SAFER M02 — Context and Preference Understanding Model (v2)

## Model Details
- **Base Architecture**: `google/flan-t5-small` (with added `{` and `}` tokens warm-started from `[` and `]`)
- **Precision**: `bf16`
- **Training Data**: SCND v0.1 (`train=400`, `val=95`, `test=105`, `challenge=24`)
- **Task**: Map natural language travel request + UI context + system context + dialog history to SCND v0.1 JSON for SAFER Layer 2.

## Measured Evaluation Results
- **Best Validation Loss**: `0.1117`
- **Validation**: JSON valid `100.0%`, Schema valid `97.9%`, Intent Acc `89.5%`, Criterion Micro-F1 `0.4181`, Exact Pref Tuple F1 `0.3390`
- **Test**: JSON valid `100.0%`, Schema valid `96.2%`, Intent Acc `85.7%`, Criterion Micro-F1 `0.4945`, Exact Pref Tuple F1 `0.3077`
- **Context Challenge**: JSON valid `100.0%`, Schema valid `87.5%`, Intent Acc `58.3%`, Criterion Micro-F1 `0.5854`
- **Baselines (Test Criterion Micro-F1)**: Rule-based `0.2353`, TF-IDF + LR `0.6480`

## Limitations & Integration Notes
- Trained on authored synthetic SCND v0.1 data (`annotation_status: draft_not_independently_reviewed`).
- Must be paired with SAFER's deterministic SCND-to-SAFER adapter and rule-based fallback if JSON parsing or schema validation fails.
- Never generates routes or guarantees real-world safety.
