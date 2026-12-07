---
chunk_kind: "child"
pattern_id: "C.2.3"
pattern_title: "Formality of an Episteme"
section_id: "C.2.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.3/C.2.3__006_archetypal-grounding.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "C.2.3 — Formality of an Episteme"
  - "C.2.3:5 — Archetypal Grounding"
line_start: 55786
line_end: 55793
dependencies:
  - "A.16"
  - "A.18"
  - "A.19"
  - "B.3"
  - "C.19.2"
  - "C.2"
  - "C.2.2"
  - "C.2.4"
  - "C.2.7"
  - "C.2.LS"
  - "C.39"
  - "F.9"
keywords:
  - "Formality assessment"
  - "expression properties"
  - "language-state separation"
  - "local ordinal scale"
  - "partial order"
  - "proof"
  - "specification"
---

### C.2.3:5 - Archetypal Grounding

**Tell.** Ask what the expression enables its recipient to interpret or do, and which property enables it.

**Show (System).** A controller requirement in controlled language can state a clear bound. Typed invariants make its variables and condition explicit. An executable model enables simulation. A formal derivation can establish an invariant under declared plant assumptions. These contributions can be connected, but execution is not a required intermediate stage for every proof, and a proof does not establish the plant assumptions empirically. For example, a reviewer can read “in mode M the controller commands at most 0.06” as a bound on the command. A derivation for that output variable can settle the command limit in the model. To conclude that the fitted actuator stays within its travel limit, the reviewer also needs the plant response and the applicable initial conditions.

**Show (Episteme).** A research conjecture can gain stable terminology, explicit predicates and an expressed argument. Each change removes a particular obstacle to examination. A mathematical conjecture may remain non-executable and unproved while being fully precise about what is conjectured.

