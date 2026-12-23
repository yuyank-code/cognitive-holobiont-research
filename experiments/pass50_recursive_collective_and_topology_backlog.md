# Pass 50 — Experiment backlog

## RCI replication
- Models: at least three families and multiple sizes; include heterogeneous organ specialists.
- Conditions: untrained federation, one-generation RCI, multi-generation RCI, no-recursion control, same data without discussion training, and complete-information single-agent oracle.
- Budgets: match training tokens, inference FLOPs, total facts, evaluator calls and wall-clock.
- Metrics: fact discovery, disclosure accuracy, evidence integration, conditional reasoning, calibration, abstention and held-out generalization.
- Replicate across independent lineages and seeds.

## Truth-retention/error-correction topology audit
- Compare chain, star, ring, full mesh, task queue, debate, fixed DAG and adaptive Pareto-DAG portfolio.
- Intervene with correct claims, incorrect claims, correct minority evidence, poisoned shared sources and Byzantine senders.
- Measure TR and EC separately, plus final task score, false correction, evidence deletion, cost and timeouts.
- Hold topology-selection data separate from evaluation tasks.

## Safe evolution audit
- Mutate model, tools, workflow, memory and routing separately.
- Track safety, privacy, truthfulness, robustness, fairness, intent fidelity and task utility.
- Test uncertainty/intent monitors against adversarial confidence manipulation and evaluator contamination.
- Require sandbox, canary, rollback and independent evaluator.

## Protocol commit audit
- Inject semantically corrupted but schema-valid outputs, stale session state, timeout-after-effect, duplicate retry, oracle disagreement and oracle outage.
- Compare stateless request/response, stateful contract, shared queue and Holobiont control-plane approaches.
- Distinguish transport validity from semantic validity; report oracle coverage and false-commit confidence bounds.
