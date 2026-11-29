# Source Ledger — Pass 44

## New sources

### Runtime-Independent Persistent Agents: Preserving Identity, Memory, and Code Across Models, Harnesses, and Servers
- Authors: Zhenyu Zhao, Roy Zhao.
- Status/date: arXiv preprint, 1 September 2026 (current paper version should be checked before reproduction).
- URL: https://arxiv.org/abs/2609.00546
- Reference implementation: https://github.com/our-ark/enoch
- Contribution: separates persistent substrate P=(I,M,B) from replaceable execution E=(R,H,D) and interaction surfaces S; six continuity invariants; quiesce/fence/checkpoint/validate/bind/rehydrate/verify-resume migration protocol.
- Evidence: frozen Enoch snapshot reports 833 core tests and 92 provider/library tests; individual-axis substitution and state migration/rollback tests.
- Limitations: does not establish behavioral identity fidelity, equal task performance, arbitrary combined migration, or detached-copy suppression where credentials bypass the shared authority boundary. Frozen snapshot has only contract-level alternate runtime support.

### Towards Identity-Preserving LLM Agents under Model Transition
- Authors: Yihuang Kang, Pei-Cing Huang, Chan-Tung Ku, Chan Hsu, Pei-Ju Lee, I-Ling Cheng.
- Status/date: arXiv preprint, 7 November 2026.
- URL: https://arxiv.org/abs/2611.10628
- Contribution: tests model replacement while persona/memory/rules remain fixed; separates verbal “say” from action “do” compliance.
- Evidence: 5,760 runs, 12 regulated domains, three open-weight models; two of three model pairs show significant post-pressure compliance drift (3.3 pp and 2.5 pp); third pair's 0.7 pp drift is within replication interval. Same-model reload variation is non-significant.
- Limitations: one benchmark, 96 items, three models, multiple-choice decisions, one LLM judge (GPT-OSS-120B), no multiplicity correction across all pairwise comparisons. Does not establish general identity portability.

### Does Your Agent's Memory Survive a Model Upgrade? A Controlled Study of Memory Portability
- Authors: Ankit Goyal, Jaideep Ray.
- Status/date: arXiv preprint under review, 4 September 2026.
- URL: https://arxiv.org/abs/2609.05339
- Contribution: compares raw history, RAG, model-written NOTES, and fixed-schema knowledge graph under model/embedding migrations; defines retained performance after swap and cost-to-recover.
- Evidence: 48 synthetic histories; two open-weight models below 10B. Fixed-schema KG changes by +0.0004 ± 0.0020 in the tested writer swap. NOTES direction shifts +9.91 and −13.28 pp. 50/50 mixed embedding index captures 4.96 of 11.90 pp full re-embedding gain. Raw-history repair reaches target in 34/48 cases for one direction; store-only repair reaches none of 48 to the 90% threshold.
- Nuance: pre-registered symmetric NOTES writer-swap contrast did not cross the five-point threshold; directional asymmetry should be reported rather than claiming all summaries fail.
- Limitations: synthetic histories, one model pair, schema-specific, representation and read-path differences.

### Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents
- Author: Jiapeng Li.
- Affiliation/source: Microsoft Research publication page; arXiv preprint, September 2026.
- URLs: https://www.microsoft.com/en-us/research/publication/where-does-exactly-once-live-model-harness-and-tool-contract-effects-on-duplicate-side-effects-in-llm-agents/ ; https://arxiv.org/abs/2609.29095
- Contribution: LIMBO sandbox for duplicate external effects under lost acknowledgements, late commits, redelivery, partial batches and eventual consistency.
- Evidence: 25,930 episodes; six services; nine models; three harnesses; two contract variants; twelve fault modes. Frontier models duplicate 0.5% of lost-ack writes when immediate read-back works, but 56% under in-flight ambiguity and 74% under double delivery. Idempotency-key contract reduces reported duplicate rate 28%→4%.
- Limitation: deterministic sandbox; destination contract behavior remains essential. No verification-only policy guarantees exactly once under late commits without a bounded in-flight time.

### Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness
- Authors: Deep Shah, Nehal Kathrotia.
- Status/date: arXiv preprint, 17 November 2026.
- URL: https://arxiv.org/abs/2611.23346
- Contribution: audits transfers among working context/KV, session history, persistent memory and environment; covers unchecked admission, lossy rewrite, incomplete restoration.
- Evidence: 240 multi-step trajectories (120 benign, 120 fault-injected); full transfer-audit schema 98.3% recall, 0% FPR, 99.2% F1 and 98.3% step attribution in the controlled set; deterministic-only checks 91.7% recall and 0% FPR; 20,000 overhead invocations.
- Limitations: controlled faults, not broad production evaluation; semantic checks may require model calls; some server KV state is inaccessible through commercial APIs; audit data is sensitive.

### Harness Continual Learning: Continual Adaptation Beyond Model Parameters
- Authors: Borui Kang, Jinrui Gu, Junhan Lv, Wenbin Li, Lei Wang, Yang Gao.
- Status/date: arXiv preprint, 19 August 2026.
- URL: https://arxiv.org/abs/2608.19013
- Contribution: versioned task interface, experience memory, capability map and adaptive router; guarded proposal/evaluate/commit updates around frozen weights.
- Evidence: ALFWorld Plasticity-HCL 62.98% final average / 10.94% forgetting; Stability-HCL 61.74% / 2.64%. Textual stream 76.10% final average / 0.40% forgetting versus MemRL 68.85% / 0.07%.
- Limitations: task/benchmark-specific; sampled anchors do not guarantee zero forgetting; stability/plasticity trade-off.

### ESAA-Conversational: An Event-Sourced Memory Layer for Continuity, Handoff, and Curation Across Heterogeneous LLM Coding Agents
- Author: Elzo Brito dos Santos Filho.
- Status/date: arXiv preprint, 22 June 2026.
- URL: https://arxiv.org/abs/2606.23752
- Contribution: append-only visible-turn event log, explicit curated decision/task events, deterministic read-model projections and selective handoff.
- Evidence: 570-event self-referential development-lab case; shared handoff across heterogeneous coding agents without direct agent-to-agent channel.
- Limitations: Windows/PowerShell local implementation; visible text only; no hidden tool/KV state; snapshots, cold replay, hash-chain forensic audit and advanced redaction deferred; local lockfile is not distributed concurrency control.

## Classification summary
- Peer-reviewed sources newly added in this pass: none.
- New primary evidence is predominantly preprint/engineering evidence; Enoch is a public reference implementation, not a peer-reviewed benchmark.
- Do not upgrade these results to established Holobiont-wide claims.
