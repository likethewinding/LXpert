# LXpert: Towards Automated Parameter Control in Out-of-Distribution Meta-Black-Box Optimization

This repository provides the source code and experimental resources for **LXpert**, a learning-driven parameter-control framework designed to improve the out-of-distribution (OOD) generalization of metaheuristic algorithms.

## Overview

LXpert transforms a baseline optimizer into a parameter-adaptive variant by automatically learning individual-level, time-varying parameter-control policies.

The framework introduces a **tri-level optimization paradigm** to automate the design of LSTM-based controllers:

- **Upper level:** Evolutionary neural architecture search to identify suitable LSTM architectures.
- **Middle level:** Neuroevolution to optimize the weights and biases of the LSTM controllers.
- **Lower level:** Task-based optimization to evaluate candidate architectures and network parameters on benchmark problems.

During deployment, LXpert employs a double deep Q-network (DDQN) to dynamically coordinate frozen LSTM controllers, tunable LSTM controllers, and user-defined heuristic rules. Conditional online fine-tuning further enables adaptation to unseen OOD problems.

In addition, LXpert incorporates an explainability system consisting of the Parameter Trajectory Network (PTN) and Interval-wise Convergence Attribution (ICA), providing insights into parameter-generation behaviors and supporting explainability-driven parameter correction.

## Key Features

- **Automated controller design:** Automatically searches for LSTM architectures and optimizes their corresponding weights and biases.
- **Individual-level dynamic control:** Generates time-varying control parameters for individual solutions.
- **OOD generalization:** Transfers learned parameter-control policies to unseen problems across different domains, dimensions, and problem structures.
- **Adaptive deployment:** Uses DDQN to coordinate learning-based controllers and user-defined heuristic rules.
- **Online adaptation:** Supports conditional fine-tuning on unseen tasks.
- **Explainable parameter control:** Characterizes parameter trajectories and quantifies the contributions of different parameter intervals to convergence.

## Supported Baseline Algorithms

LXpert has been integrated into the following six representative metaheuristic algorithms:

- Genetic Algorithm (GA)
- Differential Evolution (DE)
- Particle Swarm Optimization (PSO)
- JADE
- GTDE
- Gaining-Sharing Knowledge (GSK)

## Experimental Setup

### Meta-training

The controllers are trained using 28 benchmark functions from the CEC 2013 test suite:

- 5 unimodal functions
- 15 basic multimodal functions
- 8 composition functions

All training functions are configured with a dimensionality of 10 and search-space bounds of [-100, 100].

### OOD Evaluation

The generalization capability of LXpert is evaluated on four groups of unseen optimization problems:

1. **Spacecraft trajectory optimization:** 7 problems.
2. **Real-time charging scheduling:** 12 problems.
3. **Molecular potential energy optimization:** 12 problems.
4. **Heterogeneous coupled large-scale optimization:** 15 problems.

These scenarios cover substantial distribution shifts in problem domains, dimensionalities, and structural characteristics.

## Source Code and Data

The source code and research data are provided through the following resources:

- **Source code:** Available in this GitHub repository.
- **Experimental data:** [Download the data and experimental resources](https://bit.ly/4AkAmdJ).

The experimental data are hosted externally to avoid placing large files directly in the GitHub repository.

## Citation

If you find this work useful in your research, please cite the following paper:

```bibtex
@article{gao2026lxpert,
  author={Gao, Hao and Wang, Junwei and Ding, Jinliang and Wang, Hongfeng},
  title={LXpert: Towards automated parameter control in out-of-distribution meta-black-box optimization},
  journal={IEEE Transactions on Evolutionary Computation},
  year={2026}
}
```
