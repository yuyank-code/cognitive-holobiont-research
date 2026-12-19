# Pass 50 — contradictions and open problems

## Corrections
- Hidden-state similarity, steering transfer, stitching and task-specific KV transfer are distinct. None alone proves a common semantic space.
- Latent payloads are not inherently private. They can expose private prompts, memory and information accumulated across rounds.
- Reduced token count is not total resource parity. Count adapter training, encoder/decoder compute, memory copies, network bytes, receiver inference and verification.
- Two-agent sender–receiver feasibility does not establish multi-round, multi-organ stability.
- A latent message that improves a benchmark may do so through extra context/compute or generic interface effects rather than its example-specific content.

## Open questions
1. How do alignment and task utility scale across genuinely independent model families, modalities and tokenizer/architecture combinations?
2. Can the receiver distinguish evidence, speculation, uncertainty and hidden instruction payloads in latent space?
3. Can privacy constraints be enforced without destroying rare task-relevant information?
4. Does leakage accumulate across long transcripts, topology changes and compromised recipients?
5. How should revocation propagate into latent caches, derived messages and receiver KV state?
6. Can pair-specific adapters be maintained through model upgrades without silently changing semantics?
7. What is the right fallback when a latent channel is out-of-distribution or fails integrity checks?
8. Does latent communication add value beyond structured evidence packets plus receiver-side reasoning at equal total compute?
