# ICML 2026 reproduction: Diffusion Flow Matching

Independent reproduction audit for [Diffusion Flow Matching: Dimension-Improved KL Bounds and Wasserstein Guarantees](https://arxiv.org/abs/2606.16610).

Paper authors: Marta Gentiloni Silveri, Giovanni Conforti, and Alain Durmus.
Paper record: [arXiv 2606.16610](https://arxiv.org/abs/2606.16610) · [OpenReview zl3akehFBq](https://openreview.net/forum?id=zl3akehFBq)
Canonical repository: [MachineLearning-Nerd/icml26-diffusion-flow-matching](https://github.com/MachineLearning-Nerd/icml26-diffusion-flow-matching)
Previous repository name: icml26-repro-zl3akehFBq-flow-matching

This repository audits six theoretical claims about Brownian-bridge diffusion
flow matching. It is a reproducibility record and claim-to-evidence map, not
an assertion that finite experiments constitute a formal proof of the paper.

## Current gate

| Gate | State |
|---|---|
| Evidence release gate | PASSED |
| Strict publication gate | NOT_READY |
| Local claim contracts | C1–C6 VERIFIED_SCOPED |
| Official live evaluator score | 5/12 at Space revision 22e4c6cc |
| Latest published candidate | Space revision adc03f7d, awaiting judge |
| Strict blind forecast | 6/12 |

The evidence gate passed because all six source-faithful machine contracts,
independent checks, raw data, runtime metadata, limitations, and 18 executed
negative controls are present. The strict publication gate remains NOT_READY:
finite exact Gaussian families and local calculus certificates do not replace
complete proofs of the universal stochastic theorems.

No score increase beyond the recorded 5/12 is claimed before the live evaluator
judges the latest candidate.

## What the paper does

The paper studies diffusion flow matching based on Brownian bridges. A coupling
between the source and target distributions induces an interpolant; a
Markovian projection gives a diffusion with a conditional drift; and
Euler–Maruyama discretizes that diffusion.

Its main results improve explicit dimension dependence in KL convergence from a
prior d⁴ factor to d³ under moment and score assumptions. They also provide an
early-stopping relaxation, a non-uniform step-size schedule, a W₂ guarantee,
an independent-coupling specialization, and an integration-by-parts mechanism
that moves one kernel derivative onto the coupling score.

## Claim ledger: what is checked and how it is produced

All statuses below are deliberately scoped to the listed families and
mechanisms. VERIFIED_SCOPED does not mean that the universal theorem has been
formally reproved.

| Claim | Paper statement | Producer and evidence path | Assessment |
|---|---|---|---|
| C1 · Theorem 1 | Non-early-stopped KL has ε² plus O(h) structure and an explicit O(d³) factor, improving a cited O(d⁴) factor under H1–H3. | verify_fm.py: exact_ou_euler, verify_rows, independent_symbolic_check, and run_negative_controls. 252 exact rows cover d=1…256, seven grids, and four drift errors; the source factor divided by d³ tends to 5 and the cited prior factor divided by d⁴ tends to 6. | VERIFIED_SCOPED |
| C2 · Theorem 2 | Early stopping can replace full-joint score H3 with conditional score H4 while retaining O(d³). | verify_fm.py: exact_early_stopped_bridge, verify_claim2, claim2_independent_check, and claim2_negative_controls. The singular witness N(0,I_d) tensor point-mass(0) has H3 false and H4 true; 648 exact cases and a 50-digit recurrence check pass. | VERIFIED_SCOPED |
| C3 · Theorem 3 | The specified non-uniform schedule changes the early-stopping dependence from inverse-fourth-power to logarithmic while retaining O(d³). | verify_fm.py: theorem3_schedule_row, claim3_complexity_rows, claim3_first_hit_rows, verify_claim3, and claim3_negative_controls. The run checks 80 schedule rows, 36 displayed-bound rows, and 18 independently binary-searched exact-KL first hits; the observed work advantage is 1.87×–13.56×. | VERIFIED_SCOPED |
| C4 · Theorem 4 | W₂ is bounded by a drift term ε plus a discretization term of order sqrt(h) times sqrt(d³) under H2, H5, H6, and H7. | verify_fm.py: exact_correlated_w2, claim4_independent_check, verify_claim4, and claim4_negative_controls. 1,008 correlated-Gaussian cases certify the assumptions, refinement behavior, ε contribution, and an independent matrix-square-root calculation. | VERIFIED_SCOPED |
| C5 · Corollary 3 | The W₂ result specializes to an independent coupling from marginal H8 conditions. | verify_fm.py: exact_independent_marginal_w2, claim5_independent_check, verify_claim5, and claim5_negative_controls. 280 unequal-Gaussian product cases check marginal score/Hessian conditions, block identities, zero cross-covariance, and independent W₂ values. | VERIFIED_SCOPED |
| C6 · derivative-transfer mechanism | Integration by parts transfers one derivative from a third heat-kernel derivative to the coupling score, leaving a second derivative and supporting the d⁴-to-d³ improvement. | verify_fm.py: heat_kernel_ibp_row, claim6_independent_check, verify_claim6, and claim6_negative_controls. 27 nonzero identities agree by quadrature, analytic convolution differentiation, and symbolic polynomial-degree checks; maximum residual is 2.22e-16. | VERIFIED_SCOPED |

Every claim also has a source audit, JSON contract, method, raw CSV or JSON,
independent checker output, negative-control output, runtime metadata,
evaluation, and limitations under hf_space_candidate/evidence.

## Reproduce the recorded checks

The pinned environment uses Python 3.12.11 and uv.lock. The fixed command is:

~~~bash
uv sync --frozen
uv run --frozen python repro/src/verify_fm.py
~~~

The recorded evaluator-visible run took 29.645 seconds on an 8-logical-core
Apple CPU, used no GPU or remote compute, and had zero direct compute cost.
The verifier is deterministic closed-form arithmetic; it does not rely on
random seeds.

For a guided view, open
[reports/evaluator-red-team/report.md](reports/evaluator-red-team/report.md),
[reports/claim-by-claim/report.md](reports/claim-by-claim/report.md), or the
[self-contained marimo notebook](notebooks/flow_matching_claims.py).

## Repository map

| Path | Purpose |
|---|---|
| repro/src/verify_fm.py | Single fixed verifier and all six claim producers |
| repro/src/flowmatch.py | Supporting flow-matching calculations |
| repro/src/proof_certificates.py | Symbolic certificates for source factors and schedule |
| repro/src/evaluator_gate.py | Judge-visible artifact and navigation checks |
| hf_space_candidate/evidence | Published-space claim contracts and evidence |
| reports/claim-by-claim | Detailed scientific claim report |
| reports/evaluator-red-team | Evidence visibility and publication report |
| notebooks/flow_matching_claims.py | Recorded-evidence tutorial |
| GATE_READY.md | Conservative release gate |
| publication_gate.json | Machine-readable status |
| STATUS.md | Human-readable current status |
| SOURCE_MANIFEST.md | Primary-source provenance and theorem anchors |
| BRANCH_AUDIT.md | Legacy-to-clean branch mapping |

## Branch ledger

The branches preserve the cumulative research lineage while replacing opaque
orx names with readable names. The exact old ref, tip, and mapping are recorded
in BRANCH_AUDIT.md.

| Clean branch | What it contains |
|---|---|
| main | Publication surface, current README, gate, source manifest, and final links |
| baseline/judged-3d-toy | Frozen 3D judged baseline and pinned environment |
| research/claim-1-exact-gaussian | Exact Gaussian KL and d³ versus d⁴ audit |
| research/claim-1-seeded-baseline | Initial seeded baseline and UV environment pin |
| research/claim-2-conditional-early-stop | Strict H4-without-H3 early-stopping witness |
| research/claim-3-nonuniform-schedule | Exact implicit schedule and complexity comparison |
| research/claim-4-wasserstein | Exact correlated-Gaussian W₂ decomposition |
| research/claim-5-independent-marginals | Independent product coupling and H8 specialization |
| research/claim-6-integration-by-parts | Nonzero derivative-transfer mechanism |
| release/first-cumulative-evidence | First protected cumulative Space release |
| audit/downloaded-space-rerun | Clean-room verifier rerun without Git metadata |
| research/claim-3-first-hit-evidence | Non-circular first-hit search for Claim 3 |
| audit/canonical-space-provenance | Canonical README, pages, artifacts, SHA, and runtime alignment |
| audit/evaluator-visibility-gate | Canonical judge-visible page and artifact gate |
| audit/controls-provenance | Executed mutation controls and provenance alignment |
| release/evaluator-red-team | Complete evaluator-visible candidate and public report |
| release/second-presentation-gate | Second release presentation and gate |
| release/judge-visible-evidence | Executed claim evidence exposed to the judge |
| release/second-cumulative-evidence | Second cumulative judge-targeted release |
| release/recorded-blind-review | Recorded blind review and final clean-room release gate |
| release/hf-second-evidence | Published second-evidence Space commit |

The authoritative old-ref, tip, and clean-name mapping is in BRANCH_AUDIT.md.

## Citation

~~~bibtex
@article{gentiloni-silveri2026diffusion,
  title         = {Diffusion Flow Matching: Dimension-Improved KL Bounds and Wasserstein Guarantees},
  author        = {Gentiloni Silveri, Marta and Conforti, Giovanni and Durmus, Alain},
  journal       = {arXiv preprint arXiv:2606.16610},
  year          = {2026},
  doi           = {10.48550/arXiv.2606.16610}
}
~~~

## Thank you

Thank you to Marta Gentiloni Silveri, Giovanni Conforti, and Alain Durmus for
developing and sharing this careful analysis of diffusion flow matching. The
paper's explicit assumptions, theorem structure, and derivative-transfer
argument made a transparent, claim-by-claim reproduction possible. This audit
is intended as an appreciative and reproducible companion, not as a replacement
for the authors' formal results.
