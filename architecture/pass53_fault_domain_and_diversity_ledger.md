# Architecture: Fault-Domain and Diversity Ledger (FDDL)
Date: 2026-12-08

## Purpose
Make resilience measurable. Record shared dependencies, observed joint failures and recovery behavior so redundancy is not inferred from organ count or vendor diversity.

## Components
1. Dependency manifest: model lineage/provider; training/data provenance where known; prompt/policy; retrieval corpus; memory; tools; codec/bridge; hypernetwork; orchestrator; verifier; infrastructure/deployment; trust roots.
2. Empirical failure registry: task-conditional error/failure observations, scenario labels and confidence intervals.
3. Diversity-aware router: choose alternate organ/verifier based on measured complementarity for the current task, not brand labels.
4. Fault injector: controlled tests of local, shared and compound failures.
5. Quarantine controller: isolate suspected organ while preserving evidence and permitting safe read-only diagnostics.
6. Recovery evaluator: compare failover, warm standby, peer replacement, retraining and abstention.
7. Audit/reporting: preserve injection configuration, oracle, resource cost and recovery outcome.

## Integration
Heart consumes FDDL signals for routing/failover. Amygdala controls quarantine and authorization. Hippocampus stores provenance and failure episodes. Cerebellum or deterministic validators check formal outputs. Prefrontal Cortex proposes task decomposition but cannot override hard fault policies. The constitutional control plane records membership, policy and recovery promotion. Meta-Organ may propose diversity improvements but cannot edit evaluator, trust roots or fault-injection records.

## Non-goals
FDDL is not a universal trust score, proof of independence, Byzantine consensus protocol or guarantee that diverse organs are truthful.
