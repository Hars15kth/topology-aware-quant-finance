# Module 02 — Curvature-Based Spectral-Gap Preconditioning

This module studies the computational bottleneck underlying NISQ-TDA-style topology estimation in financial simplicial complexes.

Building directly on the topology-QUBO pipeline from Module 01, the objective here is to determine why higher-order topology extraction becomes computationally difficult in realistic market regimes, and whether targeted spectral interventions can improve estimator feasibility without destroying topological structure.

The module investigates:

- Hodge-Laplacian spectral behaviour,
- low-gap financial regimes,
- Chebyshev estimator burden,
- higher-order Betti feasibility,
- and curvature-based spectral preconditioning.

The core focus is the spectral gap:

$$\delta_k=\lambda_{min}^{+}(\Delta_k)$$

which governs the difficulty of Laplacian-based topology estimation in NISQ-TDA-style workflows.

---

# Included Components

- Laplacian spectral-gap analysis,
- NISQ-TDA estimator burden proxies,
- higher-order Betti feasibility frontier,
- curvature-based spectral preconditioning,
- targeted Forman-style reweighting,
- strategic Ollivier-curvature comparison,
- and topology-preservation validation.

---

# Main Results

## Spectral Bottleneck Discovery

| Financial Regime | $\Delta_1$ Gap | Chebyshev Proxy ($M$) |
|---|---|---|
| Low-gap regime | ~0.037 | ~24.2 |
| Normal regime | ~0.140 | ~16.1 |

### Key Observation

- estimator burden increase in low-gap regimes: ~50%

This establishes that realistic financial topology naturally produces computationally difficult NISQ-TDA regimes.

---

# Curvature-Based Spectral Intervention

The targeted curvature intervention selectively reweights bottleneck edges using curvature-aware spectral conditioning:

$$w_{ij}^{new}=w_{ij}+\lambda\.\sigma\left(-\mathrm{Ric}(e_{ij})\right)$$

where low-curvature bottleneck edges receive adaptive reweighting designed to enlarge the Laplacian spectral gap while preserving topology.

---

# Targeted Forman-Style Results

| Metric | Result |
|---|---|
| $\Delta_1$ gap increase | ~20–30% |
| Chebyshev proxy reduction | ~11% |
| $\beta_1$ preservation | 100% |
| average modified edges | ~10 |

---

# Strategic Ollivier Comparison

| Method | Gap Improvement | Proxy Reduction |
|---|---|---|
| Targeted Forman | ~20–30% | ~11% |
| Naive / Targeted Ollivier | ~8% | ~3% |

---

# Key Interpretation

The strongest preconditioner was not the most geometrically expensive one.

The best performance emerged from spectrally targeted, computationally efficient curvature reweighting that improved NISQ-TDA estimator feasibility while preserving financial topology.

This module therefore establishes:

```text
topology-QUBO
→ higher-order topology bottleneck
→ low spectral-gap regimes
→ estimator burden growth
→ targeted curvature preconditioning
→ improved NISQ-TDA feasibility
```
