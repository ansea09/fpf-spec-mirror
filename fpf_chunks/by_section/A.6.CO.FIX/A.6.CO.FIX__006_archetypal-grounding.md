---
chunk_kind: "child"
pattern_id: "A.6.CO.FIX"
pattern_title: "Make Local Corrections Work Together"
section_id: "A.6.CO.FIX:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.CO.FIX/A.6.CO.FIX__006_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.6.CO.FIX — Make Local Corrections Work Together"
  - "A.6.CO.FIX:5 — Archetypal Grounding"
line_start: 18742
line_end: 18755
dependencies:
  - "A.3.3.TR"
  - "A.6.CO"
  - "C.31"
  - "C.39"
  - "C.43"
keywords:
  - "convergence"
  - "fairness"
  - "idempotence"
  - "potential games"
  - "self-stabilisation"
---

### A.6.CO.FIX:5 - Archetypal Grounding

#### A.6.CO.FIX:5.1 - Three correctors that all get a turn

One service restores a work item from a holding area to an active queue. A second returns an unreviewed item to holding. A reviewer can clear the item only while it is active. Each operation, repeated immediately, makes no further change. Clearance ends the work. Nothing else moves the item.

From holding, run the first, the second, then the reviewer. The item is back in holding and the reviewer finds nothing. All three can keep taking turns. In §4.3 the two locations form one group. The reviewer’s call in holding supplies the third internal step. Requiring equally many calls solves nothing.

If the agents may change the return rule, require review to finish in the active queue before a return. The agent that can return the item needs evidence of clearance or must be prevented from acting early. If a previous return is already in flight, first ensure it cannot reverse clearance. With those conditions and recurring calls, review now succeeds. A particular review time still needs a bound on waiting.

#### A.6.CO.FIX:5.2 - Choosing which copy to use

Two editions each carry one of two dates. Each editor copies the date from the other edition on seeing a difference. With fresh reads and one editor at a time, either first act brings agreement, but which date wins depends on who goes first. If both read before either writes, they can swap dates and repeat. If only agreement matters, making each comparison and change indivisible can suffice. If the date must be the one in the signed decision, first establish it from that decision and restore it wherever it differs.

