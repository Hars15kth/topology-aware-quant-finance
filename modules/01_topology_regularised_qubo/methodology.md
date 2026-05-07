# Methodology — Topology-Regularised QUBO Portfolio Optimisation

## Overview

This module studies whether persistent topological structure can act as a stabilising regulariser inside portfolio-selection QUBOs.

The framework is motivated by the NISQ-TDA paradigm introduced in *Topological Data Analysis on Noisy Quantum Computers*, where Betti-number estimation is reformulated through spectral filtering over simplicial Laplacians rather than direct combinatorial diagonalisation.

The objective of this module is therefore twofold:

1. determine whether topology-derived structure is financially useful inside optimisation,
2. determine whether the resulting topology pipeline naturally motivates a scalable NISQ-TDA backend.

The repository exposes:
- result tables,
- validation outputs,
- figures,
- ablations,
- and high-level methodology,

while withholding implementation-level optimisation and estimator details.

---

# Market Representation

The portfolio system operates on rolling market geometry rather than static covariance snapshots.

For each rolling window:

- daily adjusted-close prices are converted into log returns,
- Ledoit–Wolf covariance shrinkage is applied,
- rolling correlation matrices are constructed,
- and the market is represented as a time-indexed dependency graph.

For each pair of assets:

$$
A_{ij}(t)=\mathbf{1}\{\rho_{ij}(t)\geq \varepsilon\}
$$

where:
- $\rho_{ij}(t)$ is the rolling correlation,
- and $\varepsilon$ is the filtration threshold.

This graph induces a clique/Vietoris–Rips-style simplicial complex:

- nodes $\rightarrow$ assets,
- edges $\rightarrow$ correlated asset pairs,
- triangles $\rightarrow$ fully connected triples,
- tetrahedra $\rightarrow$ higher-order dependency structure.

The market is therefore treated as a deforming geometric object rather than a static correlation matrix.

---

# Topological Features

For each rolling complex, persistent structural quantities are extracted:

- $\beta_0$ $\rightarrow$ connected components / fragmentation,
- $\beta_1$ $\rightarrow$ cyclic dependency structure,
- $\chi_k$ $\rightarrow$ normalised Betti signal,
- $D_{top}$ $\rightarrow$ topology deformation across windows.

The topology signal is interpreted structurally:

- $\beta_0$ controls fragmentation and persistence,
- $\beta_1$ captures cyclic dependency geometry,
- and temporal topology variation measures regime deformation.

This allows market instability to be represented geometrically rather than purely statistically.

---

# Portfolio Optimisation Formulation

The baseline binary portfolio-selection QUBO is:

$$H_{base}(x)=\lambda_r x^T \Sigma x-\lambda_\mu \mu^T x+\lambda_b\left(\sum_i x_i-K\right)^2$$

with binary portfolio variables:

$$x_i \in \{0,1\}$$

where:

- $x_i = 1$ indicates asset inclusion,
- $\Sigma$ is the shrunk covariance matrix,
- $\mu$ is the rolling expected-return vector,
- and $K$ is the target portfolio size.

The system compares:

1. base QUBO,
2. correlation-regularised QUBO,
3. topology-regularised QUBO.

The correlation baseline uses:

$$H_{corr}=H_{base}+\lambda_c\sum_{i,j;\,i\neq j}\rho_{ij}x_i x_j$$

This isolates whether topology contributes information beyond pairwise correlation suppression.

---

# Why the Initial Topology Model Failed

The first topology formulation used a static structural penalty:

$$H_{top}=|\chi_0(x)-\chi_0^{target}|+|\chi_1(x)-\chi_1^{target}|$$

This initially failed to materially improve turnover stability.

The reason was structural:

```text
static topology similarity
≠
allocation persistence across rebalances
```

A portfolio may preserve similar topological signatures while replacing many of its constituents.

The topology term therefore needed to be coupled directly to allocation trajectory stability.

---

# Persistence-Regularised Topology QUBO

The successful system introduced explicit persistence regularisation:

$$H_{total}=H_{base}+\gamma_{top}H_{top}+\gamma_{persist}(1-overlap(x_t,x_{t-1}))$$

with overlap defined using Jaccard similarity:

$$overlap(A,B)=\frac{|A\cap B|}{|A\cup B|}$$

This transformed the optimisation problem from:

select a good portfolio

into:

construct a stable trajectory of evolving portfolio subcomplexes

The key tuned region was:

K=10
ε=0.5
γ
top
	​

=2.0
γ
persist
	​

=10.0

The persistence term produced the dominant stability improvement.

Main Results in 
Equity Universe

The realised rolling backtest produced:

| Model | Annual Return | Annual Volatility | Sharpe | Max Drawdown | Turnover |
|---|---:|---:|---:|---:|---:|
| Base QUBO | 21.6% | 19.7% | 1.09 | -35.9% | 79.4% |
| Correlation QUBO | 19.3% | 18.7% | 1.04 | -35.1% | 72.2% |
| Topology QUBO | 17.9% | 19.8% | 0.93 | -33.7% | 63.6% |

### Derived Results

- turnover reduction vs base QUBO: ~19.8%
- turnover reduction vs correlation QUBO: ~11.9%
- return retention vs base QUBO: ~82.7%

The topology-QUBO produced:

- the lowest realised turnover,
- the strongest drawdown profile,
- and the best return-per-turnover tradeoff.

---

# ETF Robustness Study

The robustness experiment used cross-asset ETFs spanning:

- equities,
- treasuries,
- commodities,
- real estate,
- and macro-factor exposures.

The realised turnover results were:

| Model | Turnover |
|---|---:|
| Base QUBO | 0.503 |
| Correlation QUBO | 0.406 |
| Topology QUBO | 0.313 |

This demonstrates that the stabilising effect is not equity-specific.

The topology signal appears linked to structural geometry of the market complex itself.

Ablation Results

The topology penalty was decomposed into:

β0-only,

β1-only,

and combined (β0,β1) regularisation.

The results showed:

β0 stabilises fragmentation and persistence,
β1 preserves cyclic dependency structure,
combined topology produces the strongest balance between stability and retained performance.

The topology term is therefore interpretable rather than black-box.

NISQ-TDA Compatibility Layer

The module also implements a classical proxy of the NISQ-TDA estimator path:

simplicial complex
→ boundary operators
→ Hodge Laplacian Δ_k
→ scaled Laplacian
→ Chebyshev spectral filtering
→ stochastic trace estimation
→ approximate χ_k recovery

This mirrors the estimator logic of the NISQ-TDA framework:
Betti quantities are treated as kernel dimensions of combinatorial Laplacians rather than explicit simplex enumeration outputs.

The proxy tracks:

spectral gap δ,
Chebyshev degree M,
estimator burden,
approximation error,
and rolling topology stability.

This establishes the bridge to Module 02.

The topology-QUBO becomes computationally interesting precisely when higher-order simplicial structure approaches classical scaling fragility.

Higher-Order Topology and Scaling Boundary

The project then explored whether the framework could extend beyond (β0,β1) into β2-level topology.

The key result was:

nontrivial β2 signals emerged only near regions of combinatorial simplex explosion.

Representative scaling:

| Portfolio Size | Avg Tetrahedra |
|---|---:|
| K = 10 | ~47 |
| K = 20 | ~1179 |
| K = 25 | ~3078 |
| K = 30 | ~6877 |

The important observation was:

β₂-plausible regions overlapped directly with classically fragile regions.

This creates the motivation for the NISQ-TDA extension path explored in Module 02.

The project therefore separates:

financial optimisation logic,
from:
topology estimation backend.

The optimisation layer remains stable, while the topology estimator can evolve from:

exact classical computation,
to Chebyshev/Hutchinson approximation,
to future NISQ-TDA implementations.
