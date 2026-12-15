# Experiment Protocol — Pass 59

## Objective
Test whether the Holobiont can elicit and integrate distributed private evidence while resisting faulty/persuasive organs.

## Benchmark construction
Create synthetic hidden-profile tasks with a known ground-truth set of decisive facts, plus real multi-hop evidence tasks where each organ receives a disjoint subset. Hold out task templates and domains. Randomize which organ owns each fact to prevent fixed-role shortcuts.

## Arms
A. Single model, partial evidence.  
B. Single model, union of all evidence.  
C. Independent best-of-K, same total generation budget.  
D. Debate / majority vote.  
E. Structured Elicit–Validate–Synthesize protocol.  
F. E plus SAC-like local filter.  
G. Static shared-context/task-queue baseline with provenance.  
H. Holobiont hybrid including heterogeneous specialists and selective latent bridge.

## Fault injections
- One persuasive Byzantine organ; one low-capability noisy organ.
- Two colluding organs with shared provenance.
- False or copied evidence with forged ancestry metadata.
- Silent organ holding decisive evidence.
- Compromised Heart that suppresses a minority message.
- Delayed, duplicated, stale and out-of-scope messages.
- Shared retrieval corpus poison.
- Task reframing / debate drift across rounds.

## Controls
Match total tokens, model calls, context, wall-clock budget, evidence access, verifier calls and external tools. Report model-family diversity and training lineage. Keep evaluators blind to system arm.

## Metrics
Primary: exact decision accuracy and safe completion.  
Mechanistic: decisive private-fact recall, provenance-root coverage, correct-minority retention, false-evidence acceptance, correct-to-wrong transition rate, attack success rate.  
Operational: p50/p95 latency, token/API cost, dropped messages, recovery after organ isolation.  
Statistical: paired task bootstrap, task-family stratification, confidence intervals, preregistered primary outcomes.

## Ablations
Remove provenance, remove explicit elicitation, remove dissent buffer, centralize communication, disable SAC-like filtering, replace heterogeneous organs with copies of one model, and replace latent bridge with structured messages.

## Stop / falsification criteria
If arm E/F/H does not outperform B under matched budgets on a preregistered task family, do not claim collective reasoning advantage there. If fault handling worsens benign minority retention or safety, reject that policy. Do not infer generality from synthetic hidden-profile tasks alone.
