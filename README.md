# Constrained Reinforcement Learning for Adaptive Data Quality Governance

> An explainable human-in-the-loop framework for multi-domain enterprise data governance.

## Project highlights

- Constrained reinforcement learning for adaptive enterprise data quality governance.
- Dual-critic Deep Q-Network with an explicit governance-cost objective.
- Runtime safety shield for preventing unsafe governance actions.
- Explainable human-in-the-loop review with budget-aware escalation.
- Multi-domain evaluation using financial, healthcare, and retail datasets.
- Static, heuristic, contextual-bandit, and unconstrained-RL baselines.
- Ablation, robustness, sensitivity, and statistical analyses.
- Reproducible notebook-based experimental workflow.

## Overview

This repository contains the implementation, experimental workflow, and reproducibility artifacts for the study:

**Constrained Reinforcement Learning for Adaptive Data Quality Governance: An Explainable Human-in-the-Loop Framework and Multi-Domain Evaluation**

The framework formulates enterprise data quality governance as a constrained sequential decision problem. It learns adaptive governance actions from evolving data-quality conditions while accounting for operational utility, defect leakage, unnecessary quarantine, review burden, policy instability, and governance constraints.

The implementation combines:

1. a Gymnasium-compatible governance environment;
2. deterministic and heuristic governance policies;
3. contextual-bandit baselines;
4. unconstrained Deep Q-Learning;
5. constrained Deep Q-Learning with reward and governance-cost critics;
6. a runtime safety shield;
7. confidence-based human review;
8. multi-seed ablation and sensitivity evaluation.

## Research motivation

Enterprise data quality programs commonly depend on fixed validation rules and manually calibrated thresholds. These mechanisms can degrade when data distributions, defect profiles, governance priorities, or review capacity change.

This study investigates whether a constrained reinforcement learning policy can adapt governance decisions while preserving explicit operational safeguards and meaningful human oversight.

The governance agent selects among actions such as:

- accept;
- repair;
- quarantine;
- escalate;
- tighten threshold;
- relax threshold;
- retain the current policy.

The objective is to maximize usable data and operational value while minimizing defect leakage, unnecessary quarantine, review burden, unsafe decisions, and unstable policy changes.

## Main contributions

### Adaptive governance environment

A custom sequential environment represents data-quality metrics, drift, uncertainty, governance risk, review capacity, and recent governance history.

### Constrained reinforcement learning

A dual-critic architecture separately estimates operational reward and governance cost. A non-negative Lagrange multiplier adapts during training to balance utility and constraint satisfaction.

### Runtime safety shield

A governance shield blocks or replaces actions that violate predefined safety requirements before they are applied.

### Human-in-the-loop oversight

Low-confidence or high-risk decisions can be escalated to simulated expert review. The evaluation includes review budgets, disagreement, reviewer noise, oracle adjudication, and corrective overrides.

### Multi-domain evaluation

The framework is evaluated across financial, healthcare, and retail data using deterministic streams and controlled defect injection.

### Reproducible reporting

The workflow exports experiment manifests, transition logs, model checkpoints, integrity checks, statistical tests, publication tables, figures, and artifact hashes.

## Repository structure

```text
adaptive-data-quality-governance-rl/
├── notebooks/
├── data/
│   ├── raw/
│   ├── processed/
│   ├── streams/
│   └── metadata/
├── outputs/
│   ├── figures/
│   ├── tables/
│   ├── logs/
│   ├── models/
│   └── final/
├── docs/
├── images/
├── README.md
├── requirements.txt
├── environment.yml
├── reproducibility.md
├── CITATION.cff
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── CHANGELOG.md
```

## Experimental workflow

Run the notebooks in the following order:

| Stage | Notebook | Purpose |
|---:|---|---|
| 1 | `01_Dataset_Profiling_and_Governance_Metadata.ipynb` | Dataset profiling, schema checks, semantic missingness, and governance metadata |
| 2 | `02_Sequential_Stream_and_Controlled_Defect_Simulation.ipynb` | Deterministic stream construction and controlled defect injection |
| 3 | `03_Governance_Environment.ipynb` | Governance state, action, reward, constraints, and safety-shield implementation |
| 4 | `04_Static_Heuristic_and_Contextual_Bandit_Baselines.ipynb` | Static, heuristic, and contextual-bandit baselines |
| 5 | `05_Unconstrained_DQN.ipynb` | Unconstrained Deep Q-Network baseline |
| 6 | `06_Constrained_DQN_and_Safety_Shield.ipynb` | Dual-critic constrained DQN and runtime safety shield |
| 7 | `07_Human_in_the_Loop_Governance.ipynb` | Review escalation, expert feedback, and correction analysis |
| 8 | `08_Ablation_Robustness_and_Sensitivity_Analysis.ipynb` | Component ablations, multi-seed robustness, and sensitivity studies |
| 9 | `09_Final_Results_and_Publication_Figures.ipynb` | Consolidated tables, figures, rankings, integrity checks, and reproducibility manifest |

## Datasets

The evaluation uses three publicly available datasets:

| Domain | Dataset | Primary role |
|---|---|---|
| Financial services | Bank Marketing | Customer and campaign data-quality governance |
| Healthcare | Diabetes 130-US Hospitals | Clinical and administrative data-quality governance |
| Retail | Online Retail II | Transactional data-quality governance |

Raw third-party datasets are not redistributed unless their original licenses explicitly permit redistribution. See [`data/README.md`](data/README.md).

## Installation

### pip

```bash
git clone https://github.com/kallamrameshbabu/adaptive-data-quality-governance-rl.git
cd adaptive-data-quality-governance-rl
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Conda

```bash
conda env create -f environment.yml
conda activate adaptive-dq-governance
```

## Reproducing the experiments

1. Place source datasets in `data/raw/`.
2. Confirm filenames and paths expected by the first notebook.
3. Execute notebooks 1 through 9 in sequence.
4. Review the integrity-check table produced by every notebook.
5. Confirm that all final integrity checks are `True`.
6. Use the files under `outputs/final/` for manuscript tables, figures, and reproducibility records.

Detailed instructions are available in [`reproducibility.md`](reproducibility.md).

## Expected final artifacts

The reporting workflow produces:

- final method-comparison tables;
- domain-level results;
- constrained versus unconstrained RL comparisons;
- human-in-the-loop results;
- ablation and robustness summaries;
- statistical significance tables;
- publication-ready figures;
- a consolidated Excel workbook;
- manuscript-ready result statements;
- an artifact inventory with SHA-256 hashes;
- a reproducibility manifest;
- final integrity checks.

## Scope and limitations

The implementation evaluates adaptive governance under controlled sequential streams and simulated defects. Human review is modeled through configurable reviewer behavior rather than a prospective user study. The framework is intended as a research prototype and should not be deployed in production without domain-specific validation, security review, monitoring, and human accountability controls.

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). A journal citation and DOI should be added after publication.

## License

Source code and original documentation are released under the MIT License. Third-party datasets remain subject to their respective licenses and terms.

## Author

**Ramesh Babu Kallam**  
ORCID: [0009-0008-5220-1775](https://orcid.org/0009-0008-5220-1775)
