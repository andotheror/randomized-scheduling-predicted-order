# Optimal Randomized Scheduling with a Predicted Order

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/optimal-randomized-scheduling-with-a-predicted-order.html) | [DOI](https://doi.org/10.5281/zenodo.25753676) | [alphaXiv](https://www.alphaxiv.org/abs/2701.randomized-scheduling-predicted-order)

Jobs of unknown sizes are scheduled on one machine to minimize the total completion time, with the help of a predicted order. An algorithm should be within a factor $1+\delta$ of the optimum if the prediction is correct, and within a factor $R$ always. For deterministic algorithms the best possible $R$ is of order $\delta^{-1/2}$, and Benomar and Perchet (2026) ask whether randomization helps if only an order is predicted. We ask how this improvement depends on confidence and on the amount of randomness available. We show that randomization helps and that the best $R$ for randomized algorithms is of order $\min\{n,\delta^{-1/3}\}$ for $n$ jobs. No algorithm with predicted sizes is better, up to a constant. For predicted sizes the exponent $\frac13$ was found concurrently. Our algorithm follows the predicted order and processes only a few randomly chosen waiting jobs for a short time. Its analysis is short and gives $R\le8.6\,\delta^{-1/3}+12$. The algorithm can also tolerate orders that are correct up to a constant factor in the sizes, without a loss when the prediction is correct. For a worst-case guarantee with failure probability $\beta\le1/4$, the optimal ratio has order $\min\{n,\delta^{-1/2},(\log(1/\beta)/\delta)^{1/3}\}$. For large job counts, $\Theta(\delta^{-1/3})$ random seeds are necessary and sufficient for the optimal expected rate. We also give the sharp trade-off for simultaneous constraints on confidence and seed count.

Research question: Can randomization improve nonclairvoyant scheduling when the prediction gives only the order of jobs? The optimal expected robustness improves even without predicted processing times.

Keywords: algorithms with predictions, non-clairvoyant scheduling, consistency, robustness, randomization

[Supplementary material](supplement.zip)

The [first release](main_old_2026-12-25.pdf) of December 25, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25645782)).
