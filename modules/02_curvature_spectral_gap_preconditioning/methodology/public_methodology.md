# Public Methodology Summary

This module studies curvature-based spectral-gap preconditioning for NISQ-TDA-style financial complexes.

The public repository includes result tables, figures, and high-level methodology, but excludes implementation notebooks to preserve research IP.

Core idea:
- Identify low spectral-gap regimes in financial simplicial complexes.
- Estimate Chebyshev/spectral burden proxies associated with Laplacian-based Betti estimation.
- Apply targeted curvature-based reweighting to improve spectral conditioning while preserving topology.
- Compare targeted Forman-style intervention against heavier Ollivier-style alternatives.

Main results:
- Low-gap Δ₁ gap: ~0.037
- Normal Δ₁ gap: ~0.140
- Low-gap estimator burden increase: ~50%
- Targeted Forman Δ₁ gap increase: ~20–30%
- Chebyshev proxy reduction: ~11%
- β₁ preservation: 100%
- Edges modified: ~10

Key interpretation:
The best preconditioner was not the most geometrically expensive one; it was the cheap, targeted spectral intervention.
