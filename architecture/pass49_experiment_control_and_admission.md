# Architecture Note — Pass 49: Experiment Control and Federation Admission

## Purpose

This architecture translates the Treatise's central claim into a system that can decide whether to activate a federation and later prove whether its organs contributed.

## Admission controller

Inputs:
- task family and critical-path estimate;
- evidence partition and ownership;
- estimated organ competence and calibration;
- parallelism and modality requirements;
- failure-isolation value;
- resource/latency envelope;
- privacy and principal boundaries.

Output:
- simplest sufficient execution architecture;
- predicted utility and uncertainty;
- predicted cost vector;
- conditions that trigger escalation to federation.

If predicted incremental verified utility is non-positive or too uncertain, choose a single model, MoE or simpler workflow.

## Experiment control plane

- Freeze model and harness manifests.
- Assign task seeds and randomized execution order.
- Record evidence visibility at every organ.
- Record all tool, memory, communication and verifier events.
- Enforce root-task resource entitlements.
- Export immutable traces for independent analysis.
- Keep held-out task families inaccessible to tuning.

## Evidence ownership randomizer

Separate organ identity from evidence assignment. This enables a crossed experiment:
- same organ, evidence changed;
- same evidence, organ changed;
- both changed;
- evidence withheld;
- receiver receives union of evidence.

## Synthesis controller

Preserve independently scored candidate claims and proposals. Prefer claim-level evaluation and evidence links over whole-answer consensus. Retain dissent and abstain when claims cannot be reconciled.

## Governance

The admission controller may choose a simpler architecture; it cannot relax safety, privacy, authorization or resource ceilings to force a federation win. The evaluation system remains independent of the Meta-Organ.
