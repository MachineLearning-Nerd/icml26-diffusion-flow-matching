# Current status

Audit refreshed: 2026-08-14
Repository: MachineLearning-Nerd/icml26-diffusion-flow-matching
Paper: arXiv 2606.16610, OpenReview zl3akehFBq

## Decision

- Evidence release gate: PASSED.
- Strict publication gate: NOT_READY.
- Claims C1–C6: VERIFIED_SCOPED.
- Official live evaluator score: 5/12 at judged Space revision 22e4c6cc.
- Latest published candidate: adc03f7da795a88a5c7aaa19aa44ea6c2787c78a.
- Candidate status: awaiting judge.
- Score increase beyond 5/12: not claimed.

## What is reproducible

The fixed verifier executes six fail-closed claim contracts over exact Gaussian
families and a nonzero integration-by-parts identity. It produces raw rows,
independent checks, runtime metadata, limitations, and 18 executed negative
controls. The latest recorded evaluator-visible run completed in 29.645
seconds on a local 8-logical-core Apple CPU without random sampling.

## What is not established

The repository does not provide a formal proof of every universal inequality
in Theorems 1–4. Claim 3's work comparison is tied to the displayed bound and
an exactly solvable witness. Claim 5 inherits the scope of Theorem 4. Claim 6
checks the derivative-transfer mechanism but not the entire surrounding
multivariate stochastic estimate.

## Next honest action

Use the claim ledger and source manifest as the review entry point. Do not
convert VERIFIED_SCOPED into an unrestricted theorem-verified label without
new evidence that covers the stated quantifiers.
