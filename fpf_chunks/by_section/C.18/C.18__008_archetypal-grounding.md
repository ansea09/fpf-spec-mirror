---
chunk_kind: "child"
pattern_id: "C.18"
pattern_title: "Open-Ended Search Archive and Front Stewardship"
section_id: "C.18:6"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.18/C.18__008_archetypal-grounding.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.18 — Open-Ended Search Archive and Front Stewardship"
  - "C.18:6 — Archetypal Grounding"
line_start: 65182
line_end: 65209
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

**System-facing case.** A robotics team uses gait variants to distinguish the speed–energy trade-off from the range of movement patterns retained for further search. Suppose two gaits run equally fast and use equal energy but coordinate their legs differently on the new terrain. Compare the leg movements under the archive’s descriptor rule. If they occupy different cells, retaining both represents both coordination patterns within that archive. The front records non-dominated speed and energy relations under declared measures. To justify a gait as a stepping stone, identify a change for the new terrain that depends on its coordination. What else could supply that starting point?

**Cultural case.** Two dance labs submit variants under different style names. In an archive organised by steps and timing the variants may occupy the same cell. An archive organised by lines of transmission can distinguish two lineages of the same sequence. Which difference must survive for the next search? Establish the local senses before matching names (F.17, F.9). To tell whether dancers have adopted a variant, investigate its use (C.36).

**Architecture case. How does the archive differ from the front?** Suppose three eligible cooling-module candidates have comparable readings for energy per operating cycle and time for the same service operation. Both quantities are minimized under the declared comparator.

| Candidate | Energy per cycle | Service-operation time |
| --- | --- | --- |
| A | 8 kWh | 20 min |
| B | 10 kWh | 25 min |
| C | 12 kWh | 15 min |

A dominates B because both readings are lower. A and C are incomparable: A uses less energy, while C takes less service time. The front is therefore `{A, C}`. The project's archive policy also retains one representative of every admitted connector family for later recombination. B is the only available representative of family J, so the archive retains B even though B is absent from the front. That retention is a coverage decision under the stated policy, not evidence that B performs better or will produce a successful later design.

Suppose a fourth eligible module matches A on both comparison coordinates. For these four modules the two nondominated objective vectors stay (8 kWh, 20 min) and (12 kWh, 15 min). A purchaser seeking one design per vector can use A and C. A request for the identities of every efficient module also requires the fourth identity. This conclusion extends to a larger eligible population only when the remaining designs are accounted for under the same comparison.

For the original three modules, return front `{A, C}` and retain B for recombination. Another member of J would reopen that retention decision. A change of measurement basis calls for rechecking the affected comparisons. To decide on a change to the cooling system, identify the structure and characteristic it affects (§4.5, C.30).

**Why retain comparisons after rejecting B?** Withdraw A and keep the other readings. B consumes less energy than C and takes longer to service. Both are now on the front.

Could we infer this from the old front and A’s dominance over B? At 13 kWh and 25 minutes B would have left both facts unchanged. Yet only C would remain after losing A. We need the comparison between B and C.

Restore B to 10 kWh and add A’s match. Losing A alone still leaves B off the front. Losing the common supplier of A and its match can remove both together. If B and C remain, B joins C (§4.4.1).

**Which records do we need?** Suppose B and C always qualify. Either A or its match qualifies, never both, and we do not know which. Pool all four (§4.4.2). A, its match and C form the pooled front. Only C is sure to be on the front. Comparing just B and C would wrongly include B. Either A or its match excludes it. We know both efficient vectors, (8 kWh, 20 min) and (12 kWh, 15 min). To name every efficient module we still need to learn whether A or its match qualifies. Now allow A and its match to drop out together. The same *I* and *U* still guarantee only C, but B can now join it.

