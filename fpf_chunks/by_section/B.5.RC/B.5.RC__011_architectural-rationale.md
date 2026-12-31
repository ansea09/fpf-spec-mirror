---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:10"
section_title: "Architectural Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__011_architectural-rationale.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:10 — Architectural Rationale"
line_start: 54642
line_end: 54651
dependencies:
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "C.29.1"
  - "C.29.2"
  - "C.39"
keywords:
---

### B.5.RC:10 - Architectural Rationale

Backward recovery and forward construction answer complementary questions. The backward direction reveals what the desired result requires. The forward direction tests whether the available inputs and operations can supply it. Either direction alone can leave a gap: a plausible plan may lack an executable step, while available operations may produce objects irrelevant to the question.

The method follows the construction's dependency structure. One intermediate object can support several later steps, and several objects can be required jointly. Preserving these relations makes the construction intelligible and helps divide its execution among performers. The receiving operation determines what a collaborator needs to supply.

A construction can supply an object whose properties we need to establish. The argument for a property can in turn justify the next operation or show where the construction must change (§§4.2, 4.5). In §5.1 the radii establish equality of the sides. In §5.2 the fit permits assembly, but the loads and the carrying limit can still call for a different design.

B.5 coordinates these contributions within inquiry. C.39.INV develops a missing operation from the effect needed and the means at hand. C.29.2 develops a computational formulation, and A.6.3.RT prepares an operative expression.

