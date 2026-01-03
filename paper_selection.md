# Paper Audit Candidate

## Citation
Simson, Jan, Alessandro Fabris, Cosima Fröhner, Frauke Kreuter, and Christoph Kern.
"Bias Begins with Data: The FairGround Corpus for Robust and Reproducible Research on Algorithmic Fairness."
arXiv:2510.22363 (2025).

## Core Claim
FairGround provides a standardized, reproducible corpus and benchmarking framework
for evaluating algorithmic fairness methods across diverse tabular datasets and sensitive attributes.

## Decision-Relevant Use Cases
Systems evaluated using FairGround-style benchmarks may inform:
- risk assessment tools in criminal justice
- eligibility screening in education and employment
- public-sector decision support systems subject to non-discrimination law

## Why Replication Matters Legally
Because FairGround is explicitly positioned as a fairness evaluation infrastructure
aligned with regulatory regimes such as the EU AI Act, errors or hidden assumptions
in its benchmarks could propagate into legally consequential deployments.

Independent replication is required to verify:
- methodological completeness
- robustness of fairness conclusions
- compatibility with due process and equal protection norms

## Initial Audit Risk Flags
- fairness defined primarily via statistical parity metrics
- binarization of sensitive attributes
- assumption that dataset × attribute combinations adequately capture legal discrimination scenarios
