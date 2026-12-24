This repository contains the source code, simulation environment, and trained models for the manuscript under review.
## 📌 Overview
<p align="justify">
Construction firms run several projects at once from a shared cash account, yet most multi-project scheduling models treat resources as fixed capacities and assume deterministic conditions. This study formulates daily resource-flow control for a portfolio of concurrent reinforced-concrete building projects as a Markov decision process. Each day, a deep reinforcement learning agent sets the rebar, formwork and concrete crew sizes and material orders for every project, while all projects draw on a single cash balance replenished by floor-completion payments. The environment is a discrete event simulation that models zone-by-zone structural work, site storage limits, formwork reuse, and stochastic productivity, delivery lead times and payment delays. A Proximal Policy Optimization (PPO) agent is trained across randomly generated portfolios using a 19-stage curriculum that progressively increases floors, zones and zone areas. On a three-project benchmark, PPO converged to complete all projects, whereas A2C and SAC did not. The curriculum-trained policy completed 94–100% of 500 evaluation runs across ten three-project compositions without retraining, and 92–100% of runs in which project zone areas, zone counts or floor counts exceeded the training ranges by up to 50%. A separately trained five-project policy achieved 75–100% success across 21 compositions; failures concentrated in portfolios dominated by small projects or composed entirely of large ones. The results show that a single learned policy can coordinate labor, material and cash flows across varied portfolios under uncertainty, offering a basis for daily decision support in multi-project construction management.
</p>

## ⚙️ Prerequisites & System Requirements
To replicate the experiments and run the simulation–learning pipeline, ensure the following core software environments are installed:
- **Python:** `3.12.0`
- **Java Development Kit (JDK):** `17` (required for running exported AnyLogic simulation engines via Alpyne)
- **AnyLogic:** `8.9.0` (required for inspecting or modifying the `.alp` source model)

## Repository Structure
```text
├── README.md                  # Project overview, installation, and replication guide
├── requirements.txt           # Python dependencies
├── LICENSE                    # MIT License
├── agent/                     # Python source code: Custom Gymnasium environment & Alpyne connector, DRL training and inference scripts (PPO, A2C, SAC)
├── environment/               # AnyLogic model files (.alp, exported models)
└── experiments/               # Trained DRL models.
