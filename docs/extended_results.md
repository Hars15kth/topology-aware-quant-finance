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

The results below summarise the major empirical and algorithmic findings across all three research modules.

---

# Module 01 — Topology-Regularised QUBO Portfolio Optimisation

## Core Finding

Persistent topology became financially actionable when coupled directly to allocation persistence inside rolling portfolio-selection QUBOs.

The system treated financial markets as evolving simplicial complexes rather than static covariance matrices.

---

## Equity Backtest Results

| Model | Annual Return | Annual Volatility | Sharpe | Max Drawdown | Turnover |
|---|---:|---:|---:|---:|---:|
| Base QUBO | 21.6% | 19.7% | 1.09 | -35.9% | 79.4% |
| Correlation QUBO | 19.3% | 18.7% | 1.04 | -35.1% | 72.2% |
| Topology QUBO | 17.9% | 19.8% | 0.93 | -33.7% | 63.6% |

### Derived Results

- turnover reduction vs base QUBO: ~19.8%
- turnover reduction vs correlation-aware QUBO: ~11.9%
- return retention vs base QUBO: ~82.7%
- strongest drawdown profile among tested variants
- strongest return-per-turnover tradeoff

---

## ETF Robustness Results

| Model | Turnover |
|---|---:|
| Base QUBO | 0.503 |
| Correlation QUBO | 0.406 |
| Topology QUBO | 0.313 |

### Derived Results

- turnover reduction vs base QUBO: ~37.7%
- turnover reduction vs correlation-aware QUBO: ~22.9%

The topology effect therefore remained stable across:

- equity-sector correlation geometry,
- and cross-asset macro-factor ETF topology.

---

## Topological Ablation

| Variant | Interpretation |
|---|---|
| $\beta_0$ only | controls fragmentation and persistence |
| $\beta_1$ only | captures cyclic dependency structure |
| $\beta_0 + \beta_1$ | strongest stability-return balance |

This showed that the topology signal was structurally interpretable rather than acting as a black-box regulariser.

---

## Higher-Order Topology Frontier

### Growth of Higher-Order Simplices

| Portfolio Size | Avg Tetrahedra |
|---|---:|
| K=10 | ~47 |
| K=20 | ~1179 |
| K=25 | ~3078 |
| K=30 | ~6877 |

### Key Observation

The regimes where:

- higher-order topology ($\beta_2$) begins to emerge

were the same regimes where:

- classical simplicial enumeration becomes computationally fragile.

This established the direct motivation for NISQ-TDA-style estimation pipelines.

---

# Module 02 — Curvature-Based Spectral-Gap Preconditioning

## Core Finding

The computational bottleneck in NISQ-TDA-style topology extraction was shown to emerge naturally inside realistic financial simplicial complexes.

Small spectral gaps dramatically increased estimator burden.

---

## Spectral Feasibility Results

| Financial Regime | $\Delta_1$ Gap | Chebyshev Proxy ($M$) |
|---|---:|---:|
| Low-gap regime | ~0.037 | ~24.2 |
| Normal regime | ~0.140 | ~16.1 |

### Key Consequence

- estimator burden increase in low-gap regimes: ~50%

Importantly:

- turnover differences between regimes were small,
- but estimator burden differences became dominant.

This showed that topology extraction difficulty is itself a regime-dependent phenomenon.

---

## Targeted Curvature Preconditioning

The intervention selectively reweighted bottleneck edges to enlarge the simplicial spectral gap while preserving topology.

### Main Results

| Metric | Result |
|---|---:|
| $\Delta_1$ gap increase | ~20–30% |
| Chebyshev proxy reduction | ~11% |
| $\beta_1$ preservation | 100% |
| average modified edges | ~10 |

---

## Strategic Curvature Comparison

| Method | Gap Improvement | Proxy Reduction |
|---|---:|---:|
| Targeted Forman | ~20–30% | ~11% |
| Naive / Targeted Ollivier | ~8% | ~3% |

### Key Interpretation

The strongest intervention was not the most geometrically sophisticated one.

The best performance emerged from:

```text
spectrally targeted
+
computationally cheap
+
topology-preserving
```

curvature reweighting.

---

## Integrated Insight

Module 02 established:

```text
financial topology
→ low spectral gaps
→ increased estimator burden
→ reduced NISQ feasibility
→ curvature-based feasibility recovery
```

This transformed topology estimation itself into an optimisation problem.

---

# Module 03 — Topology-Aware Trading, Pricing, and QAE Allocation

## Core Finding

Persistent topology of stochastic path geometry acted as a structural signal for:

- volatility,
- downside stress,
- pricing uncertainty,
- and computational difficulty.

The system therefore converted topology from a descriptive object into an operational decision layer.

---

## Regime-Aware Exposure Control

| Model | Volatility Reduction | Downside Reduction |
|---|---:|---:|
| GBM | ~27.35% | ~27.21% |
| Heston | ~20.22% | ~20.13% |

Topology-driven exposure control materially reduced realised risk without relying on predictive ML fitting or technical indicators.

---

## Topology as a Volatility Signal

| Model | Corr(Topology, Realised Volatility) |
|---|---:|
| GBM | ~+0.22 |
| Heston | ~-0.963 |

The Heston result showed:

```text
topology collapse
→ volatility expansion
```

under stochastic-volatility dynamics.

---

## Topology as a Pricing-Confidence Signal

| Model | Corr(Topology, MC Pricing Uncertainty) |
|---|---:|
| GBM | ~-0.929 |
| Heston | ~-0.902 |

This established that persistent topology predicts pricing difficulty before expensive computation occurs.

---

## Topology-Guided QAE Allocation

The system dynamically allocated between:

- classical Monte Carlo,
- refined Monte Carlo,
- and QAE-like estimation

using topology-derived pricing difficulty.

### Allocation Results

| Model | Error Reduction vs MC | Cost Reduction vs Always-QAE | QAE Usage |
|---|---:|---:|---:|
| GBM | ~24.4% | ~30.9% | ~18.2% |
| Heston | ~24.8% | ~32.7% | ~9.1% |

### Key Interpretation

Quantum-like computation was deployed selectively rather than uniformly.

This produced a topology-aware hybrid computational allocation framework.

---

# Research-Grade Validation

## Robustness Analysis

| Model | Median Error Reduction |
|---|---:|
| GBM | ~38.3% |
| Heston | ~47.6% |

Minimum improvements remained positive across the robustness grid.

---

## Spectral-Difficulty Correlations

| Metric | GBM | Heston |
|---|---:|---:|
| Corr(Chebyshev burden, pricing uncertainty) | ~0.987 | ~0.967 |
| Corr(spectral gap, formal difficulty) | ~-0.666 | ~-0.796 |

These results linked:

```text
spectral topology
→ estimator burden
→ pricing uncertainty
→ computational escalation
```

directly back to the NISQ-TDA spectral framework.

---

The repository therefore demonstrates that topology can become an operational layer inside financial computation itself — not merely for analysis, but for optimisation, spectral conditioning, pricing confidence, and adaptive estimator control.
