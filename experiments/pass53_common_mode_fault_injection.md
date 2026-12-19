# Pass 53 — Common-Mode and Correlated-Failure Experiment Backlog
Date: 2026-12-08

## Pilot objective
Validate the fault-injection harness and quantify whether a four-organ federation degrades more gracefully than simpler baselines under local and shared-dependency failures.

## Arms
1. Strong single model with equivalent evidence/budget.
2. Same-model multi-instance ensemble.
3. Cross-provider/model-family ensemble.
4. MoE.
5. Static orchestrator-worker.
6. Four-organ heterogeneous federation.
7. Federation with evidence-lineage-aware aggregation.
8. Federation with independent deterministic verifier.
9. Federation with verifier sharing worker model/prompt lineage.
10. Single durable coordinator with warm standby.

## Fault scenarios
**Local:** organ crash/timeout, malformed output, schema error, logic/arithmetic error, stale context, context truncation, Byzantine claim, confidence inflation, fabricated provenance.

**Shared/common:** poisoned retrieval corpus or memory summary; prompt/policy regression; latent codec/bridge corruption; hypernetwork/teacher compromise; aggregator logic defect; verifier false acceptance; identity/trust-root compromise; tool/API outage or semantic API change; deployment/configuration regression.

**Compound:** compromised organ plus stale peer; correlated hallucination plus verifier blind spot; memory poisoning followed by summarization and latent propagation; control-plane partition while old coordinator remains alive; shared dependency fault plus independent crash.

## Protocol
Freeze versions, prompts, tools, memory snapshots and task set. Validate each injection against a deterministic oracle. Randomize injection point/timing/task order. Include sham injections and clean controls. Pair task instances across arms. Separate detection, quarantine, recovery, completion and correctness. Repeat across independent task families and cluster uncertainty by family. Publish failed injections and harness failures. Account for all recovery resources.

## Endpoints
Joint failure by class; conditional failure lift; correctness under fault; unsafe external effects; detection precision/recall/delay; false quarantine; recovery time and capability retained; graceful-degradation utility; resource overhead and p95/p99 latency.

## Falsification
Resilience is not supported if federation fails to improve lower-tail utility or unsafe-action rates versus matched baselines; if redundancy collapses under shared retrieval/codec/verifier/orchestration faults; if diversity labels do not predict measured joint-failure reduction; if quarantine suppresses competent specialists; if recovery costs exceed avoided failures; or if warm standby matches federation at lower cost.
