---
chunk_kind: "child"
pattern_id: "C.32.P2S"
pattern_title: "Problem-to-Structure Architecturing Unfolding"
section_id: "C.32.P2S:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.P2S/C.32.P2S__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.P2S — Problem-to-Structure Architecturing Unfolding"
  - "C.32.P2S:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 90294
line_end: 90306
dependencies:
  - "A.1"
  - "A.1.SCR"
  - "A.1.STM"
  - "A.15.6"
  - "A.22"
  - "C.22.2"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.31"
  - "C.32"
  - "C.33"
  - "C.35"
  - "E.17"
  - "E.24.PUB"
keywords:
---

### C.32.P2S:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
|---|---|---|
| Description stop | The project stops after producing a view set, diagram, ADR-like record, or architecture description although the assignment also calls for a candidate, decision, realization or feedback path still missing. | Resume at the missing contribution. Use steps 2–5 for structures and candidates, 6–7 for comparison and decision, 9–10 for realization and 11 for feedback. |
| Relation index P2S | The P2S artifact lists neighboring patterns but does not tell the architect what to do from pressure to subject-side actual structures recovered from facts that obtain. | Start with the action or answer the recipient needs. Follow its prerequisites back to the first missing connection. Use the P2S steps to explain how to supply it and follow its effects forward through the relevant links among pressure, structural uncertainty, candidates, retention or selection, decision, descriptions, method and work handoff, Work, actual changes, subject-side actual structures, feedback, and a return selected for the next question. |
| Eval-as-decision | An eval result, score, metric, telemetry event, or dashboard value selects the architecture. | Use `C.32.ACE` for the eval, `C.16` for measurement, and `C.25` for composite quality; check other required outcomes for losses and apply step 11 if performance falls short. Use comparison, selected-set, local-choice, or `C.32.PAD` if selection or decision is current. |
| Hidden architecture-influence basis | The transformed-side candidate is designed as if no typed Work, communication, tool, method, deployment, evidence, selected-structure, or architecture-side source constrains it. | Open the architecture-influence branch and `C.32.CONWAY`; recover every source's kind and obtaining direct relation or provisional disposition, then add candidate families that change the influence-source side, transformed side, both, or a bounded mismatch while keeping actor, Work, changed-referent, and transformation facts separate. |
| Lost structure left silent | The description, decision, method handoff, or eval report compresses away distinctions needed for later work. | Check the conclusions and grounds still possible for the recipient. For a decision, can they act across all the remaining arrangements and keep the promised choices open? Find the missing distinction if needed (§4, step 3). Explain what the current description retains and when stronger inspection of the selected or expected structure is needed; use the structural-information slots if a record helps. |
| Work-pattern takeover | P2S prose starts authorizing Work occurrences or replacing method, readiness, WorkPlan, or separate assertion or record epistemes about performed work. | Keep P2S as architecture carry-through. Use `A.3.1` for Method identity, `A.3.2` for `MethodDescription` membership, and A.15-family patterns for method-work alignment and work claims. Keep in the P2S card only references plus expected selected-structure effects. |
| Selected structure treated as actual | A decision, model, description, view, evaluation result, or matching label is used as proof that the selected structure obtains. | Recover the subject-side `U.Structure` under `A.22` from its declared substrate and obtaining relation occurrences, applied constraints, invariants, or other selected-organization facts. Use C.30 `ArchitectureRelation` only when its holon and selected-structure participants satisfy the obtaining predicate; keep modal content in `ArchitectureClaim`. Keep descriptions and evaluations separate, and use the relevant patterns to test conformance. |
| Common work treated as one composite transformation | Several changes are treated as one because the same work contributed to them, they concern the same configuration or they occurred together. | Identify every actual transformation independently under `A.3.4`; cite direct work-to-change facts; return the missing-governor blocker if the receiving claim needs transformation composition. |

