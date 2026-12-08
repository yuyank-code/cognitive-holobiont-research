# Pass 53 — Contradictions, Negative Results and Open Problems
Date: 2026-12-08

## New contradictions / negative evidence
1. A larger committee can have nearly unchanged effective independent sample size under positive error correlation.
2. Different providers and architectures do not guarantee independence; stronger models can still fail on overlapping difficult examples.
3. Worker-level recovery does not guarantee workflow recovery. An aggregator defect can invalidate correct worker outputs.
4. Replication can preserve availability while replicating the same defect or poisoned state.
5. Legitimate specialist disagreement can resemble an outlier under robust aggregation, especially under non-IID specialization.
6. Majority agreement can amplify a shared blind spot.

## Open questions
- Which measurable design choices reduce joint failure on the target task distribution?
- Can model/data lineage predict correlation, or must the system rely on empirical stress tests?
- How much independence can distinct evidence sources, tools, modalities, objectives and verification methods create?
- Is a verifier independent if it shares model family, prompt, retrieval corpus or orchestration code?
- What is the correct failure unit: organ, endpoint, evidence lineage, tool, policy, codec, control plane or workflow?
- How should higher-order dependence be estimated with limited test samples?
- Can FDDL remain current as providers update models?
- How can justified specialist dissent be distinguished from malicious/corrupted behavior?
- What minimum fault-domain separation produces useful resilience per cost?
- Can the replicated control plane survive shared software, trust-root and deployment compromise?

## Explicit non-conclusions
Provider diversity is not proof of independent failure. Error correlation alone does not establish causal dependence. Effective ensemble size is not a universal MAS metric. AES does not imply every aggregator always fails. Federated-learning aggregation results do not directly transfer to semantic agent outputs. No evidence establishes Byzantine fault tolerance for the Cognitive Holobiont.
