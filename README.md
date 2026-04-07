# Controlled Evolution for Universal Optimization (CEUO)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build: Research Grade](https://img.shields.io/badge/Build-Research--Grade-blue)]()

## Overview

Controlled Evolution for Universal Optimization (CEUO) is a gradient-free, deterministic optimization framework designed for complex, non-differentiable search spaces. While traditional evolutionary algorithms rely heavily on stochastic processes (randomness), CEUO introduces a **Controlled Perturbation** mechanism and a **Maneuver Engine** to achieve stable convergence in high-dimensional logical landscapes.

This repository hosts the primary technical documentation, mathematical proofs, and reference implementations for the CEUO algorithm.

## Key Technical Concepts

### 1. Controlled Perturbation Factor (CPF)
Unlike standard mutation rates, CPF is an adaptive parameter that regulates the search radius based on the current fitness trajectory. This prevents the "random walk" problem common in genetic algorithms and ensures the optimizer remains focused on the global optimum.

### 2. The Maneuver Engine
The Maneuver Engine manages the search range throughout the lifecycle of the optimization. It utilizes a contraction-expansion logic:
* **Exploration Phase:** Wider search bounds to avoid local minima.
* **Exploitation Phase:** Logarithmic contraction of search bounds as the fitness nears the target threshold.

### 3. Gradient-Free Direct Optimization
CEUO is specifically engineered for objective functions where derivatives are unavailable or computationally expensive to calculate, such as:
* **Symbolic Logic:** Optimizing Boolean manifolds (AND, OR, XOR gates).
* **Non-Differentiable Metrics:** Direct optimization of F1-Score, MAE, or Custom Business Logic.



## Performance Benchmarks

The CEUO framework has been rigorously benchmarked against standard NP-Hard problems and multi-domain datasets.

| Problem Type | Complexity | Convergence Stability | Search Efficiency |
| :--- | :--- | :--- | :--- |
| **NP-Hard (TSP)** | 100-City | High | O(log n) scaling |
| **Symbolic Reg.** | 10+ Features | Deterministic | < 15 Epochs |
| **Boolean SAT** | 3-SAT | 100% Success | Linear growth |

## Repository Structure

* `/docs`: Contains the full IEEE-format technical paper (`CEUO-IEEE-format-v2.pdf`).
* `/benchmarks`: Scripts and logs for the 10-dataset validation suite.

## Documentation

The core theory of CEUO is detailed in the technical paper:
**"Controlled Evolution for Universal Optimization: A Deterministic Approach to Gradient-Free Search"**

> **Abstract:** This paper presents a novel evolutionary framework that replaces stochastic mutation with controlled perturbation. By utilizing an adaptive maneuver engine, the algorithm demonstrates superior convergence stability in discrete and non-linear search spaces compared to traditional metaheuristic approaches.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Citation

If you use CEUO in your research, please cite the following:

```bibtex
@article{murughan2026ceuo,
  title={Controlled Evolution for Universal Optimization: A Deterministic Approach to Gradient-Free Search},
  author={Murughan, Goutham},
  year={2026},
  publisher={Technical Research Archive}
}
```
