# Optimal Randomized Scheduling with a Predicted Order

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/optimal-randomized-scheduling-with-a-predicted-order.html) | [DOI](https://doi.org/10.5281/zenodo.25691463)

How much can randomization improve scheduling with a machine-learned prediction?

In non-clairvoyant scheduling on one machine, job sizes are unknown and the goal is to minimize the total completion time. This paper studies algorithms that receive only a predicted order of the jobs, are (1+δ)-competitive if the order is correct and R-competitive for every order. It proves that the optimal robustness of randomized algorithms is R = Θ(min{n, δ^(-1/3)}) for n jobs, compared with order δ^(-1/2) for deterministic algorithms, which answers an open question. The algorithm follows the predicted order and briefly tests a few random waiting jobs, which gives R ≤ 8.6 δ^(-1/3) + 12, and a matching lower bound shows that predicted job sizes do not improve the rate. For predicted sizes the exponent 1/3 was found concurrently.

Keywords: non-clairvoyant scheduling, algorithms with predictions, learning-augmented algorithms, consistency-robustness trade-off, total completion time

The [first release](main_old_2026-12-25.pdf) of December 25, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25645782)).
