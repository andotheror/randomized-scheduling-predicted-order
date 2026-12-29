# Optimal Randomized Scheduling with a Predicted Order

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/optimal-randomized-scheduling-with-a-predicted-order.html) | [DOI](https://doi.org/10.5281/zenodo.25753676)

How much randomness does a scheduler need to benefit from a predicted job order without knowing any processing times?

Consider preemptive single-machine scheduling with total completion time as the objective. For n jobs and a competitive ratio of at most 1 + δ on correct orders, the optimal expected worst-case ratio has order min{n, δ^(−1/3)} against a fixed input. Even predictions of exact job lengths cannot improve this order. A scheduler probes waiting jobs while following the proposed order, and the analysis also covers approximate order predictions. Separate matching bounds quantify how a prescribed failure probability and a finite number of random seeds change the attainable robustness.

Keywords: algorithms with predictions, non-clairvoyant scheduling, consistency, robustness, randomization

[Supplementary material](supplement.zip)

The [first release](main_old_2026-12-25.pdf) of December 25, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25645782)).
