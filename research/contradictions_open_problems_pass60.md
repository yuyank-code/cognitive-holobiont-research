# Pass 60 — Contradictions, limitations and open problems

1. **Latent-only versus auditability:** richer continuous payloads may preserve information lost in text, but make semantic inspection and policy enforcement harder.
2. **Inference savings versus lifecycle cost:** reported speedups may omit bridge training, pairwise adapter maintenance, model loading, cache extraction and version migration.
3. **Heterogeneous alignment versus universal interoperability:** studies validate selected pairs and model families; a new organ, tokenizer, modality or model version may require retraining.
4. **Fusion versus communication:** LS-Merge and HeteroFusion operate on model parameters/transfer updates. They must not be cited as direct evidence that runtime messages cross latent spaces.
5. **Context-aware versus context-unaware transfer:** when the receiver shares the input, only incremental reasoning/evidence may be needed; without shared input, the payload must preserve much more context. A single compression target is unlikely to suit both.
6. **Payload integrity versus truth:** hashes/authentication detect tampering in transit, not false or malicious sender representations.
7. **Information transfer versus privacy:** hidden-state payloads can expose prompts, private evidence, memory or sensitive attributes. Opaque channels can reduce human visibility without reducing leakage.
8. **Pairwise adapter scaling:** N organs may require up to N(N−1) directed bridges if all pairs communicate; a shared hub reduces adapters but risks a common codec failure and central bottleneck.
9. **Benchmark confounding:** latent payloads may help because they provide extra context, compute or privileged access—not because continuous representations are inherently superior. All baselines need equal evidence and resource accounting.

## Open questions
- Which task classes have a real irreducible text bottleneck?
- What counterfactual intervention demonstrates that a latent payload carried the decisive fact?
- What is the transfer frontier across different model families and modalities?
- Can latent payloads be inspected with calibrated probes without losing the advantage?
- What is the minimum auditable control envelope?
- How do bridge drift, model upgrades and codec revocation affect continuity?
- Can the system avoid a shared latent codec becoming the new monolithic point of failure?