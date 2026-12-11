---
chunk_kind: "child"
pattern_id: "G.3"
pattern_title: "CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
section_id: "G.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.3/G.3__006_archetypal-grounding.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "G.3 — CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
  - "G.3:5 — Archetypal Grounding"
line_start: 138615
line_end: 138646
dependencies:
  - "A.10"
  - "A.15.2"
  - "A.15.3"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CHR"
  - "B.3"
  - "B.3.4"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "E.10"
  - "E.5.1"
  - "E.5.3"
  - "F.0.1"
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.Core"
keywords:
  - "CHR Pack@CG-Frame"
  - "CHR authoring"
  - "CSLC lawfulness"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "characteristics"
  - "coordinates"
  - "edition pins"
  - "levels"
  - "scales"
  - "typed measurement"
  - "Φ/CL policy pins"
---

### G.3:5 - Archetypal Grounding

**AG‑1 — ML fairness auditing.** To compare deployed classifiers, first distinguish the fairness characteristic to be measured from the audit observations and from the later decision about an acceptable gap.
*System:* deployed classifiers evaluated across cohorts in a CG‑Frame that makes abstention or deferral explicit.
*CHR authoring:* publish `DemographicParityGap` and `EqualizedOddsGap` as Characteristics with:

* explicit ReferencePlane, with deployment population and sampling regime recorded separately as scope and protocol conditions,
* `ObservableOf` (audit protocol + uncertainty model + window),
* interval scale (bounded; zero semantics explicit),
* missingness semantics (cohort sparsity and label noise are typed),
* legality surfaces and guard surfaces that forbid illicit cohort mixing and require explicit proof hooks for aggregation across cohorts.

*Downstream:* CAL acceptance binds thresholds and failure behavior; selector remains set‑returning under partial orders and may treat “defer/abstain” as a first‑class outcome (tri‑state semantics pinned through `G.Core`).

**AG‑2 — Clinical diagnostics.**

An analyst wants to compare the observed sensitivity in two evaluation cohorts that use the same reference classification and inclusion rule. In cohort A, the system flagged 45 of the 50 reference-positive cases. The report for B says it flagged 30 reference-positive cases and omits the total number of reference-positive cases. The analyst can report A's observed sensitivity as 90% and B's count as 30. If B had at most 33 reference-positive cases, its sensitivity was higher than A's. If it had 34 or more, A's was higher. A bound that puts B on either side of that split settles the ranking. For specificity the comparison uses the reference-negative cases.
*System:* diagnostic pipelines compared in a CG‑Frame as datasets and protocols evolve.
*CHR authoring:* publish `Sensitivity` and `Specificity` as ratio‑scale, dimensionless Characteristics on `[0,1]`, with:

* explicit `ObservableOf` (trial protocol, inclusion criteria, uncertainty model),
* freshness/decay expectations for the stated use,
* legality surfaces that forbid averaging incompatible ordinal labels (e.g., severity grades) and require explicit unit/exposure constraints for any derived rate.

*Downstream:* CAL acceptance governs thresholds and guard-bands; source/proof/measurement references, including G.6 paths when used, identify the basis to reconsider after a relevant change.

**AG‑3 — Quality‑Diversity / Illumination (MAP-Elites/CMA-ME lineage).**

A composer asks whether an archive offers both sparse and dense rhythms **per beat**, regardless of playback speed. Suppose two phrases each have two note onsets per beat. At 60 and 120 beats per minute they give 120 and 240 onsets per minute respectively. A descriptor that bins by onsets per minute could put them in different cells even though they have identical density for the composer's purpose. For the composer, count the two phrases in the same rhythmic-density cell. An editor matching cuts to musical events can use 120 and 240 onsets per minute when playback speed is fixed.
*System:* a quality-diversity search system supplies an archive or front. In the CG-Frame, that set is the source for a declared set-result outcome under `G.5`.
*CHR authoring:* declare which Characteristics play Q/D/QD‑score roles and pin the metric definitions (descriptor map, distance definition, method editions) so archives are reproducible across runs and refresh can be triggered on edition changes. CHR does not scalarize partial orders; set‑return semantics are pinned through `G.Core`.

