
# Curvature-Gap Preconditioning Result

We tested curvature-based preconditioning as a way to reduce the spectral-gap bottleneck in
NISQ-TDA-style Chebyshev Betti estimation.

The naive Forman reweighting strategy did not improve the NISQ-relevant scaled Δ1 gap in the
low-gap regime. In fact, it slightly worsened the scaled gap and increased the Chebyshev burden.

The gap-targeted Forman strategy behaved differently.

In the low-gap regime:

- Naive Forman, α=0.75:
  - scaled gap ratio ≈ 0.956
  - Chebyshev degree reduction ≈ -2.3%

- Gap-targeted Forman, α=0.75:
  - scaled gap ratio ≈ 1.298
  - Chebyshev degree reduction ≈ 11.1%
  - β1 preservation rate = 100.0%

Interpretation:

Curvature alone is not sufficient. The useful preconditioner is curvature-informed but spectrally targeted:
it boosts only those edges that have high mass in the smallest nonzero Δ1 eigenmode and are geometrically
bottleneck-like.

This directly targets the NISQ-TDA bottleneck:

small δ
→ high Chebyshev degree M
→ greater circuit / estimator burden

The result shows that a targeted curvature preconditioner can enlarge the NISQ-relevant Δ1 spectral gap,
reduce the Chebyshev approximation burden, and preserve the underlying β1 topology.

This makes curvature-gap preconditioning a plausible algorithmic module upstream of Chebyshev/Hutchinson
or future NISQ-TDA Betti estimation.
