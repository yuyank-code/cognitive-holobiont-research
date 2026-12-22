# Source Ledger — Pass 49 (2026-12-22)

1. Du, Zhuoyun et al. **Enabling Agents to Communicate Entirely in Latent Space.** ACL 2026, pp. 27106–27129. Peer-reviewed. https://aclanthology.org/2026.acl-long.1248/ DOI: 10.18653/v1/2026.acl-long.1248
   - Reports Interlat, heterogeneous-model latent communication and compression with up to 24× inference acceleration while retaining competitive performance.
   - Boundary: feasibility study; no universal interlingua or universal advantage claim.
2. Zhang, Shinan et al. **LatCom: Cross-Agent Latent Compression for Efficient Multi-Agent Collaboration.** EMNLP 2026, pp. 24531–24547. Peer-reviewed. https://aclanthology.org/2026.emnlp-main.1068/ DOI: 10.18653/2026.emnlp-main.1068
   - Reports 2.46× average inference speed vs LatentMAS, 70.3% fewer tokens and +0.46 average accuracy on Qwen-4B benchmarks.
   - Boundary: benchmark/model scope; efficiency gain larger than reported accuracy gain.
3. Mou, Xinyi et al. **HyLaT: Efficient Multi-Agent Communication via Hybrid Latent–Text Protocol.** EMNLP 2026, pp. 4153–4167. Peer-reviewed; SAC Highlight Award. https://aclanthology.org/2026.emnlp-main.181/ DOI: 10.18653/2026.emnlp-main.181
   - Hybrid latent payload for elaborate signals and concise text for critical interpretable signals.
   - Boundary: replicate outside reported tasks and model setup.
4. Smith, Damian; Mannering, Harvey; Marcu, Antonia. **Functional Alignment Can Mislead: Examining Model Stitching.** ICML 2025, PMLR 267:55972–55998. Peer-reviewed. https://proceedings.mlr.press/v267/smith25a.html
   - Demonstrates functional stitching between representations that can encode very different information, including different modalities/tasks and clustered noise.
   - Boundary: critique of stitching inference, not direct test of latent MAS.
5. Kim, Yubin et al. **Capable language models can outgrow the benefits of collaboration.** Nature Machine Intelligence, 2026. Project summary: https://www.media.mit.edu/projects/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/overview/
   - MIT summary reports 260 configurations, six benchmarks, five architectures, matched per-system compute ceilings; single-agent capability is a key predictor and collaboration may become net-negative.
   - Boundary: the ~45% saturation rule is fitted to tested benchmark/task settings and is not a universal threshold.
