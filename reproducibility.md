# Reproducibility Guide

## Purpose

This guide describes how to reproduce the complete experimental workflow for the constrained reinforcement learning framework for adaptive data quality governance.

## Recommended environment

- Python 3.11
- 16 GB RAM or more
- Multi-core CPU
- CUDA-capable GPU recommended for DQN training, but not required
- Sufficient storage for generated streams, transition logs, checkpoints, and figures

Install dependencies with either:

```bash
pip install -r requirements.txt
```

or:

```bash
conda env create -f environment.yml
conda activate adaptive-dq-governance
```

## Source datasets

Place the required source files in `data/raw/`.

Expected datasets:

- Bank Marketing;
- Diabetes 130-US Hospitals;
- Online Retail II;
- supporting healthcare identifier mapping, where required.

Do not commit restricted or third-party data unless redistribution is explicitly permitted.

## Execution order

Run all notebooks from the repository root in this order:

1. `01_Dataset_Profiling_and_Governance_Metadata.ipynb`
2. `02_Sequential_Stream_and_Controlled_Defect_Simulation.ipynb`
3. `03_Governance_Environment.ipynb`
4. `04_Static_Heuristic_and_Contextual_Bandit_Baselines.ipynb`
5. `05_Unconstrained_DQN.ipynb`
6. `06_Constrained_DQN_and_Safety_Shield.ipynb`
7. `07_Human_in_the_Loop_Governance.ipynb`
8. `08_Ablation_Robustness_and_Sensitivity_Analysis.ipynb`
9. `09_Final_Results_and_Publication_Figures.ipynb`

## Determinism

For reproducible runs:

- use the random seeds defined in the notebooks;
- keep dataset versions unchanged;
- retain the configured episode and batch ordering;
- do not modify defect-injection parameters between runs;
- record Python and package versions;
- preserve the generated experiment manifests;
- avoid mixing artifacts from different executions.

GPU operations may show small numerical differences across hardware and library versions. Report these differences when they materially affect rankings or statistical conclusions.

## Integrity checks

Every notebook should conclude with explicit integrity checks. Do not proceed when a required check fails.

The final workflow should verify:

- required source artifacts exist;
- result tables are non-empty;
- reward and constraint fields are populated;
- final tables and figures were written;
- artifact inventory and hashes were generated;
- all expected final outputs exist.

## Output locations

```text
outputs/
├── figures/
├── tables/
├── logs/
├── models/
└── final/
    ├── tables/
    ├── figures/
    ├── manuscript_text/
    └── metadata/
```

## Reproducibility records

Retain the following files with every experimental release:

- experiment configuration files;
- random seeds;
- training and validation histories;
- transition logs;
- model checkpoints;
- integrity-check tables;
- statistical-test results;
- artifact inventory;
- SHA-256 hashes;
- final reproducibility manifest.

## Clean rerun procedure

1. Create a new environment.
2. Clone the repository.
3. Place source datasets in `data/raw/`.
4. Remove old generated artifacts.
5. Execute notebooks in order.
6. Confirm every integrity check passes.
7. Compare the new manifest and table outputs with the archived release.
8. Document any expected hardware-dependent variation.

## Reporting changes

When changing algorithms, reward weights, constraints, reviewer assumptions, seeds, or datasets:

- increment the release version;
- update `CHANGELOG.md`;
- regenerate all final outputs;
- preserve earlier release artifacts;
- describe the change in the manuscript or supplementary documentation.
