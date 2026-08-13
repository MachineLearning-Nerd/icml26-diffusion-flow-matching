# Primary-source manifest

## Canonical paper

- Title: Diffusion Flow Matching: Dimension-Improved KL Bounds and Wasserstein Guarantees
- Authors: Marta Gentiloni Silveri; Giovanni Conforti; Alain Durmus
- arXiv: https://arxiv.org/abs/2606.16610
- arXiv HTML: https://arxiv.org/html/2606.16610
- OpenReview: https://openreview.net/forum?id=zl3akehFBq
- Version audited: v1, submitted 2026-06-15

The paper describes Brownian-bridge diffusion flow matching, its Markovian
projection, and Euler–Maruyama approximation. It states KL results in
Theorems 1–3, a W₂ result in Theorem 4, and the independent-coupling result
in Corollary 3.

## Retrieved source used by the verifier

The repository's source audit used the rendered arXiv HTML retrieved on
2026-07-23T12:36:52Z with an explicit
Mozilla/5.0 OpenResearch-Reproduction/1.0 User-Agent.

- URL: https://ar5iv.labs.arxiv.org/html/2606.16610
- Size: 1,314,182 bytes
- SHA-256: c3553013f3f7022f6e5f539e735585d6180364f716d4b17b5679aacb519546ff
- Retrieval record: hf_space_candidate/evidence/source/paper_source.json

The canonical arXiv record and HTML page remain the authoritative links for
readers. The hash above identifies the rendered snapshot used for the local
source audit.

## Claim anchors

| Audit item | Primary-source locator |
|---|---|
| C1 | Theorem 1; KL convergence without early stopping and constant step-size |
| C2 | Theorem 2; KL convergence with early stopping and constant step-size |
| C3 | Theorem 3; KL convergence with early stopping and novel step-size schedule |
| C4 | Theorem 4; W₂ convergence without early stopping and constant step-size |
| C5 | Corollary 3; independent coupling specialization |
| C6 | Section 5 and equations 178–193; integration-by-parts derivative transfer |

The local claim contracts quote these source statements and explicitly separate
source facts, executable tests, and limitations.
