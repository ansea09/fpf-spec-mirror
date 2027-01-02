---
chunk_kind: "child"
pattern_id: "C.29.1"
pattern_title: "Mathematical Result Transfer"
section_id: "C.29.1:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.1/C.29.1__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.29.1 — Mathematical Result Transfer"
  - "C.29.1:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 81569
line_end: 81581
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "C.29"
keywords:
---

### C.29.1:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | How it changes the answer | Repair |
|---|---|---|
| “The numbers match in both formulas.” | Matching sampled values can conceal different domains or operations. | Derive the comparison for the claimed domain, or limit the conclusion to the cases established. |
| Treating a reported total as the amount open to a new commitment | The same total can cover different prior commitments, leaving different amounts available. | Derive what remains available from the rule for commitments. Compare when a new commitment is possible and how it changes that amount (§§4.3–4.4, 5.1). |
| Choosing a convenient representative | The chosen route's cost is assigned to a summary that also represents other costs. | Establish independence or define the intended class operation, such as minimum over compatible routes. |
| Transferring arithmetic while dropping availability | The calculation allows a continuation the earlier step has ruled out (§5.2). | Restore the permission or history needed for composition. If dropping the restriction preserves every feasible option and its cost, the relaxed minimum still gives a lower bound (§4.5). |
| Reversing a many-to-one map without justification | Equal receiving values are treated as identical source states or as a unique source action. | Retain a distinguishing quantity or construct an allowed source witness for the result. |
| Treating one preserved quantity as a complete state | The retained quantity updates correctly even though the required answer can still differ. | Express the query in retained variables and bound or recover what the query still needs (§§4.4–4.5). In §5.3 the maximum also depends on the temperature contrast. |
| Rejecting every inexact transfer | A sufficient threshold bound is discarded because it is not a reconstructed value. | Compare the justified bound with the decision. |
| Treating physical interpretation as another algebraic equality | A correct thermal derivation is taken to validate its exchange law for bodies. | State the model's physical premises and establish their application through physical and measurement work. |

