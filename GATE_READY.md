# Reproduction release gate

Repository: MachineLearning-Nerd/icml26-diffusion-flow-matching
Legacy repository: MachineLearning-Nerd/icml26-repro-zl3akehFBq-flow-matching
Paper: Diffusion Flow Matching: Dimension-Improved KL Bounds and Wasserstein Guarantees
arXiv: 2606.16610
OpenReview: zl3akehFBq

## Gate decision

| Gate | Decision |
|---|---|
| Evidence release gate | PASSED |
| Strict publication gate | NOT_READY |
| Current local contract result | Six VERIFIED_SCOPED claims |
| Official live score | 5/12 at judged revision 22e4c6cc |
| Candidate under evaluation | adc03f7da795a88a5c7aaa19aa44ea6c2787c78a |

The evidence release is ready for inspection and reproduction. The strict
publication gate is not ready because the repository tests exact solvable
specializations, displayed source factors, and the derivative-transfer
mechanism; it does not independently formalize every universal stochastic
inequality in Theorems 1–4 or the full consequence chain.

## Claim matrix

| Claim | Source location | Evidence produced | Status | Remaining boundary |
|---|---|---|---|---|
| C1 | Theorem 1 | 252 exact independent-Gaussian rows; H1 identity; symbolic current d³ and prior d⁴ limits; KL refinement and epsilon² checks; 3 controls | VERIFIED_SCOPED | One solvable family does not prove the universal KL upper bound or tightness |
| C2 | Theorem 2 | 648 exact early-stopped rows; singular H3-false/H4-true witness; symbolic d³ factor; 50-digit recurrence; 3 controls | VERIFIED_SCOPED | The universal relaxed-assumption inequality is not reconstructed |
| C3 | Theorem 3 | 80 schedule rows, 36 displayed-bound rows, 18 exact-KL first hits; schedule residual at floating-point precision; 3 controls | VERIFIED_SCOPED | Work comparison uses the displayed bound and exact Gaussian witness, not every admissible process |
| C4 | Theorem 4 | 1,008 correlated-Gaussian W₂ rows; H3/H6/H7 constants; refinement and epsilon checks; independent matrix checker; 3 controls | VERIFIED_SCOPED | The universal stochastic W₂ theorem and hidden constants remain outside the audit |
| C5 | Corollary 3 | 280 unequal-product Gaussian rows; marginal H8 checks; Lemma 1 block identities; independent W₂ checker; 3 controls | VERIFIED_SCOPED | General dynamics inherit Theorem 4 and non-Gaussian H8 families are not covered |
| C6 | Section 5 and equations 178–193 | 27 nonzero integration-by-parts rows; quadrature, analytic, and symbolic checks; 3 controls | VERIFIED_SCOPED | The surrounding multivariate stochastic estimate is not mechanized end to end |

All 18 designed negative controls were executed and rejected. The current
artifact exposes claim contracts, raw results, checkers, controls, runtime
metadata, and limitations in the evaluator-visible tree.

## Reproduction command

~~~bash
uv sync --frozen
uv run --frozen python repro/src/verify_fm.py
~~~

The recorded evaluator-visible run completed in 29.645 seconds on a local
8-logical-core Apple CPU with no GPU, remote compute, or random sampling.

## Publication record

- Original judged baseline: 3/12 at af641c4e7cc7775c33d10295b73ef75347a7ab1b
- Official score: 5/12 at 22e4c6ccfea63d39df4fd57db0ddacb2a505b040
- Latest candidate: adc03f7da795a88a5c7aaa19aa44ea6c2787c78a
- Candidate status: awaiting live judge
- Strict blind forecast: 6/12
- Score increases beyond 5/12: not claimed

## Maintainer sign-off

This gate distinguishes reproducible scoped evidence from a universal
publication claim. It is ready to publish as an honest reproduction audit, but
it must not be labeled a complete formal verification of the paper.
