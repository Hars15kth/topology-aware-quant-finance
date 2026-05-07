# Topology-Aware Quantitative Finance

A research framework for topology-aware quantitative finance integrating:

- topology-regularised QUBO portfolio optimisation,
- curvature-driven spectral-gap engineering for NISQ-TDA feasibility,
- topology-aware trading and pricing systems,
- and topology-guided quantum-compatible estimator allocation.

The repository develops a single connected thesis:

> Persistent topology is not merely descriptive structure in financial data.  
> When coupled to optimisation, spectral conditioning, and estimator selection, topology becomes an operational control signal for portfolio stability, regime adaptation, pricing confidence, and quantum-compatible financial computation.

---

# Research Architecture

The repository is organised as a progressive three-stage research pipeline:

```text
rolling market geometry
→ topology-aware optimisation
→ higher-order topology bottlenecks
→ spectral-gap feasibility analysis
→ curvature preconditioning
→ topology-aware trading/pricing systems
→ topology-guided compute allocation
```

The progression is intentional:

- **Module 01** establishes that topology is financially actionable.
- **Module 02** studies the computational bottleneck created by topology extraction itself.
- **Module 03** extends topology into dynamic trading, pricing, and estimator allocation systems.

---

# Module 01 — Topology-Regularised QUBO Portfolio Optimisation

The first module studies whether persistent topology can be inserted directly into portfolio-selection objectives through topology-regularised QUBOs.

Experiments were conducted on rolling financial correlation structures derived from:

-large-cap US equity universes
-cross-asset ETF systems spanning equities, treasuries, commodities, FX, and real-estate exposures.

Financial markets are treated as rolling simplicial complexes constructed from correlation structure:

```text
market data
→ rolling correlation graph
→ Vietoris–Rips complex
→ persistent topology
→ topology-aware optimisation
```

The optimisation framework combines:

- rolling market topology,
- persistent homology,
- topology-aware allocation regularisation,
- persistence-aware portfolio trajectories,
- and rolling backtest validation.

The optimisation objective follows the form:

$$ H(x)=H_{\text{base}}(x)+\gamma_{\text{top}}H_{\text{top}}(x)+\gamma_{\text{persist}}\left(1-\mathrm{overlap}(x_t,x_{t-1})\right) $$

where persistent topology acts as a structural regulariser over rolling portfolio trajectories.

The module is motivated by investigation of the relevance of topological invariants in finance-grounded simplicial data and the NISQ-TDA paradigm introduced in:  **Topological Data Analysis on Noisy Quantum Computers**  (arXiv:2209.09371v4)

where Betti-number estimation is reformulated through spectral filtering on simplicial Laplacians rather than direct diagonalisation.
The central finding is that topology becomes financially useful when coupled to allocation persistence.

## Main Outcomes

- ~20–38% turnover reduction relative to baseline QUBOs,
- improved drawdown behaviour,
- stable performance across equities and ETFs,
- and higher-order topology emergence near the classical combinatorial frontier.

The module therefore establishes the practical motivation for topology-aware quantum extensions:

```text
higher-order financial topology
becomes computationally valuable
precisely where classical simplicial analysis
begins to fail
```

---

# Module 02 — Curvature-Based Spectral-Gap Preconditioning

The second module studies the computational bottleneck underlying practical NISQ-TDA workflows.

The experiments operate on portfolio-induced simplicial complexes generated from rolling financial correlation geometries, including:

-dense equity dependency structures,
-ETF macro-factor complexes,
-and higher-order clique-complex expansions approaching combinatorial scaling limits

Within the NISQ-TDA framework (arXiv:2209.09371v4), topology estimation depends on spectral filtering over simplicial Laplacians:

$$ \beta_k=\dim\ker(\Delta_k) $$

The spectral difficulty is governed approximately by:

$$ M\propto\frac{1}{\sqrt{\delta_k}} $$

where:

- \(\Delta_k\) is the \(k\)-dimensional Hodge Laplacian,
- \(\delta_k\) is the simplicial spectral gap,
- and \(M\) is the Chebyshev filtering burden proxy.

The core bottleneck becomes:

```text
small spectral gap
→ large Chebyshev degree
→ higher estimator burden
→ reduced NISQ feasibility
```

This module investigates whether targeted curvature-based graph reweighting can improve spectral conditioning while preserving topological invariants in financial complexes.

## Main Outcomes

- low-gap financial regimes naturally emerge in portfolio-induced complexes,
- estimator burden increases by ~50% in low-gap regimes,
- targeted Forman-style interventions improve spectral gaps by ~20–30%,
- Chebyshev burden proxies reduce by ~11%,
- topology preservation remains effectively intact,
- and spectrally targeted curvature interventions outperform heavier geometric alternatives.

The key insight is that:

> the strongest preconditioner was not the most geometrically expensive one,  
> but the most spectrally targeted and computationally efficient.

This module therefore transforms topology extraction itself into an optimisation problem.

---

# Module 03 — Topology-Aware Trading, Pricing, and QAE Allocation

The final module extends persistent topology from portfolio optimisation into stochastic-process geometry, dynamic trading systems, pricing confidence estimation, and topology-guided compute allocation.

The system operates on market-calibrated stochastic ensembles using:

-SPY/QQQ/IWM-derived calibration statistics,
-GBM and Heston stochastic-volatility processes,
-Monte Carlo path ensembles,
-delay-coordinate geometric embeddings of simulated path trajectories.

The system constructs topology-aware stochastic ensembles using calibrated GBM and Heston dynamics:

```text
market calibration
→ stochastic path ensembles
→ delay-coordinate geometry
→ persistent topology
→ stress / pricing signals
→ adaptive financial + computational decisions
```

Persistent topology collapse is studied as a structural indicator of:

- volatility expansion,
- downside risk,
- pricing uncertainty,
- estimator difficulty,
- and computational escalation requirements.

A topology-aware difficulty functional is constructed to control estimator escalation:

$$\mathrm{difficulty} = 0.5\,r_{\mathrm{topology}} + 0.5\,r_{\mathrm{uncertainty}} $$
allowing adaptive allocation between classical Monte Carlo, refined Monte Carlo, and QAE-like estimation workflows.

The module integrates:

- topology-aware exposure control,
- volatility posture adaptation,
- pricing-confidence estimation,
- unified trading/pricing decision systems,
- and topology-guided QAE-like allocation.

## Main Outcomes

- topology-driven exposure control materially reduced realised risk,
- topology strongly tracked pricing uncertainty,
- topology collapse aligned with volatility stress,
- hybrid topology-guided allocation reduced pricing error by ~25%,
- computational cost reduced by ~31–33% relative to always-on QAE-style allocation,
- and only ~9–18% of pricing windows required quantum-like escalation.

The central computational principle becomes:

> computation should adapt to structure  
> rather than being applied uniformly

---

# Integrated Research Insight

Together, the three modules establish a unified progression:

### Layer 1 — Financial Structure

Topology improves portfolio stability and allocation persistence.

### Layer 2 — Computational Limitation

Higher-order topology becomes classically fragile in dense financial complexes.

### Layer 3 — Spectral Bottleneck

Low simplicial spectral gaps increase NISQ-TDA estimator burden.

### Layer 4 — Algorithmic Solution

Targeted curvature preconditioning improves topology-estimation feasibility.

### Layer 5 — Operational Extension

Topology becomes a live control signal for:

- trading,
- pricing confidence,
- volatility posture,
- and compute allocation.

---

# Repository Structure

```text
modules/
├── 01_topology_regularised_qubo/
├── 02_curvature_spectral_gap_preconditioning/
└── 03_topology_trading_pricing_qae/
```

Each module contains:

- methodological summaries,
- figures,
- validation outputs,
- result tables,
- robustness studies,
- and research artifacts.

Implementation notebooks and core internal orchestration logic are intentionally excluded to preserve research IP.

---

# Important Limitations

- QAE results use QAE-like resource-scaling proxies rather than hardware quantum implementations.
- Trading and pricing experiments operate on calibrated stochastic systems rather than live execution infrastructure.
- Spectral feasibility analysis is estimator-proxy based rather than hardware benchmarked.
- The repository represents a research framework and experimental prototype, not production financial infrastructure or investment advice.

---

# Core Research Direction

This repository explores a broader question:

> Can topology become an operational layer inside financial computation itself —
> not merely for analysis, but for optimisation, estimator control, spectral conditioning, and quantum-compatible decision systems?
