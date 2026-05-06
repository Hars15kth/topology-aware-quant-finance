
# Finance Bridge: Curvature-Gap Preconditioning in Portfolio Topology

This module connects the curvature-gap preconditioning result to the behaviour of the
topology-regularised portfolio optimisation system.

## 1. Empirical observation from portfolio complexes

Using rolling portfolio-induced simplicial complexes:

- Low Δ1 spectral-gap regimes do not significantly increase turnover:
  - Low-gap avg turnover: 0.648
  - Normal/high-gap avg turnover: 0.638
  - Turnover difference: 1.4%

- However, they strongly increase NISQ-TDA estimator burden:
  - Low-gap avg Chebyshev proxy M: 24.20
  - Normal/high-gap avg M: 16.14
  - Increase in estimator burden: 49.9%

## 2. Interpretation

Low Δ1 spectral gap does not directly correspond to extreme portfolio turnover in this sample.

Instead, it indicates a regime where:

- the topology (β1 cycles) becomes spectrally near-degenerate  
- the Hodge Laplacian is poorly conditioned  
- Chebyshev-based Betti estimation becomes significantly more expensive  

This is the critical link:

    financial data → portfolio-induced topology → low Δ1 gap → higher estimator burden

## 3. Role of curvature-gap preconditioning

In this low-gap regime:

- Naive curvature reweighting fails:
  - gap ratio ≈ 0.956
  - M reduction ≈ -2.3%

- Gap-targeted curvature preconditioning succeeds:
  - gap ratio ≈ 1.298
  - M reduction ≈ 11.1%
  - β1 preservation ≈ 100.0%

## 4. Finance-relevant conclusion

The importance of curvature-gap preconditioning is not that it directly improves portfolio
performance metrics.

Its importance is structural:

- Portfolio optimisation relies on stable and reliable topology extraction  
- The hardest regimes to estimate (low Δ1 gap) occur naturally in rolling financial data  
- These regimes impose ~50% higher NISQ-TDA estimator burden  

Gap-targeted curvature preconditioning reduces this burden while preserving topology.

## 5. Final statement

This establishes curvature-gap preconditioning as a finance-relevant infrastructure layer:

    it improves the reliability and efficiency of topology extraction
    inside a portfolio optimisation pipeline,
    precisely in the regimes where the estimator is most strained.

This makes it a natural upstream module for Chebyshev/Hutchinson estimators
and future NISQ-TDA implementations.
