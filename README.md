# Constrained Reinforcement Learning for Adaptive Data Quality Governance

> **An Explainable Human-in-the-Loop Framework for Multi-Domain Enterprise Data Governance**

---

## Overview

This repository contains the implementation, experimental workflow, and reproducibility artifacts accompanying the research paper:

**Constrained Reinforcement Learning for Adaptive Data Quality Governance: An Explainable Human-in-the-Loop Framework and Multi-Domain Evaluation**

The project introduces a governance-oriented reinforcement learning framework that autonomously adapts enterprise data quality policies while satisfying operational governance constraints. Unlike conventional data quality systems that rely on static validation rules, the proposed framework continuously learns governance decisions from streaming data, incorporates explicit safety constraints, and supports explainable human oversight.

The framework is evaluated across multiple real-world enterprise datasets representing financial, healthcare, and retail domains.

---

## Research Motivation

Enterprise data quality is traditionally maintained using manually designed validation rules and fixed governance policies. As enterprise data continuously evolves, these static approaches become increasingly difficult to maintain and often generate excessive manual review workloads or allow poor-quality records to propagate into downstream analytical systems.

This research investigates whether constrained reinforcement learning can continuously optimize governance decisions while simultaneously:

- maximizing operational data utility,
- minimizing governance violations,
- reducing unnecessary quarantine actions,
- controlling human review workload,
- maintaining explainable governance decisions.

---

## Research Contributions

The proposed framework introduces several contributions.

### 1. Adaptive Governance Environment

A custom Gymnasium-compatible governance environment models enterprise data quality decision making as a constrained sequential decision problem.

### 2. Constrained Reinforcement Learning

A dual-critic Deep Q-Network learns governance policies while explicitly enforcing governance-cost constraints using Lagrangian optimization.

### 3. Runtime Safety Shield

A safety layer prevents unsafe governance actions before deployment, improving operational reliability.

### 4. Explainable Human-in-the-Loop Governance

Low-confidence governance decisions are automatically escalated for expert review. Human feedback is incorporated into future policy improvements while maintaining governance transparency.

### 5. Comprehensive Experimental Evaluation

The framework is evaluated using multiple enterprise datasets with:

- controlled defect injection,
- streaming data simulation,
- heuristic baselines,
- contextual bandits,
- unconstrained reinforcement learning,
- constrained reinforcement learning,
- human-in-the-loop governance,
- robustness analysis,
- sensitivity analysis,
- statistical significance testing.

---

# Repository Structure

```text
adaptive-data-quality-governance-rl/

├── notebooks/
│   ├── Paper3_01_Dataset_Profiling_and_Governance_Metadata.ipynb
│   ├── Paper3_02_Sequential_Stream_and_Controlled_Defect_Simulation.ipynb
│   ├── Paper3_03_Governance_Environment.ipynb
│   ├── Paper3_04_Static_Heuristic_and_Contextual_Bandit_Baselines.ipynb
│   ├── Paper3_05_Unconstrained_DQN.ipynb
│   ├── Paper3_06_Constrained_DQN_and_Safety_Shield.ipynb
│   ├── Paper3_07_Human_in_the_Loop_Governance.ipynb
│   ├── Paper3_08_Ablation_Robustness_and_Sensitivity_Analysis.ipynb
│   └── Paper3_09_Final_Results_Tables_and_Publication_Figures.ipynb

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
└── README.md
```

---

# Experimental Workflow

The complete experimental pipeline consists of nine sequential notebooks.

| Notebook | Purpose |
|-----------|---------|
| 01 | Dataset profiling and governance metadata generation |
| 02 | Sequential streaming data generation and controlled defect simulation |
| 03 | Custom governance environment |
| 04 | Static, heuristic, and contextual bandit baselines |
| 05 | Unconstrained Deep Q-Network baseline |
| 06 | Constrained Deep Q-Network with safety shield |
| 07 | Human-in-the-loop governance |
| 08 | Ablation, robustness, and sensitivity analysis |
| 09 | Final publication tables, figures, and reproducibility artifacts |

Each notebook is designed to execute independently while producing artifacts consumed by subsequent stages.

---

# Datasets

The experimental evaluation includes three publicly available enterprise datasets.

| Domain | Dataset |
|---------|----------|
| Financial | Bank Marketing |
| Healthcare | Diabetes 130-US Hospitals |
| Retail | Online Retail II |

Additional governance metadata and simulated streaming datasets are generated automatically during preprocessing.

---

# Experimental Features

The framework supports:

- Governance-aware reinforcement learning
- Runtime safety constraints
- Human-in-the-loop decision making
- Explainable governance actions
- Streaming data simulation
- Controlled defect injection
- Cross-domain evaluation
- Statistical significance testing
- Reproducible experimentation

---

# Installation

```bash
git clone https://github.com/kallamrameshbabu/adaptive-data-quality-governance-rl.git

cd adaptive-data-quality-governance-rl

pip install -r requirements.txt
```

---

# Reproducing the Experiments

Execute the notebooks sequentially.

```
01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09
```

Notebook 09 automatically generates:

- publication-quality tables,
- publication figures,
- statistical summaries,
- reproducibility manifests,
- artifact inventories,
- manuscript-ready result statements.

---

# Research Impact

This work demonstrates that adaptive reinforcement learning can be integrated into enterprise data governance while maintaining explicit operational safety constraints and explainable human oversight.

The proposed framework is intended for:

- enterprise data platforms,
- cloud lakehouses,
- governance-aware analytics,
- trustworthy AI systems,
- adaptive data quality management.

---

# Citation

If you use this repository, please cite the associated research paper once published.

A formal BibTeX citation will be added after publication.

---

# License

This repository is released under the MIT License.

---

# Contact

**Ramesh Babu Kallam**

Independent Researcher

Research interests:

- Trustworthy AI
- Data Quality
- Enterprise Data Governance
- Reinforcement Learning
- Cloud Data Platforms
- Explainable AI
