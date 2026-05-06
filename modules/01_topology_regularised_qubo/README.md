# Module 01 — Topology-Regularised QUBO Portfolio Optimisation

This module studies whether persistent market topology can be used as a stabilising regulariser inside a portfolio-selection QUBO objective.

## Included Components

- Data preprocessing
- Topology sanity checks
- QUBO formulation
- Backtest results
- Higher-order Betti/QUBO extensions
- ETF robustness
- Ablation results

## Main Results

- Equity turnover reduction vs base QUBO: ~19.8%
- Equity turnover reduction vs correlation QUBO: ~11.9%
- Return retention vs base QUBO: ~82.7%
- ETF turnover reduction vs base QUBO: ~37.7%
- ETF turnover reduction vs correlation QUBO: ~22.9%

## Key Interpretation

Static topology alone was insufficient. Topology became financially useful when coupled to allocation persistence, where it acted as a structural stabiliser rather than a standalone alpha signal.
