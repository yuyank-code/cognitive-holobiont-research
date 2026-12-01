# Source Ledger — Pass 46

## Peer-reviewed conference papers

1. Christou, Palma, Du, Hua, Mao (2026). **Beyond Retrieval: Deterministic Memory Governance with Pairwise Constraints and Certified Repair for Long-Term Language Agents.** AACL-IJCNLP 2026, pp. 5501–5518. DOI: 10.18653/2026.aacl-long.246.  
   https://aclanthology.org/2026.aacl-long.246/  
   Contribution: MemGov; must-link/cannot-link constraints, deterministic repair, obstruction certificates. Reported 47–51% unsafe retrieved combinations before governance and 0% after repair in evaluated settings, with about 2–4 percentage points answer-utility cost.

2. Zhang, Gui, Yang, Wei, Feng (2026). **Learning to Remember: End-to-End Training of Memory Agents for Long-Context Reasoning.** EMNLP 2026, pp. 29575–29599. DOI: 10.18653/2026.emnlp-main.1299.  
   https://aclanthology.org/2026.emnlp-main.1299/  
   Contribution: UMA, a learned proactive memory policy using structured CRUD memory plus raw-context retrieval; Ledger-QA and 13 temporal/state-tracking benchmarks.

3. Latimer et al. (2026). **Hindsight: Structured Agent Memory that Retains, Recalls, and Reflects.** ACL 2026 System Demonstrations, pp. 275–285.  
   https://aclanthology.org/2026.acl-demo.27/  
   Contribution: separate world, experience, observation, and opinion networks; temporal entity graph and retain/recall/reflect operations. Evidence class is system demonstration.

## Preprints and workshop papers

4. Wang et al. (2026-10-05). **PACMI: Provenance-Aware Cascading Memory Invalidation for Long-Term LLM Agents.** arXiv:2610.05732.  
   https://arxiv.org/abs/2610.05732  
   Contribution: typed provenance dependencies, validity states, cascading invalidation, stale-premise checks. Limitation: fixed 100-case/300-query benchmark with supplied topology and single temperature-zero run.

5. Margalit et al. (2026-06-23). **Governed Shared Memory for Multi-Agent LLM Systems.** arXiv:2606.24535.  
   https://arxiv.org/abs/2606.24535  
   Contribution: scope, time, provenance, propagation; MemClaw/ArgusFleet production case. Negative findings: direct-ID sub-tenant scope gap, deduplication suppressing contradiction detection, and write-latency cost.

6. Abbas, Zia, Windridge (2026-11-12). **Cited but Unused: Parametric Provenance in Retrieval-Augmented Generation.** arXiv:2611.17161.  
   https://arxiv.org/abs/2611.17161  
   Contribution: counterfactual value substitution to distinguish retrieved-context dependence from parametric-memory answers. NLI citation checks were near chance in tested settings; detector not accurate enough for deployment.

7. Wang et al. (2026-10-05). **The Right Memory in the Wrong Context: Verifying Retrieval Admissibility in Long-Term Agent Memory.** NeurIPS 2026 Workshop: Who Verifies the Agents? arXiv:2610.07309.  
   https://arxiv.org/abs/2610.07309  
   Contribution: admissible/inadmissible/unresolved memory-query labels; separates support, admissibility, prompt exposure, and disclosure. Workshop/preprint; exposure experiment small.

8. Yu et al. (2026-10-06). **Beyond Corrected Memory: Execution Consistency in Multi-Agent Systems.** arXiv:2610.08101.  
   https://arxiv.org/abs/2610.08101  
   Contribution: correct stored records do not establish task-duty fulfillment when action and handoff evidence is absent.

## Evidence discipline

Conference status is taken from ACL Anthology metadata. arXiv papers are preprints unless separately peer-reviewed. Production case studies are not treated as independent controlled benchmark replications. Reported point estimates are accompanied by their dataset, controls, and known limitations.
