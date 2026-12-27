# Generalizable Multi-Project Resource Flow Control in Construction Under Uncertainty Using Simulation-Based Deep Reinforcement Learning
This repository contains the source code, simulation environment, and trained models for the manuscript under review.
## 📌 Overview
<p align="justify">
Managing multi-project construction portfolios requires coordinating coupled resource flows across concurrent sites that evolve stochastically and compete for shared enterprise capacities. Existing scheduling approaches rarely capture cross-project flow dependencies, adopt oversimplified assumptions, and lack generalization, limiting their ability to support daily adaptive decisions. This study addresses these challenges by developing a generalizable platform for adaptive real-time control of multi-project resource flows under uncertainty. To this end, the proposed architecture integrates Deep Reinforcement Learning (DRL) with Discrete-Event Simulation (DES) into a Markov Decision Process (MDP) for daily crew allocation and material ordering, leveraging curriculum learning to facilitate policy acquisition. Evaluated on reinforced concrete building portfolios, the policy outperforms alternative DRL algorithms. Furthermore, the trained policy exhibits robust in-distribution and zero-shot generalization to diverse portfolio configurations, achieving stable cash flow and timely delivery without retraining. This formulation provides construction firms with an adaptive decision-support tool for dynamic multi-project resource management.
</p>

## ⚙️ Prerequisites & System Requirements
To replicate the experiments and run the simulation–learning pipeline, ensure the following core software environments are installed:
- **Python:** `3.12.0`
- **Java Development Kit (JDK):** `17` (required for running exported AnyLogic simulation engines via Alpyne)
- **AnyLogic:** `8.9.0` (required for inspecting or modifying the `.alp` source model)

## 📁 Repository Structure
```text
├── README.md                  # Project overview, installation, and replication guide
├── requirements.txt           # Python dependencies
├── LICENSE                    # MIT License
├── agent/                     # Python source code: Custom Gymnasium environment & Alpyne connector, DRL training and inference scripts (PPO, A2C, SAC)
├── environment/               # AnyLogic model files (.alp, exported models)
└── experiments/               # Trained DRL models.
