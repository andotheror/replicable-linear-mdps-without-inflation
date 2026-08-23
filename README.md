# Replicable Linear MDPs Without Accuracy or Horizon Inflation

## Abstract

Replicable learning requires two executions on independent data and shared internal randomness to return exactly the same output. For linear Markov decision processes, the first provable methods obtain this stability by replicating regression parameters, at a cost of eighth-order accuracy and very high horizon dependence. We show that this loss is not intrinsic. For discounted linear transition models with $K$ anchor state-action pairs, we give a polynomial-time, exactly $\rho$-replicable policy estimator using

$$\widetilde O\\\\\\!\left(\frac{K^2}{\rho^2}\left[\frac{1}{(1-\gamma)^3\varepsilon^2}+\frac{1}{(1-\gamma)^4}\right]\right)$$

simulator calls in the worst case and one fewer factor of $1/\rho$ in expectation. In the standard high-accuracy regime, this preserves the minimax $(1-\gamma)^{-3}\varepsilon^{-2}$ dependence of nonreplicable planning. The proof introduces a variance-sensitive replicable lower confidence bound and a heterogeneous adaptive composition theorem, then compiles them into a monotone variance-reduced planner. We also prove a matching lower bound, up to logarithms, for parallel generative sampling. The reduction uses rare Bernoulli coordinates and is tight simultaneously in feature dimension, horizon, accuracy, and replicability. A secondary compiler applies beyond anchor models under stable signed interpolation.

## Contributions

Our results provide: (i) the first efficient exact-replicability rate for anchor linear MDPs that preserves the optimal accuracy and horizon exponents, (ii) a variance-sensitive replicable one-sided confidence primitive, (iii) heterogeneous adaptive composition with optimal local budgets, (iv) a matching parallel-sampling lower bound based on rare high-dimensional coins, and (v) a broader stable-interpolation compiler that does not require anchor nonnegativity but has weaker horizon dependence.

## Keywords

replicability, linear Markov decision processes, reinforcement learning theory, discounted MDPs, policy estimation, sample complexity

## Files

- `main_2026-08-13.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-13.pdf.ots`.
- source: `iclr2027_conference.bst`, `iclr2027_conference.sty`, `main_2026-08-13.tex`, `math_commands.tex`, `references.bib`.
- also: `main_2026-08-13.bbl`.
