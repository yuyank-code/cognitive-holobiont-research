# Living Literature Map — Pass 43: Distributed Control and Continuity

## Topic map

| Area | Representative evidence | Status for the Holobiont |
|---|---|---|
| Decentralized discovery and team assembly | PANDA (arXiv 2026) | Promising bounded preprint evidence |
| Task-local failover and replanning | PANDA (arXiv 2026) | Demonstrated for tested crash/misconfiguration cases |
| Decentralized trust graph | PANDA web-of-trust | Identity/liveness signal only; not semantic trust |
| Malicious hop-by-hop delegation | Laws et al. (arXiv 2026) | New concrete threat evidence |
| Cryptographic trace provenance | Laws et al. (arXiv 2026) | Tamper evidence under assumptions; not truth |
| LLM semantic consensus | Berdoz et al. (arXiv 2026) | Fragile liveness in controlled scalar game |
| Shared-state concurrency | Yang et al. (ICML 2026) | Peer-reviewed position; strong design relevance |
| Crash-fault replicated state | Raft (USENIX ATC 2014) | Mature engineering baseline |
| Asynchronous consensus limits | FLP (JACM 1985) | Formal impossibility boundary |
| Partition consistency/availability | Gilbert–Lynch CAP (2002) | Formal impossibility boundary |
| Byzantine message filtering | SAC (EMNLP 2026) | Complementary content-level defense; not a replicated control log |

## Synthesis

The literature supports a layered design:
- cognitive organs generate and challenge semantic hypotheses;
- task-local orchestration chooses which organs work together;
- a replicated control protocol commits membership, policy, task, and effect state;
- cryptographic traces preserve provenance;
- independent semantic validation evaluates truth and utility;
- partition modes specify what may continue and what must stop.

The key distinction is that LLM-generated consensus is not a replacement for protocol consensus. Conversely, a perfectly consistent replicated log does not make its commands semantically correct.

## Evidence gaps

1. Direct split-brain and partition tests of a persistent heterogeneous LLM federation.
2. Long-running coordinator replacement with concurrent memory writes and revocations.
3. Byzantine control replicas and colluding organ attacks.
4. Secure membership/key rotation after genesis-anchor compromise.
5. Comparison of single durable coordinator, replicated crash-fault control, and BFT control under matched budgets.
6. End-to-end measurement of operational continuity versus mere checkpoint restoration.
