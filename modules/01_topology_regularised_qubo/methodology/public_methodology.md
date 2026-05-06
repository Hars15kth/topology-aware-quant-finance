# Public Methodology Summary

This module studies topology-regularised QUBO portfolio optimisation.

The public repository includes result tables, figures, and high-level methodology, but excludes implementation notebooks to preserve research IP.

Core idea:
- Construct rolling market complexes from financial correlation structure.
- Extract Betti/topology-derived structural features.
- Insert topology-informed persistence/stability terms into a QUBO portfolio-selection objective.
- Compare against base QUBO and correlation-regularised variants.

Main results:
- Equity turnover reduction vs base QUBO: ~19.8%
- Equity turnover reduction vs correlation QUBO: ~11.9%
- Return retention vs base QUBO: ~82.7%
- ETF turnover reduction vs base QUBO: ~37.7%
- ETF turnover reduction vs correlation QUBO: ~22.9%

Key interpretation:
Static topology alone was insufficient; topology became useful when coupled to allocation persistence.
