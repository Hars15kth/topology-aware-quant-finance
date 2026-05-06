
# Higher-Order Betti Search Conclusion

We searched for β2 signal in selected market subcomplexes across:
- K = 15, 18, 20 selected assets
- ε = 0.50, 0.55, 0.60, 0.65 correlation thresholds

Result:
β2 remained zero across all tested practical portfolio scales and filtrations.

Interpretation:
The correlation-clique complexes are either:
1. dense enough that higher-dimensional cavities are filled by clique expansion, or
2. sparse enough that the necessary 2-dimensional void structure never forms.

However, β1 is highly active and scale-sensitive, indicating that the useful higher-order structure
for this dataset lies in persistent cycle geometry rather than β2 cavities.

Decision:
Do not force β2 into the QUBO objective for this setup. The scientifically correct next step is
a multi-scale β1 / cycle-stability topology-QUBO extension.
