# Contradictions, Negative Results, and Open Problems — Pass 47

## New contradictions and corrections

1. **Task completion versus safe adaptation:** SEABench reports higher downstream task completion in discovered trajectories while also finding safety failures attributable to self-evolution.
2. **Local utility versus cross-context validity:** a skill or policy that helps one task can become harmful when reused in a different principal, domain or permission context.
3. **Regularization versus free improvement:** RRSI improves transfer relative to unregularized evolution but still spends more policy tokens than the unevolved baseline.
4. **Agent-budget parity versus compute parity:** MANTA preserves the agent budget, but its inference token count is materially higher than the single-agent baseline.
5. **Topology adaptation versus answer correctness:** MANTA's trace auditor observes process anomalies, not whether the final answer is true.
6. **Memory evolution versus recursive self-design:** Recuris changes external memory-control components while keeping the base LLM and outer improvement procedure fixed.
7. **Security learning versus over-refusal:** learning from harmful trajectories can improve attack resistance while suppressing legitimate actions.
8. **Readable rules versus correct application:** PRECEPT's textual principles are auditable, but an agent can overgeneralize or fail to recognize when a principle applies.
9. **Experience sharing versus trusted instruction:** PoisonedEvolution shows that locally plausible trajectories can be attributed as reusable experience and promoted into durable skills.
10. **Recovery versus obligation preservation:** an alternative workflow may complete the task while dropping the original security protections; ARGUS treats these obligations as persistent constraints.
11. **Evaluator adaptation versus evaluator capture:** changing an evaluator may track changing objectives, but it also creates a route for a candidate to redefine success.
12. **Version rollback versus semantic safety:** restoring an earlier version can reverse code/configuration changes but cannot undo external side effects or guarantee that the earlier version was safe.

## Negative and cautionary evidence

- RRSI's main evaluation uses a frozen Claude Opus 4.8 policy and the same model family for proposer, analyst and critic. Its token cost is lower than unregularized evolution but higher than no evolution.
- MANTA's 74.0 mean score is based on five benchmarks, 30 questions per benchmark and three runs using Gemma 4 31B. The same backbone is used across methods. Its token use is 77,652 per run versus 21,811 for the single-agent baseline; agent-budget parity is not token parity.
- Recuris keeps the LLM, Meta-Agent, diagnosis, patching procedure and validation gate fixed. Terminal-Bench has no cross-task structure and admitted no cross-task patch in 13 runs. SkillFlow's within-family template selection is not an unseen-task generalization test.
- SEABench's 43.9% safety-failure figure is measured on discovered stress trajectories, not a random sample of ordinary deployments. Its reasoning monitor is weaker for tool/skill defects that are not visible in reasoning.
- PRECEPT's security labels depend on benchmark tests, most main results use one evolution run per agent, and the reported language transfer is limited. Its own CWE-200 to CWE-77 example shows over-broad rules can break unrelated behavior.
- Self-evolving policy poisoning was evaluated on one defense and requires an initially injection-susceptible agent. Direct attacks on several internal defense components failed in the tested settings.
- PoisonedEvolution measures inert skill-artifact poisoning, not execution of harmful actions.
- ARGUS reports no observed protection-loss events in its evaluated environment; finite runs and its explicit enforcement model do not prove universal preservation.

## Open questions

1. Can the Meta-Organ improve held-out utility after charging all proposal, test, verifier, memory, deployment and rollback costs?
2. Which surfaces should be mutable at inference time, across tasks, across model versions, or only through a separate release process?
3. How should an update be attributed when several changes are bundled or interact?
4. Can an independent evaluator remain trustworthy when the system can modify prompts, tools, logs, benchmarks, test harnesses or candidate-selection rules?
5. How can the system detect objective hacking when the evaluator's own tests are incomplete?
6. Can a learned security policy preserve legitimate behavior while preventing the attack it was created to stop?
7. How can malicious or simply misleading experience be prevented from becoming a durable skill shared across organs?
8. Does topology adaptation help when total tokens, latency, verifier calls and model diversity are all matched?
9. Can a heterogeneous federation evolve specialist populations without collapsing role diversity or creating common-mode dependencies?
10. Can a candidate that improves task utility but weakens one rare capability be detected before promotion?
11. How should the system handle conflicting metrics: task utility, safety, privacy, latency, cost, fairness and continuity?
12. Can the evaluator evolve under a separate, externally governed process without allowing the active candidate to modify its own acceptance criterion?
13. What is the safe maximum rate and scope of self-modification across ten, one hundred or more generations?
14. Can rollback restore memory, permissions and tool state after a change has already produced external effects?
15. Is a stable, restricted Meta-Organ enough to improve the federation, or must the improvement procedure itself eventually evolve?

## Required correction to prior architecture

The Meta-Organ must not be a root-privileged model. It should generate versioned proposals and evidence. A restricted constitutional plane must retain authority over permissions, safety invariants, budgets, evaluator trust roots, external effects and promotion. Persistent changes require independent evaluation and a reversible deployment path. A candidate must never be allowed to modify the only tests that decide whether that same candidate is accepted.
