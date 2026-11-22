# Evaluation

Contains datasets, experiment runners and evaluation outputs.

## Purpose

- Compare rule-only, LLM-only and hybrid assessment modes.
- Measure precision, recall, false positives and false negatives.
- Record latency, memory use and escalation behaviour.
- Evaluate explanation clarity and evidence support.
- Preserve reproducible manifests and frozen final settings.

## Target structure

- `datasets/`: Dataset manifests and labels
- `runners/`: Repeatable evaluation commands
- `results/`: Machine-readable run outputs and reports
- `analysis/`: Aggregation and comparison scripts
- `rubrics/`: Explanation-quality criteria

Do not store private Gmail messages or sensitive participant data here.
