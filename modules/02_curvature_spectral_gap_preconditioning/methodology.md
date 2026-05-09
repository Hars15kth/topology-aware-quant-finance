# Spectral-Gap Preconditioning for NISQ-TDA Financial Complexes

This module studies the spectral bottleneck that emerges when topology-aware portfolio optimisation is extended toward higher-order topological estimation and NISQ-TDA-style workflows.

The public repository includes result tables, figures, and high-level methodology, but excludes implementation notebooks to preserve research IP.

---

# From Portfolio Topology to NISQ-TDA

Module-1 established that rolling financial correlation complexes can be used directly inside a topology-regularised QUBO allocation framework.

The topology layer was constructed through:

$$
A_{ij}(t)=\mathbf{1}\{\rho_{ij}(t)\geq\varepsilon\}
$$

where:

- $\rho_{ij}(t)$ is the rolling correlation,
- and $\varepsilon$ is the filtration threshold.

This induced a rolling simplicial complex:

- nodes $\rightarrow$ assets,
- edges $\rightarrow$ correlated asset pairs,
- triangles $\rightarrow$ higher-order dependency structure,
- tetrahedra $\rightarrow$ higher-order market closure structure.

The optimisation layer used persistent structural quantities:

- $\beta_0$ $\rightarrow$ fragmentation / connected components,
- $\beta_1$ $\rightarrow$ cyclic dependency structure,
- $\chi_k$ $\rightarrow$ normalised Betti signal.

The resulting topology-QUBO framework successfully improved allocation stability across both equities and ETFs.

However, the higher-order topology study revealed a critical limitation:

```text
β₂-relevant regimes emerged precisely where classical topology extraction became combinatorially fragile.
```

This created the transition to NISQ-TDA.

---

# NISQ-TDA Spectral Formulation

The module follows the spectral-topological formulation used in NISQ-TDA workflows:

$$
\beta_k=\dim\ker(\Delta_k)
$$

where:

$$
\Delta_k=d_k^\dagger d_k+d_{k-1}d_{k-1}^\dagger
$$

is the combinatorial Hodge Laplacian.

Rather than explicit diagonalisation, Betti estimation is treated through:

- scaled Laplacian operators,
- Chebyshev spectral filtering,
- and stochastic trace estimation.

The key computational bottleneck is the spectral gap:

$$
\delta_k
$$

since estimator burden scales inversely with spectral separation.

Small spectral gaps require larger Chebyshev degree:

$$
M\propto\frac{1}{\sqrt{\delta_k}}
$$

which increases estimator complexity.

---

# Spectral Bottleneck Discovery

Using portfolio-induced financial complexes, the project identified naturally occurring low-gap regimes.

| Regime | $\Delta_1$ Spectral Gap | Chebyshev Burden Proxy ($M$) |
|---|---:|---:|
| Low-Gap Financial Regime | ~0.037 | ~24.2 |
| Normal Financial Regime | ~0.140 | ~16.1 |

Key result:

- estimator burden increased by ~50% in low-gap financial regimes.

Importantly:

```text
the dominant shift occurred in estimator burden,
not in ordinary portfolio turnover metrics.
```

This means the computational instability was intrinsic to topology extraction itself.

The project therefore demonstrated that:

```text
financial correlation geometry naturally produces regimes
where topology becomes computationally difficult to estimate.
```

---

# Curvature-Based Spectral Preconditioning

The central question became:

```text
Can spectral conditioning be improved
without destroying the topology being estimated?
```

The module explored curvature-based graph reweighting as a preconditioning mechanism.

The core intervention used curvature-aware edge reweighting:

$$w_{ij}^{new}=w_{ij}+\lambda\.\sigma\.\left(-\mathrm{Ric}(e_{ij})\right)$$

where:

- $w_{ij}$ is the original edge weight,
- $\mathrm{Ric}(e_{ij})$ is the edge curvature,
- $\sigma(\cdot)$ is a positive activation function,
- and $\lambda$ controls intervention strength.

Intuitively:

```text
negatively curved bottleneck edges
receive targeted reinforcement,
increasing spectral separation
while preserving global topology.
```

---

# Naive Curvature Intervention

Initial global curvature reweighting approaches failed to meaningfully improve spectral feasibility.

In particular:

- naive/global Forman interventions often distorted scaling behaviour,
- while Ollivier-style approaches produced only modest gap improvement.

---

# Targeted Spectral-Curvature Intervention

The successful approach used:

```text
low-gap spectral localisation
+
targeted curvature-aware edge intervention
```

rather than global graph modification.

The intervention selectively reweighted bottleneck edges associated with low-gap spectral structure while preserving the topology of the complex.

---

# Main Results

## Targeted Forman-Style Preconditioning

| Metric | Result |
|---|---:|
| $\Delta_1$ gap increase | ~20–30% |
| Chebyshev burden reduction | ~11% |
| $\beta_1$ preservation | 100% |
| Average modified edges | ~10 |

Key property:

```text
minimal intervention
→
substantial spectral improvement
```

---

# Strategic Curvature Comparison

| Method | Gap Improvement | Burden Reduction |
|---|---:|---:|
| Targeted Forman | ~30% | ~11% |
| Naive Ollivier | ~8% | ~3% |
| Targeted Ollivier | ~8% | ~3% |

The strongest result did not come from the most geometrically expensive curvature construction.

Instead:

```text
the best preconditioner was the computationally cheap,
spectrally targeted intervention.
```

---

# Structural Interpretation

This module establishes four connected layers:

| Layer | Insight |
|---|---|
| Application | topology improves portfolio stability |
| Limitation | higher-order topology becomes classically fragile |
| Bottleneck | low spectral gap increases NISQ estimator burden |
| Solution | targeted curvature preconditioning reduces estimator cost |

The key conclusion is therefore:

```text
In addition to being an abstract geometric modification, Curvature-preconditioning for spectral gap enhancement 
is a finance-relevant algorithmic layer that improves
the feasibility of NISQ-TDA-style topology extraction
precisely in the regimes where the estimator becomes most strained.
```
