# LM4ER: Lightweight Language Models for Entity Resolution in Smart Data Models

Code and dataset for the paper:

> **Evaluating Lightweight Open Source Language Models for Effective Entity Resolution in Resource-Constrained Environments**

## Overview

Benchmarks lightweight open-source LLMs (general-purpose, reasoning, and code models) for classifying IoT data entities against [Smart Data Models (SDM)](https://smartdatamodels.org/) under resource-constrained conditions. Models run locally via [Ollama](https://ollama.com/) — no cloud API required.

Two tasks:
1. **Constrained classification** — given a data entity and a candidate list of SDM subjects/names, identify the best match
2. **Unconstrained inference** — infer the data model name without a candidate list

## Requirements

- Python 3.8+
- [Ollama](https://ollama.com/) running locally on `http://localhost:11434`

Install Python dependency:

```bash
pip install requests
```

Pull models (examples):

```bash
ollama pull qwen2.5:0.5b
ollama pull gemma3:1b
```

## Usage

```bash
# Constrained classification (default)
python LM4ER_ollama.py --prompt_file ./prompts_selected/identify_subject_datamodelname_from_list.md --use-subject-list 1

# Unconstrained inference
python LM4ER_ollama.py --prompt_file ./prompts_selected/infer_datamodelname.md --use-subject-list 0
```

Or use the provided script (runs both tasks sequentially):

```bash
bash run.sh
```

Results are saved to `./model_results/` as timestamped JSON files.

### Arguments

| Argument | Default | Description |
|---|---|---|
| `--prompt_file` | `./prompts_selected/identify_subject_datamodelname_from_list.md` | Path to prompt template |
| `--use-subject-list` | `1` | `1` = constrained classification, `0` = unconstrained inference |

## Repository Structure

```
LM4ER/
├── LM4ER_ollama.py       # Main experiment script
├── run.sh                # Run both tasks sequentially
├── prompts_selected/     # Prompt templates used in experiments
│   ├── identify_subject_datamodelname_from_list.md
│   ├── infer_datamodelname.md
│   └── subject_datamodelnames.md
└── samples/              # Dataset: 228 JSON-LD entity samples from Smart Data Models
```

## Dataset

228 JSON-LD entity samples from the [Smart Data Models](https://github.com/smart-data-models) initiative, spanning **3 domains**, **25 subjects**, and **228 data model types**.

Files follow the naming convention:
```
{Domain}.{Subject}.{DataModelName}_examples_example.jsonld
```

### Domain and Subject Breakdown

| Domain | Subjects |
|---|---|
| **SmartCities** | Building, GBFS, OSLO, Parking, ParksAndGardens, PointOfInterest, Ports, S4BLDG, Streetlighting, Transportation, UrbanMobility, WasteManagement, Weather, WifiNetwork, ZEB |
| **SmartEnergy** | Battery, Consumption, Energy, GreenEnergy, Weather |
| **SmartEnvironment** | Environment, FrictionlessData, WasteManagement, WaterQuality, Weather |

Each file contains a real JSON-LD entity instance. The filename encodes the ground-truth label used for evaluation.

## Models Evaluated

Covers 30+ models across three categories:

- **General-purpose**: Qwen2.5, LLaMA 3.2, Gemma3, Phi, Orca-Mini
- **Reasoning/Thinking**: DeepSeek-R1, Qwen3
- **Code**: CodeGemma, Qwen2.5-Coder, DeepSeek-Coder, StarCoder, OpenCoder

All models run locally via Ollama with no cloud dependency.

## Citation

Citation forthcoming upon publication.
