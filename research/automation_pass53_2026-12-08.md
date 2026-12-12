# Research Pass 53 — Common-mode failure and real federation resilience
**Date:** 2026-12-08

## Question
Does distributing cognition across heterogeneous organs reduce system-level failure, or does it relocate the single point of failure into shared model lineage, retrieval, memory, latent codec, hypernetwork, verifier, aggregator, control plane or deployment infrastructure?

This pass extends Pass 43's replicated control plane, Pass 48–49's federation-advantage protocol, Pass 51's communication threat model and Pass 52's regeneration boundary.

## New evidence

### 1. Correlated Errors in Large Language Models — ICML 2025, peer-reviewed
Kim et al. evaluate more than 350 models across leaderboard and resume-screening datasets. On one leaderboard, model pairs agree on the same wrong answer about 60% of the time when both are wrong; shared providers and architectures are associated with greater error correlation. Higher-capability models can also exhibit correlated errors across distinct providers and architectures.
- https://proceedings.mlr.press/v267/kim25e.html
- https://arxiv.org/abs/2506.07962

### 2. Correlation limits the reliability of ensemble decision making with LLMs — open-access journal article, published 4 November 2026
Morante and Romero García-Rubio derive a variance-based effective ensemble size under exchangeable equal-competence/equal-correlation assumptions:
\[
N_{eff}=\frac{N}{1+(N-1)\rho}.
\]
For positive pairwise correlation, effective size approaches \(1/\rho\), rather than growing without bound. Their MMLU proof-of-concept reports correlation around 0.85 between temperature/persona variants of one model and 0.38 across five developers. These are study-specific values, not universal constants. The paper distinguishes correctness correlation from surface similarity and causal dependence.
- https://link.springer.com/article/10.1007/s44564-026-00040-z

### 3. Agent Error Simulator — IEEE eScience 2026, peer-reviewed conference
Bateman et al. introduce declarative fault injection for agentic workflows. They test four models from 2B to 32B parameters across 194 jobs and ten test groups, injecting formatting, logic and tool-call faults at selected workflow points. Reported findings include a model-size-dependent logic-error recovery threshold between 7B and 27B, catastrophic failure under aggregator-level logic injection in the tested hierarchical workflow, and interactions between model-specific arithmetic weaknesses and injected faults.
- https://ieeexplore.ieee.org/abstract/document/11761382
- https://grc.iit.edu/gnosis/publications/bateman-2026-agent-error-simulator-3c7d/
- https://www.computer.org/csdl/proceedings/escience/2026/2lnHW66IfqU

### 4. Robust federated learning — ACM Computing Surveys 2025
A systematic review of 244 studies organizes robustness methods across aggregation, client selection, privacy, optimization and data requirements. A recurring limitation is that robust aggregation methods designed for IID settings can misclassify benign updates as outliers under non-IID heterogeneity. For the Holobiont, specialist disagreement may be legitimate domain specialization, not evidence of compromise.
- https://doi.org/10.1145/3727643

## Architectural changes

### Diversity is empirical, not a procurement checklist
Different vendors, model names, architectures, parameter counts or prompts do not prove independent errors. Measure task-conditional joint failure. Track model family/provider, training lineage where known, modality, retrieval corpus, tools, prompt/policy ancestry, latent bridge/codec, shared hypernetwork, orchestrator, verifier and infrastructure as risk indicators—not as substitutes for observed failure correlation.

### Reliability is a whole-workflow property
A worker can recover from its own malformed response while the workflow still fails if the aggregator accepts a logically wrong result. AES makes aggregator-level fault injection mandatory. Replicated control-plane nodes may also share software, policy, trust-root or deployment defects.

### New component: Fault-Domain and Diversity Ledger (FDDL)
Record declared shared dependencies and empirically measured joint failures. Use it for routing and verification, but never award trust solely from brand or architecture labels.

### Evidence-aware aggregation
For every claim, retain independent evidence and provenance, which organ observed it, whether it descends from another organ's output, task-conditional correctness/calibration, unresolved disagreement and verifier lineage. Repeated copies of one upstream claim count as one evidence lineage, not multiple votes.

## Formalization
Let \(F_i^k(x)\) indicate failure of organ \(i\) of type \(k\). Estimate task-conditional joint failure:
\[
J_{ij}^{(k)}=P(F_i^k=1,F_j^k=1\mid x\in D_k).
\]
Also report marginal rates and conditional dependence, not only Pearson correlation. For an exchangeable binary correctness ensemble, the variance-based effective size is \(N_{eff}=N/[1+(N-1)\rho]\). This is a diagnostic under its assumptions, not a universal information metric.

For fault-scenario distribution \(Q\), define graceful-degradation utility:
\[
G(Q)=\mathbb{E}_{x\sim D,f\sim Q}[U(\text{system}(x,f))],
\]
where utility separately reports correctness, safety, availability, latency and resource cost.

## Experiments
1. Estimate pairwise and selected higher-order joint failures by task family and failure class.
2. Compare same-model replicas, same-provider/different-family, cross-provider, cross-architecture and modality specialists.
3. Inject shared prompt/policy defect, retrieval poisoning, codec corruption, hypernetwork compromise, verifier bug, aggregator logic fault, tool outage and deployment regression.
4. Inject independent crashes, Byzantine outputs, correlated hallucinations, malformed latent payloads, silent numerical errors, delayed/duplicated tool effects.
5. Fault-inject aggregator and verifier, not only workers.
6. Measure recovery after quarantine, including false quarantine of competent dissenters.
7. Compare majority vote, competence-weighted voting, evidence-lineage aggregation, deterministic verification and abstention.
8. Compare replicated control plane with a single durable coordinator plus warm standby.

## Metrics
Joint failure, conditional failure lift, aggregate correctness/calibration, harmful-action rate, detection precision/recall/delay, false quarantine, recovery time, residual capability, graceful-degradation utility, common-mode contribution, latency, compute, memory, bandwidth and verifier cost.

## Conclusions
**Supported:** substantial LLM error correlation exists in evaluated settings; fault injection exposes workflow vulnerabilities; different providers can still share blind spots; robust aggregation has assumptions stressed by heterogeneous data and behavior.

**Inference:** resilience depends more on independence of failure causes and verifiers than organ count. Redundancy without fault-domain separation creates false confidence.

**Unresolved:** whether engineered heterogeneous organs can achieve sufficiently low task-conditional joint failure while preserving specialist quality and acceptable cost.

**Not established:** universal Byzantine resilience, independent errors from different providers, zero common-mode failure, continuous availability or AGI.

Immediate next milestone: validate a fault-injection pilot on the four-organ design before scaling. Verify injected faults against deterministic oracles; otherwise recovery scores are uninterpretable.
