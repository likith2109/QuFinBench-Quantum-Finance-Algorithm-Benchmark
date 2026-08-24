# QuFinBench-Quantum-Finance-Algorithm-Benchmark
The project formulates a constrained Markowitz portfolio optimization problem as a QUBO (Quadratic Unconstrained Binary Optimization) and compares four quantum optimization approaches—Quantum Annealing, QAOA, DCQO, and BF-DCQO—against a classical exact solver

# Q-PORT

## Quantum Portfolio Optimization Benchmark

> **Benchmarking Quantum Annealing, QAOA, DCQO and BF-DCQO for Financial Portfolio Optimization**

---

## Overview

**Q-PORT** is a research-oriented quantum finance project that investigates how different quantum optimization approaches perform on a constrained portfolio optimization problem.

The project combines:

* Financial market data
* Markowitz portfolio theory
* QUBO formulation
* Quantum optimization
* Classical optimization
* Statistical benchmarking

The same portfolio optimization problem is formulated as a **QUBO** and evaluated using multiple optimization approaches.

### Algorithms Compared

1. **Classical Exact Solver**
2. **Quantum Annealing (QA)**
3. **Quantum Approximate Optimization Algorithm (QAOA)**
4. **Digitized Counterdiabatic Quantum Optimization (DCQO)**
5. **Bias-Field Digitized Counterdiabatic Quantum Optimization (BF-DCQO)**

The goal is not simply to determine which algorithm is "best", but to understand the **trade-offs between solution quality, feasibility, probability of obtaining the optimal state, execution cost, and financial performance**.

---

# Research Question

The central research question of Q-PORT is:

> **How do different quantum optimization paradigms compare when solving the same constrained financial portfolio optimization problem?**

More specifically:

* Can quantum optimization methods reproduce the classical optimal portfolio?
* How frequently do quantum algorithms sample the optimal solution?
* How well do they satisfy portfolio constraints?
* How does counterdiabatic optimization compare with QAOA and quantum annealing?
* Does adaptive biasing improve DCQO performance?
* What are the computational trade-offs between the different approaches?

---

# Problem Formulation

The project is based on the classical **Markowitz portfolio optimization framework**.

A portfolio is represented using binary variables:

[
x_i \in {0,1}
]

where:

* (x_i=1): asset (i) is selected
* (x_i=0): asset (i) is not selected

The portfolio objective considers expected return and risk.

A simplified Markowitz objective can be written as:

[
\min_x
\left[
\lambda x^T\Sigma x
-------------------

(1-\lambda)\mu^Tx
\right]
]

where:

* (\Sigma) = covariance matrix
* (\mu) = expected return vector
* (\lambda) = risk-return trade-off parameter

A cardinality constraint can be imposed:

[
\sum_i x_i = K
]

meaning exactly (K) assets must be selected.

The constrained optimization problem is converted into a QUBO using penalty terms.

---

# QUBO Formulation

The general QUBO objective is:

[
E(x)=x^TQx
]

The portfolio problem can be represented as:

[
E(x)
====

## \text{Risk}

\text{Return}
+
\text{Penalty}
]

For an exactly-(K) constraint:

[
P\left(\sum_i x_i-K\right)^2
]

can be added to the objective.

Therefore:

[
\boxed{
E(x)=
\lambda x^T\Sigma x
-------------------

(1-\lambda)\mu^Tx
+
P\left(\sum_i x_i-K\right)^2
}
]

The optimal portfolio corresponds to the lowest-energy feasible QUBO state.

---

# Algorithms

## 1. Classical Exact Solver

The classical exact solver evaluates the feasible solution space and identifies the optimal portfolio.

It acts as the **reference solution** for benchmarking the quantum algorithms.

The classical optimum provides:

* Optimal QUBO energy
* Optimal binary portfolio
* Reference risk
* Reference return
* Reference Sharpe ratio

---

## 2. Quantum Annealing

Quantum Annealing uses an annealing process to search for low-energy states of an Ising/QUBO problem.

Conceptually:

[
H_i \rightarrow H_P
]

where:

* (H_i) = initial Hamiltonian
* (H_P) = problem Hamiltonian

The quantum system evolves toward low-energy configurations.

The lowest-energy measured state corresponds to a candidate portfolio.

---

## 3. QAOA

The **Quantum Approximate Optimization Algorithm** is a gate-based variational quantum algorithm.

QAOA alternates between:

[
H_C
]

the cost Hamiltonian, and

[
H_M
]

the mixer Hamiltonian.

A simplified QAOA circuit is:

[
|+\rangle^{\otimes n}
\rightarrow
U_C(\gamma)
\rightarrow
U_M(\beta)
\rightarrow
\cdots
]

The classical optimizer updates:

[
\gamma,\beta
]

to minimize the expected cost.

Therefore:

[
\boxed{
\text{QAOA}
===========

\text{Quantum Circuit}
+
\text{Classical Parameter Optimization}
}
]

---

## 4. DCQO

**DCQO** stands for:

> **Digitized Counterdiabatic Quantum Optimization**

DCQO is inspired by adiabatic quantum optimization.

The basic adiabatic path is:

[
H(s)=(1-s)H_i+sH_P
]

Instead of relying only on slow evolution, DCQO introduces a counterdiabatic Hamiltonian:

[
H_{DC}(s)
=========

H(s)+H_{CD}(s)
]

The counterdiabatic term is designed to suppress unwanted diabatic transitions.

The continuous evolution is then **digitized** into discrete time steps and implemented using quantum gates.

Conceptually:

[
\boxed{
\text{Adiabatic Evolution}
+
\text{Counterdiabatic Driving}
+
\text{Digitization}
}
]

---

## 5. BF-DCQO

**BF-DCQO** stands for:

> **Bias-Field Digitized Counterdiabatic Quantum Optimization**

BF-DCQO extends DCQO by introducing an adaptive bias field.

After a quantum run, measurement information can be used to construct a bias:

[
H_{\text{bias}}
===============

\sum_i b_i Z_i
]

The bias modifies the initial Hamiltonian/state for subsequent optimization runs.

The process becomes:

```text
DCQO
  ↓
Measurement
  ↓
Extract information
  ↓
Update bias field
  ↓
Modify initial state/Hamiltonian
  ↓
Run DCQO again
  ↓
Measurement
  ↓
Update bias
  ↓
Repeat
```

Thus:

[
\boxed{
\text{BF-DCQO}
==============

\text{DCQO}
+
\text{Adaptive Bias Feedback}
}
]

---

# Experimental Pipeline

The overall workflow is:

```text
Financial Market Data
        ↓
Expected Returns
        ↓
Covariance Matrix
        ↓
Markowitz Portfolio Model
        ↓
QUBO Formulation
        ↓
 ┌──────┴─────────────────────────┐
 ↓        ↓        ↓        ↓      ↓
Exact     QA      QAOA     DCQO   BF-DCQO
 ↓        ↓        ↓        ↓      ↓
 └───────────────┬─────────────────┘
                 ↓
          Performance Analysis
                 ↓
        Financial + Quantum Metrics
```

---

# Evaluation Metrics

The algorithms are compared using several metrics.

## 1. QUBO Energy

[
E(x)=x^TQx
]

Lower energy indicates a better solution for a minimization problem.

---

## 2. Ground State Probability

The probability of measuring the optimal state:

[
GSP=
\frac{\text{Number of optimal-state measurements}}
{\text{Total measurements}}
]

Higher GSP indicates that the algorithm more frequently produces the optimal solution.

---

## 3. Constraint Feasibility

Measures how frequently the algorithm produces a solution satisfying:

[
\sum_i x_i=K
]

Higher feasibility indicates better constraint satisfaction.

---

## 4. Execution Time

The simulated/computational time required to obtain the solution.

This helps evaluate the computational overhead of each algorithm.

---

## 5. Risk

Portfolio risk is estimated using the covariance matrix:

[
\sigma_p^2=x^T\Sigma x
]

Lower risk is generally preferred for a fixed return objective.

---

## 6. Expected Return

Portfolio return is:

[
R_p=\mu^Tx
]

Higher expected return is desirable, subject to the risk objective.

---

## 7. Sharpe Ratio

The Sharpe ratio measures risk-adjusted performance:

[
S=
\frac{R_p-R_f}{\sigma_p}
]

where:

* (R_p) = portfolio return
* (R_f) = risk-free rate
* (\sigma_p) = portfolio volatility

Higher Sharpe ratio indicates better risk-adjusted performance.

---

# Visualization

Q-PORT generates multiple visualizations for analysis.

### Algorithm Comparison

Compares:

* QUBO energy
* Ground-state probability
* Feasibility
* Execution time

### Radar Benchmark

Provides a holistic comparison across:

* Ground-state probability
* Feasibility
* Energy quality
* Execution speed
* Sharpe ratio

### Quantum State Distribution

Shows the probability assigned to different computational-basis states.

### Markowitz Risk-Return Plot

Shows the selected portfolios in:

[
\text{Risk} \times \text{Expected Return}
]

space.

---

# Results Interpretation

The benchmark should not rely on a single metric.

For example:

* An algorithm may have low energy but poor feasibility.
* Another may have high ground-state probability but higher execution cost.
* Another may find a portfolio with a better Sharpe ratio despite not producing the exact QUBO optimum.

Therefore, Q-PORT evaluates the algorithms from both:

### Quantum optimization perspective

* Energy
* Ground-state probability
* Feasibility
* Sampling distribution
* Circuit/execution cost

### Financial perspective

* Return
* Volatility
* Sharpe ratio
* Portfolio composition

---

# Important Research Note

The DCQO and BF-DCQO implementations in this project should be clearly identified as **simulation/experimental implementations** unless they have been validated against a specific quantum hardware implementation.

Results from a particular simulation should not automatically be interpreted as evidence that one algorithm universally outperforms another.

A fair comparison requires:

* Same QUBO
* Same portfolio constraints
* Same number of assets
* Same number of shots
* Comparable optimization budget
* Same stopping criteria
* Multiple random seeds
* Multiple problem instances

---

# Reproducibility

For reliable benchmarking, each algorithm should be executed using the same:

* Financial dataset
* Asset universe
* QUBO coefficients
* Penalty parameters
* Number of shots
* Random seeds
* Number of repetitions

Results should preferably be averaged across multiple independent runs.

---

# Suggested Project Structure

```text
Q-PORT/
│
├── data/
│   ├── market_data.csv
│   └── returns.csv
│
├── src/
│   ├── data_processing.py
│   ├── markowitz.py
│   ├── qubo.py
│   ├── classical_exact.py
│   ├── quantum_annealing.py
│   ├── qaoa.py
│   ├── dcqo.py
│   ├── bf_dcqo.py
│   └── metrics.py
│
├── experiments/
│   └── benchmark.py
│
├── results/
│   ├── energy_comparison.png
│   ├── probability_distribution.png
│   ├── risk_return.png
│   └── benchmark_results.csv
│
├── notebooks/
│   └── portfolio_optimization.ipynb
│
├── README.md
└── requirements.txt
```

---

# Future Work

Possible extensions include:

* Larger asset universes
* Real quantum hardware experiments
* D-Wave quantum annealing hardware
* IBM Quantum hardware
* Noise-model simulations
* Larger QUBO instances
* Multiple market datasets
* Multi-period portfolio optimization
* Transaction costs
* Portfolio cardinality constraints
* Sector constraints
* Dynamic rebalancing
* Quantum error mitigation
* More advanced counterdiabatic protocols

---

# Research Contribution

The main contribution of Q-PORT is a **common benchmarking framework** in which multiple fundamentally different quantum optimization paradigms are applied to the same financial optimization problem.

Rather than evaluating algorithms independently, the project establishes a controlled comparison between:

[
\boxed{
\text{Quantum Annealing}
\leftrightarrow
\text{QAOA}
\leftrightarrow
\text{DCQO}
\leftrightarrow
\text{BF-DCQO}
}
]

under a common portfolio optimization framework.

---

# Citation / Related Concepts

The project builds upon research areas including:

* Markowitz portfolio optimization
* QUBO optimization
* Ising Hamiltonians
* Quantum Annealing
* QAOA
* Counterdiabatic quantum driving
* Digitized counterdiabatic quantum optimization
* Bias-field quantum optimization
* Quantum finance

---

# Author

**Likith Konakaalla**

BSc Physics | Quantum Computing & Quantum Finance

---

## Project Tagline

> **Q-PORT — Benchmarking the Quantum Path to Optimal Portfolios.**
