# Literature Map — Pass 62: Recovery Surface, Unlearning and Hypernetwork Limits

## Core new sources
- **Xu et al., ICML 2026, PMLR 306 (peer-reviewed):** *Unlearning Isn't Deletion: Investigating Reversibility of Machine Unlearning in LLMs*. Task metrics can miss recoverability; representation-level analysis and recovery tests matter. https://proceedings.mlr.press/v306/xu26cd.html
- **Li et al., ICLR 2026 (peer-reviewed):** *Knowledge Externalization: Reversible Unlearning and Modular Retrieval in Multimodal Large Language Models*. Knowledge can be externalized to memory tokens and restored when those tokens survive. https://proceedings.iclr.cc/paper_files/paper/2026/hash/7e9c2053258b1bdd32ff2654802cd594-Abstract-Conference.html
- **Kim, Moon & Baik, Electronics 2026 (review):** *Machine Unlearning Across AI Systems: A Scoping Review of Evidence, Evaluation, and Deployment Contexts*. Maps deletion loci and evidence maturity across weights, adapters, caches, retrieval, federated and temporal contexts; prospective validation still needed. https://www.mdpi.com/2079-9292/15/16/3643
- **Chauhan et al., Artificial Intelligence Review 2024 (open-access review):** *A brief review of hypernetworks in deep learning*. Establishes scope of weight-generation methods and identifies scaling challenges; does not demonstrate arbitrary specialist regeneration. https://link.springer.com/article/10.1007/s10462-024-10862-8

## Evidence classification
- Peer-reviewed primary studies: Xu et al. (ICML 2026); Li et al. (ICLR 2026).
- Peer-reviewed synthesis/review: Kim et al. (2026); Chauhan et al. (2024).
- Vendor claims: none used.
- Preprints: none required for the principal conclusions.

## How this changes the Holobiont literature map
Pass 61 asked whether representation stitching is capability transfer. Pass 62 adds a preceding question: was the capability actually deleted, or does it survive in a memory token, adapter, retrieval index, cache, trace, shared generator or another organ? Recovery evidence must now be interpreted jointly with deletion-scope evidence.

## Contradictions and limitations
- Behavioral suppression can coexist with latent or recoverable information.
- Externalized memory can make restoration reliable, but this is artifact-based modular retrieval rather than peer-assisted regeneration.
- The 2026 scoping review is broad but its audit lifecycle is a synthesis that still requires prospective validation.
- Hypernetwork success within a learned task family does not imply information-free reconstruction outside that family.
