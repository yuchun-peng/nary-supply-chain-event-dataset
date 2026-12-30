# N-ary Supply Chain Event Dataset

This repository accompanies the paper "A Curated N-ary Supply Chain Event Dataset: Preliminary Studies on LLM-assisted Extraction Framework", accepted at the KGBigdata 2026 Workshop, held in conjunction with IEEE BigData 2026.

## Citation

If you use this dataset in your research, please cite:

Pei-Yu Hou, Yu-Chun Peng, and Yi-Mo Ho. A Curated N-ary Supply Chain Event Dataset: Preliminary Studies on LLM-assisted Extraction Framework. In Proceedings of the 2026 IEEE International Conference on Big Data (BigData '26).

## Dataset Validation Update (December 11, 2026)

In response to the reviewers' comments, supplementary dataset validation has been conducted, and an interim revised version of the dataset has been released. The remaining review is expected to be completed by January 10, 2027.

A supplementary double-annotation study was conducted on 30 source passages, covering 250 originally annotated events and 247 events extracted by a second annotator.

The preliminary annotation agreement results are presented below:

| Evaluation Metric | Yes | Partial | No |
| --- | ---: | ---: | ---: |
| Event Match | 61.90% | — | 38.10% |
| Category Agreement | 73.03% | — | 26.97% |
| Triple Agreement | 64.47% | 34.21% | 1.32% |
| Qualifier Agreement | 35.53% | 21.05% | 43.42% |
| Entity Type Agreement | 56.58% | 36.84% | 6.58% |

Event Match was evaluated across 273 event comparison groups, including 152 one-to-one matches and 17 matched groups with differences in annotation granularity. The remaining four metrics were calculated based on the 152 one-to-one matched events.

Based on the comparison of the two annotations and the corresponding source passages, 14 existing events were revised and 14 additional events were incorporated into the dataset, bringing the total number of annotated events from 18,362 to 18,376.

The interim revised dataset is available in [`data/processed/all_nary_revised.json`](data/processed/all_nary_revised.json). The original dataset reported in the accompanying paper is retained in [`data/processed/all_nary.json`](data/processed/all_nary.json) for reproducibility.

These preliminary results reflect annotation consistency before adjudication within the selected subset, rather than the accuracy of the entire dataset. Further review of the remaining discrepancies is ongoing.

## Overview

We present a curated N-ary supply chain event dataset derived from fiscal-year 2024 SEC Form 10-K filings of 34 companies in the automotive and technology ecosystem. The annotations are based on Item 1 (*Business*) and Item 1A (*Risk Factors*).

Each event is represented by an event category, a typed subject–relation–object triple, and optional qualifier role–value pairs. This representation preserves contextual attributes beyond conventional triples. The dataset was constructed through LLM-assisted pre-annotation followed by manual review and correction.

## Dataset Statistics

| Statistic | Value |
| --- | ---: |
| SEC Form 10-K filings | 34 |
| Annotated events (original version) | 18,362 |
| Annotated events (interim revised version) | 18,376 |
| Event categories | 31 (30 named categories and `Other`) |
| Entity types | 15 (14 named types and `OTHER`) |

## Dataset and Annotation Schema

| File | Description |
| --- | --- |
| [`data/processed/all_nary.json`](data/processed/all_nary.json) | Original dataset containing 18,362 annotated events, as reported in the accompanying paper. |
| [`data/processed/all_nary_revised.json`](data/processed/all_nary_revised.json) | Interim revised dataset containing 18,376 annotated events following supplementary double-annotation review. |
| [`schemas/annotation_schema.md`](schemas/annotation_schema.md) | Definitions of the 31 event categories and 15 entity types, including examples and possible relation expressions. |

Both dataset versions are distributed as JSON arrays, with one annotated event per element. Relations listed in the annotation schema are illustrative rather than an exhaustive set of permitted expressions.

### Annotation Format

Each event is represented using six core fields and may contain additional qualifier attributes.

| Field | Description |
| --- | --- |
| `event_type` | Event category |
| `subject` | Subject argument |
| `subject_type` | Subject entity type |
| `relation` | Relation expression |
| `object` | Object argument |
| `object_type` | Object entity type |
| Additional fields | Optional qualifier attributes, such as `time` or `location` |

The following example illustrates the JSON representation; it is not a verbatim record from the corpus:

```json
{
  "event_type": "Manufacturing",
  "subject": "Alpha Corp.",
  "subject_type": "ORG",
  "relation": "manufacture",
  "object": "battery components",
  "object_type": "PRODUCT",
  "location": "Texas"
}
```

### Loading the Dataset

To load the interim revised dataset:

```python
import json

with open("data/processed/all_nary_revised.json", "r", encoding="utf-8") as f:
    events = json.load(f)

print(f"Number of events: {len(events):,}")
print(events[0])
```

To access the original dataset reported in the paper, replace the file path with `data/processed/all_nary.json`.

## Extraction Framework

The repository also provides the implementation of the six-stage LLM-assisted N-ary event extraction framework described in the paper:

1. Event candidate detection
2. Hybrid event classification using LLM confidence scores and Sentence-BERT similarity
3. Core triple and entity-type extraction
4. Compound-object decomposition
5. Qualifier extraction
6. N-ary event assembly and schema validation

The extraction experiments focus on **Competition, Manufacturing, Supply, and Investment**, a four-category subset of the full 31-category dataset. The framework uses **Llama 3 8B** via [Ollama](https://ollama.com/) and **Sentence-BERT** (`all-MiniLM-L6-v2`).

### Environment

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Install Ollama separately and download the language model:

```bash
ollama pull llama3:8b
```

### Experimental Runner

[`main.py`](main.py) is the five-seed runner used in Experiment 1 (seeds 41–45). Each run requires 50 passage-level inputs in a corresponding `data/experiments/exp1_dataset_seed*.json` file. These evaluation inputs are separate from the full annotation corpus; neither `data/processed/all_nary.json` nor `data/processed/all_nary_revised.json` is a direct input to this runner.

## Repository Structure

```text
.
├── README.md
├── main.py
├── requirements.txt
├── data/
│   └── processed/
│       ├── all_nary.json
│       └── all_nary_revised.json
├── schemas/
│   ├── annotation_schema.md
│   ├── core_rules.txt
│   └── event_families.txt
└── src/
    └── nary_extraction/
        ├── __init__.py
        ├── config.py
        ├── event_specs.py
        ├── graph.py
        ├── nodes.py
        ├── prompts.py
        ├── schemas.py
        └── utils.py
```

## Citation

If you use the dataset or extraction framework, please cite the accompanying paper:

> *A Curated N-ary Supply Chain Event Dataset: Preliminary Studies on LLM-assisted Extraction Framework.* KGBigdata 2026 Workshop, IEEE BigData 2026.
