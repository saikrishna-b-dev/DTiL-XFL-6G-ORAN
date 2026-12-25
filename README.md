# DTiL-XFL: Digital-Twin-in-the-Loop Explainable Federated Learning for Resilient 6G O-RAN Slicing

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/saikrishna-b-dev/DTiL-XFL-6G-ORAN/blob/main/DTiL_XFL_Colab_RealCSV_ALIE_IPM.ipynb)

Official open-source reproducibility artifact for **DTiL-XFL**, coupling O-RAN E2/A1/O1 telemetry loops with an asynchronous ITU-T Y.3090 Network Digital Twin (NDT) dual-gate verification plane (Gate A Soft-IG attribution-stability filter + Gate B counterfactual SLA stress check with deterministic $\pi_{\mathrm{safe}}$ fallback).

## Repository Contents

- `DTiL_XFL_Colab_RealCSV_ALIE_IPM.ipynb`: One-click Google Colab / Python notebook implementing DTiL-XFL and seven baselines (`FedAvg`, `PostHoc-XAI-FL`, `Roy2024-EGFL`, `Chiarani2025-XAICS`, `DT-FL-NoXAI`, `Coord-Median`, `Trimmed-Mean`) across four Byzantine attacks (`Label-Flip+Scale`, `ALIE`, `IPM`, and `Adaptive Mimicry`), with drop-in real E2-KPM loader (`USE_REAL_CSV=True`).
- `logs/main_summary.csv`: Five-seed (`42, 101, 202, 303, 404`) synthetic E2-KPM benchmark logs across all 8 methods ($\alpha=25\%$, $\epsilon_{\mathrm{DT}}=0.04$).
- `logs/poisoning_sweep.csv`: Byzantine client fraction sweep ($\alpha \in [0\%, 40\%]$).
- `logs/twin_error_sweep.csv`: Twin synchronization error sweep ($\epsilon_{\mathrm{DT}} \in [0.00, 0.20]$).
- `logs/main_history.csv`: Per-round convergence trajectories (`1,200` rows).
- `logs/real_colosseum_tractor_alie_ipm_5seeds.csv`: Five-seed (`140` runs) cross-validation results on **70,949 active radio frames** extracted from public **Colosseum TRACTOR Multi-UE** E2-KPM traces (`Trial0`, `embb1..4`, `mmtc1..4`, `urllc1..4`).
- `figures/`: Reproducible benchmark figures and architecture diagram.

## Quick Start

1. Click **Open in Colab** above (or run locally with `numpy`, `pandas`, `scipy`).
2. To run against raw Colosseum TRACTOR traces, download `logs/Multi-UE/Trial0/` CSVs from the official GENESYS Lab repository ([genesys-neu/TRACTOR](https://github.com/genesys-neu/TRACTOR), `arXiv:2312.07896`) as `tractor_e2_kpm.csv` and execute all cells (`USE_REAL_CSV = True`).

## License

Released under the MIT License for academic reproducibility.
