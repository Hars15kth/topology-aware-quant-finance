
# Notebook 6 Conclusion: Higher-Order Betti Search

We extended the topology-QUBO pipeline from graph-level topology toward higher-order simplicial topology by computing β0, β1 and β2 on selected portfolio-induced clique complexes.

Across practical selected portfolio scales and filtration thresholds, β2 remained zero in the classically tractable regime.

This does not imply that β2 is irrelevant to market topology. Rather, it shows that the current explicit clique-complex enumeration pipeline reaches a boundary:

- At low thresholds, complexes become dense and cavities are filled.
- At high thresholds, complexes become sparse and higher-dimensional voids do not form.
- As K increases, clique expansion and persistence computation become increasingly expensive.
- β1 remains active and scale-sensitive, making it the immediate usable topology signal.
- β2 becomes a frontier signal that motivates a NISQ-TDA estimator backend.

Conclusion:
The current finance-facing topology-QUBO should remain β0/β1-driven, while β2 should be treated as a quantum-compatible extension requiring estimator methods beyond explicit classical enumeration.
