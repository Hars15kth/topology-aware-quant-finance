# Module 01 — Topology-Regularised QUBO Portfolio Optimisation

This module develops a topology-aware portfolio optimisation framework in which rolling market topology is inserted directly into a portfolio-selection QUBO objective.

The system treats financial markets as evolving simplicial complexes constructed from rolling correlation structure, allowing persistent topology to act as a structural regulariser for allocation stability.

The optimisation framework combines:

- rolling financial correlation complexes,
- persistent topological structure ($\beta_0,\beta_1,\chi_k$),
- topology-aware QUBO optimisation,
- persistence regularisation,
- and rolling backtest evaluation.

The module also establishes the bridge toward NISQ-TDA by introducing Laplacian-based topology estimation proxies and higher-order Betti feasibility analysis.

---

# Included Components

- rolling market topology construction,
- topology sanity checks,
- topology-regularised QUBO formulation,
- rolling portfolio backtests,
- ETF robustness analysis,
- ablation studies,
- higher-order Betti feasibility experiments,
- and NISQ-TDA spectral proxy analysis.

---

# Main Results

## Equity Universe

- turnover reduction vs base QUBO: ~19.8%
- turnover reduction vs correlation QUBO: ~11.9%
- return retention vs base QUBO: ~82.7%
- strongest drawdown profile among tested variants

## ETF Robustness Study

- turnover reduction vs base QUBO: ~37.7%
- turnover reduction vs correlation QUBO: ~22.9%

## Higher-Order Topology

- $\beta_2$ emergence observed near the classical combinatorial frontier
- higher-order topology became computationally fragile precisely in dense low-gap regimes

---

# Key Interpretation

The strongest result was not produced by static topology alone.

Topology became financially useful when coupled to allocation persistence, where persistent homology acted as a structural stabiliser for evolving portfolio trajectories.

The module therefore establishes:

```text
topology
→ allocation stability
→ higher-order topology bottlenecks
→ motivation for NISQ-TDA estimation pipelines
```
