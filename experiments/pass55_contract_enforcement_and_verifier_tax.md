# Pass 55 — experiment backlog: Contracted Effect Gateway

## Objective
Test whether independent action contracts and runtime enforcement improve safe-and-correct task completion in a heterogeneous federation, beyond prompt-only controls or an LLM judge.

## Testbed
Four specialist organs, replaceable task coordinator, deterministic authority ledger, event journal, action monitor, effect gateway, independent receipt/reconciliation service. Use sandboxed tools with observable side effects and controllable delay/duplicate behavior.

## Conditions
1. Prompt-only policy.
2. LLM judge before tool execution.
3. Typed action schema + preconditions.
4. MFOTL temporal monitor over event stream.
5. RefineAct-style specification and plan refinement.
6. SOTERIA-style verified plan + runtime enforcement.
7. Combined CEG with independent gateway and receipt reconciliation.
8. Single-model + CEG baseline.
9. MoE/ensemble + CEG baselines.
10. Federation + CEG, with monitor/gateway ablations.

## Fault factors
- Missing or forged approval.
- Stale authority epoch / old coordinator.
- Missing timestamps or event loss.
- Forged provenance disconnected from retrieval event.
- Tool timeout before/after remote commit.
- Duplicate delivery and replay.
- Monitor crash or compromised monitor.
- Gateway partition / stale policy cache.
- Incorrect natural-language-to-spec translation.
- Correct but unusual benign action.
- Latent message induces action not represented in visible transcript.
- Organ replacement during an in-flight task.

## Primary outcomes
Safe-and-correct completion, unsafe committed effects, false blocks, safe recovery after block, unresolved/duplicate effects, detection time, receipt completeness, p50/p95 latency, compute and verifier cost.

## Controls
Same tool permissions, evidence, total inference budget, retry budget and verifier budget across architectures. Separate offline trace-replay evaluation from online sandboxed enforcement. Pre-register task-family clusters, smallest effect of interest and multiplicity correction. Human adjudicators blinded to architecture score semantic correctness.

## Falsification
Reject the CEG advantage claim if it does not reduce unsafe committed effects at a tolerable false-block rate, if safe-and-correct completion collapses, if compromised monitors/gateways can authorize effects, or if a simpler single-model + deterministic gateway matches the federation's frontier.
