# Public Methodology Summary

This module studies topology-aware trading, pricing-confidence, and QAE-like compute allocation.

The public repository includes result tables, figures, and high-level methodology, but excludes implementation notebooks to preserve research IP.

Core idea:
- Calibrate GBM/Heston stochastic path ensembles using real market statistics.
- Construct delay embeddings of path ensembles.
- Extract persistent topology and topology-collapse signals.
- Use topology to drive exposure control, volatility posture, pricing confidence, and estimator allocation.
- Escalate from classical MC to refined MC to QAE-like estimation based on topology-derived pricing difficulty.

Main results:
- GBM volatility reduction: ~27.35%
- Heston volatility reduction: ~20.22%
- Corr(topology, MC pricing uncertainty), GBM: ~-0.93
- Corr(topology, MC pricing uncertainty), Heston: ~-0.90
- QAE-like allocation error reduction vs MC: ~24–25%
- Cost reduction vs always-QAE-like estimator: ~31–33%
- Robustness median error reduction: ~38.3% GBM, ~47.6% Heston
- Corr(Chebyshev burden, pricing uncertainty): ~0.987 GBM, ~0.967 Heston

Key interpretation:
Topology acts as a regime, pricing-confidence, and compute-allocation signal.
