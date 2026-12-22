---
chunk_kind: "child"
pattern_id: "C.18"
pattern_title: "Open-Ended Search Archive and Front Stewardship"
section_id: "C.18:6"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.18/C.18__008_archetypal-grounding.md"
commit_sha: "50938fb9bf4983689185df854daf4c2a14510a82"
heading_path:
  - "C.18 — Open-Ended Search Archive and Front Stewardship"
  - "C.18:6 — Archetypal Grounding"
line_start: 65264
line_end: 65293
dependencies:
  - "A.15"
  - "A.19"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "C.16"
  - "C.19"
  - "C.30"
  - "C.36"
  - "C.40"
  - "E.18"
  - "E.18.1"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "currentness"
  - "descriptors"
  - "exploration archive"
  - "generation history"
  - "lineage"
  - "non-dominated front"
  - "open-ended search"
  - "refresh"
  - "retained exploration value"
  - "telemetry"
---

### C.18:6 - Archetypal Grounding

**System-facing case.** A robotics team uses gait variants to distinguish the speed–energy trade-off from the range of movement patterns retained for further search. Suppose two gaits run equally fast and use equal energy but coordinate their legs differently on the new terrain. Compare the leg movements under the archive’s descriptor rule. If they occupy different cells, retaining both represents both coordination patterns within that archive. The front records non-dominated speed and energy relations under declared measures. To justify a gait as a stepping stone, identify a change for the new terrain that depends on its coordination. What else could supply that starting point? Telemetry reports coverage. A selected-set result may later be declared through `G.5`. If it must be available to an audience, use `E.17` for its source-backed publication face and return to source and `E.24.PUB` for the publication occurrence and availability. Performed test runs use A.15.

**Architecture case.** A cooling-module project keeps an archive of modular layout variants and a front over maintainability and energy use. C.18 records descriptors, archive policy, front relation, and telemetry. Use C.30 to name the selected structure and affected architecture characteristic, then decide whether to make an architecture move with a retained variant.

**Cultural case.** A dance-lab project generates movement variants around several source labels. C.18 records generated variants, descriptors, archive membership, front relation, and lineage. Use C.36 to determine whether the lab is deliberately changing the cultural practice; use F.17/F.9 when a label correspondence is needed and F.18 when the work needs a durable new name.

**Completed front/archive comparison.** Suppose three eligible cooling-module candidates have comparable readings for energy per operating cycle and time for the same service operation. Both quantities are minimized under the declared comparator.

| Candidate | Energy per cycle | Service-operation time |
| --- | --- | --- |
| A | 8 kWh | 20 min |
| B | 10 kWh | 25 min |
| C | 12 kWh | 15 min |

A dominates B because both readings are lower. A and C are incomparable: A uses less energy, while C takes less service time. The front is therefore `{A, C}`. The project's archive policy also retains one representative of every admitted connector family for later recombination. B is the only available representative of family J, so the archive retains B even though B is absent from the front. That retention is a coverage decision under the stated policy, not evidence that B performs better or will produce a successful later design.

Suppose a fourth eligible module matches A on both comparison coordinates. For these four modules the two nondominated objective vectors stay (8 kWh, 20 min) and (12 kWh, 15 min). A purchaser seeking one design per vector can use A and C. A request for the identities of every efficient module also requires the fourth identity. This conclusion extends to a larger eligible population only when the remaining designs are accounted for under the same comparison.

For the original three modules, return front `{A, C}` and retain B in the archive as the family-J representative. No selected-set declaration or design choice follows automatically. If another J-family variant arrives, reconsider retention under the same policy; if the comparator or measurement basis changes, recompute the affected front relations.

**Why retain comparisons after rejecting B?** Withdraw A and keep the other readings. B consumes less energy than C and takes longer to service. Both are now on the front.

Could we infer this from the old front and A’s dominance over B? At 13 kWh and 25 minutes B would have left both facts unchanged. Yet only C would remain after losing A. We need the comparison between B and C.

Restore B to 10 kWh and add A’s match. Losing A alone still leaves B off the front. Losing the common supplier of A and its match can remove both together. If B and C remain, B joins C (§4.4.1).

**Which records do we need?** Suppose B and C always qualify. Either A or its match qualifies, never both, and we do not know which. Pool all four (§4.4.2). A, its match and C form the pooled front. Only C is sure to be on the front. Comparing just B and C would wrongly include B. Either A or its match excludes it. We know both efficient vectors, (8 kWh, 20 min) and (12 kWh, 15 min). To name every efficient module we still need to learn whether A or its match qualifies. Now allow A and its match to drop out together. The same *I* and *U* still guarantee only C, but B can now join it.

