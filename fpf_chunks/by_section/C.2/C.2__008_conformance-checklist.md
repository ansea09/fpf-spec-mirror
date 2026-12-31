---
chunk_kind: "child"
pattern_id: "C.2"
pattern_title: "Epistemic holon composition (KD-CAL)"
section_id: "C.2:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2/C.2__008_conformance-checklist.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.2 — Epistemic holon composition (KD-CAL)"
  - "C.2:7 — Conformance Checklist"
line_start: 58349
line_end: 58356
dependencies:
  - "A.1"
  - "A.10"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "E.17"
  - "E.17.0"
  - "E.24.PUB"
  - "U.Episteme"
  - "U.View"
keywords:
  - "ClaimScope"
  - "Congruence Level"
  - "F-G-R"
  - "Formality"
  - "KD-CAL"
  - "Reliability"
  - "assurance"
  - "epistemic holon composition"
  - "evidence"
  - "knowledge"
  - "provenance"
  - "trust"
---

### C.2:7 - Conformance Checklist

1. **C2-1 (Episteme constitution and neighbors).** Every `U.Episteme` **MUST** satisfy C.2.1 constitution (§4.1). State empirical grounding and edition through their separate relations. Apply the rules in §10 for viewpoints, views, expressions, mathematical representations, publications and carriers. Appearance beside a constitution value in a record supplies no additional identity component or episteme slot.
2. **C2-2 (Assessment meaning).** Any stated or used `[F,G,R]` **SHALL** be recoverable for one claim and use with a brief rationale. Identifying or publishing an episteme does not by itself require this tuple. For F use C.2.3. Declare the scale and mapping for any local rank. Formal validity needs no empirical score. CL is declared for **pairs only**.
3. **C2‑3 (Composition).** Authors **SHALL** identify support roles and dependencies under B.1.3/C.2.2 before combining inputs. Any numerical R or loss **MUST** have justified meanings, scales, assumptions and a receiving model under B.3. Otherwise return separate support and a bounded synthesis. No universal min/max or F-to-R conversion applies. F requires the properties of the essential constituents and their connections to support the claimed whole under C.2.3. For G, intersect the scopes of premises that must hold on the same slice. Where one stage supplies the next, trace the reachable results and establish what the chain can deliver (§4.3). Combine independently supported areas by SpanUnion under A.2.6. For reuse that depends on a changed value or mapping, the actual operation or relation and its warranted limitations **MUST** remain recoverable; do not hide contrary evidence or unsupported scope.
4. **C2‑4 (Cross-notation use).** Cross-notation reasoning **MUST** recover the source and target expressions, their correspondence, and the preservation needed by the inference. A `NotationBridge` edge may record these relations and their limitations. State CL where the receiving rule uses it, including the KD-CAL substitution constraint in §4.1.
5. **C2‑5 (Work performer).** The performer of `U.Work` **MUST** be a System. Keep any guiding episteme distinct from that performer.

