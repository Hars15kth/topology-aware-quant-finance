# Topology-Aware Quantitative Finance

A research framework for topology-aware quantitative finance, integrating:

- topology-regularised QUBO portfolio optimisation,
- curvature-driven spectral-gap engineering for NISQ-TDA feasibility,
- topology-aware trading and pricing systems,
- and topology-guided quantum-compatible estimator allocation.

The repository develops a single connected thesis:

> Persistent topology is not merely descriptive structure in financial data.  
> When coupled to optimisation, spectral conditioning, and estimator selection, topology becomes an actionable control signal for portfolio stability, regime adaptation, pricing confidence, and quantum-compatible financial computation.

---

# Research Progression

## Module 01 — Topology-Regularised QUBO Portfolio Optimisation

The first module studies whether persistent topological structure can be inserted directly into a portfolio-selection QUBO objective.

The core idea is that financial instability is reflected not only through volatility or correlation magnitude, but through structural fragmentation and topological collapse across rolling market complexes.

Topology-derived persistence signals are therefore used as stabilising regularisers inside the allocation objective itself.

### Main Results

#### Equity Universe

- Turnover reduction vs base QUBO: **~19.8%**
- Turnover reduction vs correlation-aware QUBO: **~11.9%**
- Return retention vs base QUBO: **~82.7%**
- Best drawdown profile among tested QUBO variants

#### ETF Robustness Study

- Turnover reduction vs base QUBO: **~37.7%**
- Turnover reduction vs correlation-aware QUBO: **~22.9%**

### Key Interpretation

The strongest result was not produced by static topology alone.

Topology became financially useful when coupled to allocation persistence, where persistent homology acted as a structural stabiliser rather than a standalone alpha signal.

---

# Module 02 — Curvature-Based Spectral-Gap Preconditioning

The second module studies the computational bottleneck underlying practical NISQ-TDA workflows.

In low-gap financial simplicial complexes, Laplacian spectral concentration dramatically increases estimator burden for Betti-number recovery and spectral filtering.

This module investigates whether targeted curvature-based graph reweighting can improve spectral conditioning while preserving topological invariants.

---

## Spectral Feasibility Results

### Low-Gap Financial Regimes

- Δ₁ spectral gap: **~0.037**
- Chebyshev burden proxy (M): **~24.2**

### Normal Financial Regimes

- Δ₁ spectral gap: **~0.140**
- Chebyshev burden proxy (M): **~16.1**

### Consequence

- Estimator burden increase in low-gap regimes: **~50%**

This directly links financial topology to NISQ estimator feasibility.

---

## Curvature-Based Intervention Results

### Targeted Forman-Style Curvature Reweighting

- Δ₁ gap increase: **~20–30%**
- Chebyshev proxy reduction: **~11%**
- β₁ preservation: **100%**
- Average modified edges: **~10**

### Naive / Ollivier-Style Reweighting

- Gap increase: **~8%**
- Proxy reduction: **~3%**

### Key Interpretation

The strongest intervention was not the most geometrically expensive one.

The best performance emerged from computationally cheap, spectrally targeted curvature reweighting that improved estimator feasibility while preserving topology.

---

# Module 03 — Topology-Aware Trading, Pricing, and QAE Allocation

The final module extends persistent topology from portfolio optimisation into dynamic trading, derivative pricing confidence, and quantum-compatible compute allocation.

The system constructs topology-aware stochastic market ensembles using calibrated GBM and Heston dynamics, then studies how persistent topological collapse relates to:

- volatility structure,
- downside exposure,
- pricing uncertainty,
- estimator difficulty,
- and adaptive allocation between classical and quantum-style pricing workflows.

---

## Regime-Aware Trading Results

### GBM

- Volatility reduction: **~27.35%**
- Downside reduction: **~27.21%**

### Heston

- Volatility reduction: **~20.22%**
- Downside reduction: **~20.13%**

---

## Topology as a Pricing-Confidence Signal

### Correlation Between Topology and Realised Volatility

- Heston correlation: **~ −0.96**

### Correlation Between Topology and Monte Carlo Pricing Uncertainty

#### GBM

- Correlation: **~ −0.93**

#### Heston

- Correlation: **~ −0.90**

These results suggest that topological collapse acts as a structural indicator of pricing instability and estimator difficulty.

---

# Topology-Guided QAE Allocation

The final stage introduces a topology-aware compute-allocation policy.

Rather than applying expensive QAE-style estimation uniformly, the system escalates computational resources only during topology-identified high-difficulty pricing regimes.

---

## Allocation Results

### Relative to Pure Classical Monte Carlo

- Hybrid error reduction: **~24–25%**

### Relative to Always-On QAE-Like Allocation

- Computational cost reduction: **~31–33%**

### QAE-Like Usage Rate

- Only **~9–18%** of pricing windows required QAE-like escalation

---

# Research Validation

Additional validation studies include:

- real-market calibration using SPY, QQQ, and IWM,
- robustness and policy-sensitivity analysis,
- spectral-gap difficulty correlation studies,
- Pareto frontier analysis,
- and topology–pricing uncertainty consistency checks.

### Key Correlations

#### Corr(Chebyshev burden, pricing uncertainty)

- GBM: **~0.987**
- Heston: **~0.967**

#### Corr(spectral gap, formal difficulty)

- Strong negative relationship across tested regimes

These results reinforce the connection between topological spectral structure and pricing-estimator feasibility.

---

# Repository Structure

modules/

├── 01_topology_regularised_qubo/
├── 02_curvature_spectral_gap_preconditioning/
└── 03_topology_trading_pricing_qae/

Each module contains:

figures,
result tables,
validation summaries,
methodological writeups,
and research outputs.



Important Limitations
1. QAE results use a QAE-like resource-scaling proxy rather than a hardware quantum implementation.
2. Trading and pricing experiments operate on calibrated stochastic systems rather than live execution infrastructure.
3. The repository represents a research framework and experimental prototype, not production financial infrastructure or investment advice.
Core Research Direction

This repository explores a broader question:

Can topology become an operational layer inside financial computation itself not merely for analysis, but for optimisation, estimator control, and quantum-compatible decision systems?
