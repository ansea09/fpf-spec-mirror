---
chunk_kind: "child"
pattern_id: "C.29.3"
pattern_title: "Computational Realization"
section_id: "C.29.3:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.3/C.29.3__003_problem.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.29.3 — Computational Realization"
  - "C.29.3:2 — Problem"
line_start: 81223
line_end: 81230
dependencies:
  - "A.3.3"
  - "A.6.1"
  - "B.5.MPC"
  - "C.16"
  - "C.29.2"
keywords:
---

### C.29.3:2 - Problem

An abstract operation can be well defined while its proposed execution changes the question. Check which input distinctions reach the system (§4.2, illustrated in §5.1). Derive the operation it performs and interpret its output (§§4.3–4.5, illustrated in §5.2). For simultaneous uses, trace what is shared and what each user can still do (§§4.3, 4.5, illustrated in §5.3).

The failure can occur before execution, during intermediate actions or when the result is interpreted. More arithmetic at the middle of the calculation leaves those failures in place. A successful trace of one input can also leave another required input outside the representable range, or omit an interleaving that breaks a shared-state assumption.

A practitioner needs to construct the correspondences, establish the property needed by the receiving use and locate which part to change when the interpreted execution fails to supply that property. The useful comparison can concern a value, a bound, a probability distribution or a property maintained throughout an interaction.

