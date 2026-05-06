
# Topology-Regularised QUBO for Portfolio Stability under Regime Stress

## Core claim

This project implements a topology-regularised QUBO framework for portfolio selection under regime stress.

The pipeline starts from real market data, constructs rolling correlation graphs, converts them into clique/Vietoris-Rips-style complexes, computes Betti-derived topology signals, and links those signals to a QUBO portfolio-selection layer.

## Realised backtest results

| Model | Annual Return | Annual Volatility | Sharpe | Max Drawdown | Avg Turnover |
|---|---:|---:|---:|---:|---:|
| Base QUBO | 0.216 | 0.197 | 1.093 | -0.359 | 0.794 |
| Correlation QUBO | 0.193 | 0.187 | 1.040 | -0.351 | 0.722 |
| Topology QUBO | 0.179 | 0.198 | 0.931 | -0.337 | 0.636 |

## Key claims

- Topology QUBO reduces turnover by 19.8% versus baseline QUBO.
- Topology QUBO reduces turnover by 11.9% versus correlation QUBO.
- Topology QUBO retains 82.7% of baseline QUBO returns.
- Topology QUBO achieves the lowest max drawdown among the tested models.

## Interpretation

Topology does not simply maximise return or minimise pairwise correlation. It acts as a structural stabiliser.

The model trades some upside for substantially improved allocation persistence and better drawdown behaviour.

## Final thesis

A topology-regularised QUBO can act as a shape-aware optimisation layer for financial portfolios, using Betti-derived structural information to penalise fragile allocation behaviour under changing market regimes.

Classical experiments validate the product logic, while the Laplacian/Chebyshev/Hutchinson proxy preserves a pathway toward NISQ-compatible topology estimation.
