---
chunk_kind: "child"
pattern_id: "G.3"
pattern_title: "CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
section_id: "G.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.3/G.3__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "G.3 — CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
  - "G.3:5 — Archetypal Grounding"
line_start: 157803
line_end: 157838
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
*CHR authoring:* For two groups define which binary decision is observed and how deferrals count. For `DemographicParityGap` take the absolute difference in positive decision rates. For `EqualizedOddsGap` here compare those rates within each binary reference class and take the larger absolute difference. Even equal class-specific rates can yield different overall rates when the mix of classes differs across groups and the positive rates differ between classes. Publish both definitions with:

* explicit ReferencePlane, with deployment population and sampling regime recorded separately as scope and protocol conditions,
* `ObservableOf` (audit protocol + uncertainty model + window),
* the common scale of absolute differences in proportions (zero for equality of the compared rates, at most one, multiply by 100 for percentage points),
* separate treatment of small groups (uncertainty), empty cells (rate undefined) and unreliable reference labels (assess misclassification),
* legality surfaces and guard surfaces that forbid illicit cohort mixing and require explicit proof hooks for aggregation across cohorts.

*Downstream:* CAL acceptance sets thresholds and failure behavior. A classifier can defer a decision in the measured population. Independently, a G.5 selector may return a set or abstain from selecting classifiers when the evidence is inadequate. Keep eligibility and the returned set distinct under `G.Core`.

**AG‑2 — Clinical diagnostics.**

An analyst wants to compare the observed sensitivity in two evaluation cohorts that use the same reference classification and inclusion rule. In cohort A, the system flagged 45 of the 50 reference-positive cases. The report for B says it flagged 30 reference-positive cases and omits the total number of reference-positive cases. The analyst can report A's observed sensitivity as 90% and B's count as 30. For B’s reference-positive total `n ≥ 30`, `30/n > 45/50` exactly when `n < 33⅓`. B leads up to 33, A from 34 on. A bound that puts B on either side of that split settles the ranking. For specificity the comparison uses the reference-negative cases.
*System:* diagnostic pipelines compared in a CG‑Frame as datasets and protocols evolve.
*CHR authoring:* publish `Sensitivity` and `Specificity` as ratio‑scale, dimensionless Characteristics on `[0,1]`, with:

* explicit `ObservableOf` (trial protocol, inclusion criteria, uncertainty model),
* freshness/decay expectations for the stated use,
* legality surfaces that forbid averaging incompatible ordinal labels (e.g., severity grades) and require explicit unit/exposure constraints for any derived rate.

*Downstream:* CAL acceptance governs thresholds and guard-bands; source/proof/measurement references, including G.6 paths when used, identify the basis to reconsider after a relevant change.

**AG‑3 — Quality‑Diversity / Illumination (MAP-Elites/CMA-ME lineage).**

A composer asks whether an archive offers both sparse and dense rhythms **per beat**, regardless of playback speed. Suppose two phrases each have two note onsets per beat. At 60 and 120 beats per minute they give 120 and 240 onsets per minute respectively. A descriptor that bins by onsets per minute could put them in different cells even though they have identical density for the composer's purpose. The phrases agree on this coordinate. Other descriptors can put them in different archive cells. An editor can use the onset rate to estimate how many cuts a minute might allow. To synchronize them, recover the event times.
*System:* a quality-diversity search system supplies an archive or front. In the CG-Frame, that set is the source for a declared set-result outcome under `G.5`.
*CHR authoring:* declare which Characteristics play Q/D/QD‑score roles and pin the metric definitions (descriptor map, distance definition, method editions) so others can apply the same measurements and identify edition changes that call for refresh. To reconstruct the archive itself, recover its contents or enough to derive them under the retention policy, including the competing variants and any consequential order or tie choices (C.18 §§4.1, 4.3). CHR does not scalarize partial orders; set‑return semantics are pinned through `G.Core`.

**AG‑4 — Library requests.** A reader waits from placing a request until the book is ready. Two staff members can prepare the book and arrange access at the same time. Starting both preparations together can shorten the wait while using the same staff hours. Changing minutes to seconds leaves the unit of observation unchanged. For a report on all requests placed this month, include requests still waiting at the end of the month. The time already spent waiting gives a lower bound on the eventual wait if the request is fulfilled.

**AG‑5 — Grading two batches.** Inspectors have rated one item poor and one good in A, both fair in B. Half of A and all of B reach fair or better. Half of A and none of B reach good. To favour A by mean code, make the upper gap larger. With codes 1, 2, 4 the means are 2.5 and 2. With codes 1, 3, 4 the means are 2.5 and 3. If A’s poor item had instead earned fair, A would tie at the first mark and lead at the second under the same grading rule. Now A would lead under every increasing coding (§4.3 S5). If the purchaser accepts a batch only when every item reaches at least fair, check the lowest grade in each batch.

