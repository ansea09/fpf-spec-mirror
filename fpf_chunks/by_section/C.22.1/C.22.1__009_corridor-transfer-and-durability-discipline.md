---
chunk_kind: "child"
pattern_id: "C.22.1"
pattern_title: "Task-family adaptation signature"
section_id: "C.22.1:8"
section_title: "Corridor, transfer, and durability discipline"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.1/C.22.1__009_corridor-transfer-and-durability-discipline.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.22.1 — Task-family adaptation signature"
  - "C.22.1:8 — Corridor, transfer, and durability discipline"
line_start: 71965
line_end: 71976
dependencies:
  - "A.15"
  - "C.19.1"
  - "C.22"
  - "C.22.1"
  - "C.24"
  - "E.10"
  - "E.16"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "adaptation signature"
  - "budget-to-threshold"
  - "corridor entry"
  - "downside field"
  - "prior exposure"
  - "retention"
  - "stepping stone"
  - "task-family specialization"
  - "time-to-threshold"
  - "transfer"
---

### C.22.1:8 - Corridor, transfer, and durability discipline

- If the adaptation claim depends on entering a new solution corridor, publish the `corridorEntryBaseline` first: the prior repertoire, baseline set, or comparison family relative to which corridor entry is being claimed.
- State `corridorEntryEvidence` that supports the claimed difference from that baseline, such as a reproducible solution class, a stable descriptor shift or a supported stepping-stone sequence. Name what distinguishes the corridor. Trace the claimed advance back through the operations the holder performed. What can they construct or test now? If the claim is that a solution first became possible, check whether the earlier repertoire could do that under the same conditions (C.18 §4.3a). For a first use of an existing possibility, compare the attempts and their results. A change in encoding alone can move the descriptors of a familiar solution. One unfamiliar sample leaves entry open.
- If a stepping stone mattered, publish the stepping-stone evidence as part of the adaptation signature.
- Corridor or stepping-stone notes do not replace the work-measure threshold account; they explain why the adaptation path matters, not whether the threshold was reached.
- A fast threshold result is not yet enough to claim durable specialization.
- For transfer, identify the target task family, baseline and observed change there. To attribute that change to the earlier practice, give grounds that distinguish its effect from repeat testing, practice on the target or changed assistance when those explanations are plausible (C.28). State how far the evidence reaches across the target family. For the same `n` cases tested twice with `a` earlier and `b` later passes, the gain in the count is new passes less lost passes. To bound new passes, put the later passes first among earlier passes for the minimum, first among failures for the maximum. With only the totals given, the bounds are `max(0, b − a)` and `min(b, n − a)`. Match cases to locate which failures turned into passes under the test conditions.
- For retention, report when and under what support conditions performance was demonstrated again. Use a comparable criterion over the stated delay. An unobserved interval can remain open.
- If specialization harms neighboring task families, narrows reusable competence, or creates de-specialization cost, publish that in `downsideEffect?`.
- If post-threshold performance matters to later exploitation, publish `postThresholdEfficiency?` to show performance after threshold crossing.

