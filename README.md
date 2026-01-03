# Auditing FairGround: Reproducibility, Robustness, and Legal Risk

This project independently reproduces and audits the FairGround corpus
(Simson et al., 2025), a benchmark suite for algorithmic fairness.

I replicate reported results, stress-test robustness under realistic
data perturbations, and evaluate whether fairness claims hold under
legal deployment conditions (e.g., missing data, distribution shift).

Key finding: Fairness pipelines depend on undocumented preprocessing
assumptions and can fail under realistic data conditions, raising
due-process and regulatory concerns under the EU AI Act and U.S.
anti-discrimination law.

# AI–Law Research Audit: Reproducibility, Robustness, and Legal Validity

This repository contains independent audit replications of influential AI-and-law research,
focusing on reproducibility, methodological robustness, and legal deployability.

Rather than proposing new models, this project evaluates whether existing research
claims remain valid under replication, perturbation, and legally realistic conditions.

## Audit Philosophy
- Replication is a minimum standard, not a guarantee of validity.
- Fairness claims must remain stable under realistic data and deployment shifts.
- Legal decision-making imposes constraints that statistical metrics alone may not capture.

## Scope
This audit examines:
- dataset accessibility and methodological completeness
- sensitivity to data, preprocessing, and stochastic variation
- alignment between technical fairness metrics and legal norms

## Disclaimer
This project is an independent academic audit. It does not represent the views of
the original authors.
