---
chunk_kind: "child"
pattern_id: "G.0"
pattern_title: "Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
section_id: "G.0:5"
section_title: "Archetypal Grounding — Tell–Show–Show; System / Episteme"
source_path: "FPF-Spec.md"
output_path: "by_section/G.0/G.0__006_archetypal-grounding-tell-show-show-system-episteme.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "G.0 — Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
  - "G.0:5 — Archetypal Grounding — Tell–Show–Show; System / Episteme"
line_start: 154529
line_end: 154559
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CN"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.23"
  - "E.10"
  - "E.5"
  - "E.5.2"
  - "F.9"
  - "G.1"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "CG-Frame"
  - "CG-Spec"
  - "CL-routing"
  - "ComparatorSet"
  - "MinimalEvidence"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "ScaleComplianceProfile (SCP)"
  - "admissible comparison and aggregation"
  - "edition pins"
  - "evidence requirements"
  - "Γ-fold"
  - "Φ(CL)"
  - "Φ_plane"
---

### G.0:5 - Archetypal Grounding — Tell–Show–Show; System / Episteme

#### G.0:5.1 - Archetype 1: System comparability under mixed evidence and unit constraints

Two laboratories each test a candidate electric drive on the same specified duty cycle. They want to rank the two drives by energy efficiency. One reports electrical energy in kWh, the other in MJ. The useful output for this comparison is mechanical work delivered at the shaft. Some records are incomplete.

The team averages an ordinal safety rating, mixes units (“kWh” vs “MJ”), and silently treats missing lanes as zeros. Cross-lab reuse also leaves any differences in measurement meaning and their effects unexplained.

Start with the efficiency question. At the agreed input and shaft boundaries, express useful shaft work and positive electrical input over the specified duty cycle in the same energy unit. Divide work by input for each drive. The higher ratio indicates greater efficiency. Pair work with input from the same drive and cycle or justify the substitution. With uncertain pairing use bounds covering all supported pairings. Leave a ranking open if it depends on the pairing. If both drives delivered the same positive useful work, smaller input suffices to rank them. If only input is known, equal consumption is compatible with different useful outputs. A ranking by efficiency then needs another ground.

A conformant `CG‑Spec`:

* specifies the comparator justified for each characteristic, including order comparisons for ordinal safety ratings,
* declares the `MinimalEvidence` lanes and carriers for each characteristic, together with the freshness windows used in this lab comparison,
* declares explicit failure behavior wiring (tri-state semantics delegated to `G.Core`),
* exposes Bridge and bounded-use pins when reuse projects between different local meanings under A.19.CN/F.9; unit conversion within the declared comparison basis follows CN-Spec and SCP,
* publishes the pinned editions so parity/refresh can detect drift.

#### G.0:5.2 - Archetype 2: Epistemic comparability for selected-set publication across traditions

A team selects an R&D set using multiple evaluation traditions: safety assurance, cost models, and readiness heuristics.

The team collapses partial orders into a single score, hides the threshold policy in code, and cannot explain why cross-tradition penalties changed between runs.

A conformant `CG‑Spec`:

* defines a comparator bundle for the decision. If safety assurance sets an eligibility condition, apply the declared policy before comparing eligible sets on cost and readiness. When one eligible set is cheaper and another readier, Pareto comparison alone can leave both available. Use a priority between the characteristics only when the decision policy gives it. Otherwise, return the trade-off to the chooser,
* pins `CNSpecRef.edition` and the editioned segments (`ComparatorSetRef.edition`, `SCPRef.edition`, `MinimalEvidenceRef.edition`),
* makes `AcceptanceStubs` explicit as templates while locating thresholds in CAL (G.4),
* ensures RSCR triggers are emitted when comparator or policy pins change.

