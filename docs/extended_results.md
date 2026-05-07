# Extended Results

This repository develops a connected topology-aware quantitative finance pipeline spanning:

```text
portfolio optimisation
→ higher-order topology
→ spectral feasibility
→ curvature preconditioning
→ topology-aware trading/pricing
→ adaptive quantum-compatible allocation
```

The three modules collectively establish that persistent topology is not merely descriptive structure in financial systems — it can act as an operational signal for optimisation, spectral conditioning, pricing confidence, and estimator control.

---

# Module 01 — Topology-Regularised QUBO Portfolio Optimisation

Financial markets were treated as rolling simplicial complexes rather than static covariance systems.

Persistent topology was inserted directly into portfolio-selection QUBOs through topology-aware regularisation and allocation persistence.

## Equity Backtest

| Model | Return | Sharpe | Drawdown | Turnover |
|---|---:|---:|---:|---:|
| Base QUBO | 21.6% | 1.09 | -35.9% | 79.4% |
| Correlation QUBO | 19.3% | 1.04 | -35.1% | 72.2% |
| Topology QUBO | 17.9% | 0.93 | -33.7% | 63.6% |

### Key Outcomes

- turnover reduction vs base QUBO: ~19.8%
- turnover reduction vs correlation-aware QUBO: ~11.9%
- return retention vs base QUBO: ~82.7%
- strongest return-per-turnover profile
- strongest drawdown behaviour

## ETF Robustness

| Model | Turnover |
|---|---:|
| Base QUBO | 0.503 |
| Correlation QUBO | 0.406 |
| Topology QUBO | 0.313 |

### Key Outcome

- turnover reduction vs base QUBO: ~37.7%

The topology effect remained stable across both equity-sector and cross-asset macro-factor geometries.

## Higher-Order Topology Frontier

| Portfolio Size | Avg Tetrahedra |
|---|---:|
| K=10 | ~47 |
| K=20 | ~1179 |
| K=25 | ~3078 |
| K=30 | ~6877 |

Higher-order topology emerged precisely where classical simplicial enumeration became computationally fragile.

---

# Module 02 — Curvature-Based Spectral-Gap Preconditioning

The second module studied the spectral bottleneck underlying NISQ-TDA-style topology extraction.

## Spectral Feasibility

| Financial Regime | $\Delta_1$ Gap | Chebyshev Proxy ($M$) |
|---|---:|---:|
| Low-gap regime | ~0.037 | ~24.2 |
| Normal regime | ~0.140 | ~16.1 |

### Key Outcome

- estimator burden increase in low-gap regimes: ~50%

This established that realistic financial topology naturally generates computationally difficult spectral regimes.

## Targeted Curvature Preconditioning

| Metric | Result |
|---|---:|
| $\Delta_1$ gap increase | ~20–30% |
| Chebyshev proxy reduction | ~11% |
| $\beta_1$ preservation | 100% |

## Strategic Curvature Comparison

| Method | Gap Improvement | Proxy Reduction |
|---|---:|---:|
| Targeted Forman | ~20–30% | ~11% |
| Ollivier variants | ~8% | ~3% |

The strongest intervention was not the most geometrically expensive one — it was the most spectrally targeted.

---

# Module 03 — Topology-Aware Trading, Pricing, and QAE Allocation

Persistent topology of stochastic path geometry was converted into a live signal for:

- volatility stress,
- downside exposure,
- pricing uncertainty,
- and computational escalation.

## Regime-Aware Exposure Control

| Model | Volatility Reduction | Downside Reduction |
|---|---:|---:|
| GBM | ~27.35% | ~27.21% |
| Heston | ~20.22% | ~20.13% |

## Topology as a Pricing Signal

| Metric | GBM | Heston |
|---|---:|---:|
| Corr(Topology, Pricing Uncertainty) | ~-0.929 | ~-0.902 |
| Corr(Topology, Realised Volatility) | ~+0.22 | ~-0.963 |

Topology collapse strongly aligned with volatility expansion and pricing instability.

## Topology-Guided QAE Allocation

| Model | Error Reduction vs MC | Cost Reduction vs Always-QAE | QAE Usage |
|---|---:|---:|---:|
| GBM | ~24.4% | ~30.9% | ~18.2% |
| Heston | ~24.8% | ~32.7% | ~9.1% |

Quantum-like escalation was deployed selectively rather than uniformly.

## Research Validation

| Metric | GBM | Heston |
|---|---:|---:|
| Median robustness improvement | ~38.3% | ~47.6% |
| Corr(Chebyshev burden, pricing uncertainty) | ~0.987 | ~0.967 |
| Corr(spectral gap, formal difficulty) | ~-0.666 | ~-0.796 |

---
