# Living Literature Map — Pass 47: Latent Communication Cost and Causal Utility
**Date:** 2026-12-20

## Latent communication: new additions
1. **Tao et al. (2026), LatentCommBench, arXiv:2612.03355 — preprint.** Seven methods; shared-input and private-evidence regimes; matched single-model and text anchors; joint performance/latency/byte accounting. Negative average result for latent methods in both settings. Mechanism diagnostics: content insensitivity, KV context contamination, numerical fragility, and distractor-dominated payloads. https://arxiv.org/abs/2612.03355
2. **Du et al. (2026), Interlat, ACL 2026 — peer-reviewed.** Demonstrates a latent inter-agent communication implementation and reports benefits in its evaluated tasks. It is positive feasibility evidence, not proof of heterogeneous universal interoperability. https://aclanthology.org/2026.acl-long.1248/
3. **Zou et al. (2025/2026), LatentMAS, arXiv:2511.20639 — preprint record.** Positive results in its reported benchmarks; interpret alongside the newer controlled negative benchmark. https://arxiv.org/abs/2511.20639
4. **Lähner & Moeller (2024), On the Direct Alignment of Latent Spaces, PMLR UniReps — peer-reviewed workshop paper.** Direct linear transformations can align selected spaces; does not establish semantic or causal interchangeability. https://proceedings.mlr.press/v243/lahner24a.html
5. **Hüttebräucker et al. (2024), Relative Representations of Latent Spaces enable Efficient Semantic Channel Equalization, arXiv:2411.19719 / IEEE Globecom Workshops 2024.** Anchor-relative representations are a possible interoperability method; test task-specific information retention and anchor distribution shift. https://arxiv.org/abs/2411.19719

## Collaboration scaling and collective information
6. **Kim et al. (Nature Machine Intelligence; MIT Media Lab project summary, accessed 2026-12-20), Capable language models can outgrow the benefits of collaboration.** 260 configurations, six agentic benchmarks, matched per-system compute ceilings, three model families, five architectures. Task and capability dependent; collaboration can help or harm. Institutional summary: https://www.media.mit.edu/projects/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/overview/
7. **Li, Naito & Shirado (ICML 2026), HiddenBench.** Collective information exploration failure under distributed private information; structured elicitation protocol improves. https://proceedings.mlr.press/v306/li26ej.html

## Synthesis
Latent alignment is technically possible, but current evidence does not justify a universal shared latent language. The newest broad diagnostic preprint finds no average score advantage over text or single-model anchors after explicit byte accounting. Treat LatentMAS/Interlat as bounded positive feasibility reports, not as a decisive system-level result. Collaboration itself is conditional: private complementary evidence and parallel research can justify teams, while sequential or already-solvable tasks may not.

## Evidence-quality cautions
- LatentCommBench is a preprint; replicate its benchmark and inspect implementation details before treating the negative result as settled.
- The MIT page summarizes a Nature Machine Intelligence paper; use the linked primary paper for exact methods and confidence intervals.
- Interlat and LatentMAS report positive results on their own benchmark selections; avoid cross-paper score comparisons without shared models, tasks, prompts, and budget accounting.
- Representation alignment papers establish transformations, not that transferred activations are understood or causally used.
