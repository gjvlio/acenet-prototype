# ACENet Prototype

Prototype implementation workspace for an affective computing project based on the Electronics (MDPI) paper linked by the project owner:

- https://www.mdpi.com/2079-9292/14/22/4420

This repository is currently data-centric: it stages datasets and pretrained artifacts needed to reproduce or extend experiments, while modeling and training scripts are still in-progress.

## Project Status

This is an early prototype.

- Included now:
	- Raw emotion datasets under `raw/`
	- MELD feature/model artifacts under `raw/MELD/MELD-Features-Models/`
	- Placeholder structure for reusable models under `models/`
	- Project documentation under `main/`
- In progress:
	- Unified data preprocessing pipeline
	- Training and evaluation scripts
	- Reproducible experiment configs

## Repository Layout

```text
acenet-prototype/
|- main/
|  |- README.md
|- models/
|- raw/
|  |- CREMA-D/
|  |- MELD/
|  |  |- MELD-Features-Models/
|  |  |  |- MELD.Features.Models/
|  |  |  |  |- features/
|  |  |  |  |- models/
|  |  |  |  |- README.txt
|  |  |- MELD-RAW/
|  |     |- MELD.Raw/
|  |- SAVEE/
```

## Data Assets Included

### 1) CREMA-D (`raw/CREMA-D/`)

- Contains `.flv` clips with emotion-labeled acted speech.
- Useful for visual/audio emotion modeling.

### 2) MELD (`raw/MELD/`)

- `MELD-RAW/MELD.Raw/` includes conversation-level CSV metadata and split folders.
- `MELD-Features-Models/MELD.Features.Models/features/` includes serialized feature files (`.p`, `.pkl`).
- `MELD-Features-Models/MELD.Features.Models/models/` includes pretrained weight files (`.hdf5`).

### 3) SAVEE (`raw/SAVEE/`)

- Contains `.wav` audio files for speech emotion recognition.

## Scope and Intent

The intent of this repository is to provide a practical prototype scaffold for:

- Multimodal emotion analysis experiments
- Data organization and artifact management
- Fast iteration toward paper-inspired baselines

It is not yet a finalized, turn-key reproduction package.

## Quick Start

Because this prototype currently focuses on dataset and artifact staging, the immediate workflow is:

1. Validate dataset availability and structure under `raw/`.
2. Inspect MELD feature and weight artifacts in the `MELD.Features.Models` subtree.
3. Add experiment code under `models/` and supporting scripts in the project root as needed.

## Recommended Next Steps

To mature this prototype into a reproducible implementation:

1. Add `requirements.txt` (or `environment.yml`) and pin dependency versions.
2. Add a data indexing script to build a unified manifest across CREMA-D, MELD, and SAVEE.
3. Add a baseline training script with deterministic seeds and saved configs.
4. Add an evaluation script that reports standard emotion metrics (for example, weighted and macro F1).
5. Add experiment logs and model cards for each run.

## Reproducibility Notes

- Keep train/validation/test partitions dataset-specific and fixed.
- Avoid leakage across speakers/sessions when combining datasets.
- Track exact preprocessing settings used for each experiment.

## Ethical and Licensing Notes

- Respect each dataset's original license and usage restrictions.
- This repository does not claim ownership of third-party datasets.
- Ensure any downstream usage complies with consent/privacy terms of source datasets.

## Citation

If you use this prototype in research, cite:

1. The original paper this prototype is based on: https://www.mdpi.com/2079-9292/14/22/4420
2. The original datasets and accompanying papers (CREMA-D, MELD, SAVEE) according to their official citation guidance.

## Disclaimer

This repository is a research prototype for experimentation and learning. Results may differ from published numbers until the full training/evaluation pipeline is completed and fully documented.
