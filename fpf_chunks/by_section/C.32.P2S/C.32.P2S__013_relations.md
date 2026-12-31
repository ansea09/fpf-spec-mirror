---
chunk_kind: "child"
pattern_id: "C.32.P2S"
pattern_title: "Problem-to-Structure Architecturing Unfolding"
section_id: "C.32.P2S:12"
section_title: "Relations"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.P2S/C.32.P2S__013_relations.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.P2S — Problem-to-Structure Architecturing Unfolding"
  - "C.32.P2S:12 — Relations"
line_start: 89386
line_end: 89443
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

### C.32.P2S:12 - Relations

**Builds on:**

| Pattern | Contribution |
| --- | --- |
| `A.1` and `A.1.SCR` | An existing system boundary. |
| `A.15.6` | Project system-of-interest designation and intended-system separation. |
| `A.1.STM:4.1–4.3` | The shared project SoI basis and the local architectural subject's contribution to it. |
| `A.1.STM:4.4` | A missing dependency when that basis is already sufficient. |
| `C.22.2` | Problem-side recovery. |
| `C.30`, `C.30.AD`, and `C.30.ASV` | Grounded architecture, architecture-description adequacy, and structural-view adequacy. |
| `C.33` and `C.34` | Which connections someone could recover from a record or still rely on after a change. |
| `C.35` | Recover the kind of a generated or discovered result and assess its adequacy for the next architecture use inside the flow. |
| `C.32` | Candidate architecture synthesis. |
| `C.32.HCS`, `C.32.ACS`, and `C.32.ACE` | Characteristic starter heads, project criteria rows, and eval programs. |
| `C.25` | Q-bundles. |
| `C.31` family patterns | Modularity, reusable structure, and scale preference. |
| `C.29` | Unresolved mathematical representation choice, transfer or reliance. |
| `E.17` | A source-backed publication face and source return. |
| `E.24.PUB` | The publication occurrence and audience availability. |


**Uses:**

| Pattern | Contribution |
| --- | --- |
| `A.22.CGUS` | The P2S unfolding-structure block when problem pressure, structure uncertainty, candidate synthesis, decision linkage, work linkage, and actual-structure feedback must remain inspectable as one constraint-governed unfolding structure. |
| `E.18.3`, `C.30.TFS-REL`, `E.18`, and `A.3.4` | When architecture pressure concerns transformation-flow or bounded change. |
| `C.30.ILC`, `C.32.MLAO`, and `B.2` family patterns | When a conflict between demands on a part and a whole, between control functions or between other uses changes which candidates to consider. Use the B.2 family for questions of emergence or recognition of a new whole. |
| [C.32.CONWAY](https://fpf.tools/C.32.CONWAY:4.1.1) | Which designs could the organization overlook? What would still have to be built, tested or released together? Use the correspondence frame to develop alternatives and [§4.2](https://fpf.tools/C.32.CONWAY:4.2) for a claim about an exact pair. |
| `C.32.FAIL` | When a recognizable architecture-synthesis failure becomes a repair action. |


**Patterns for the next questions:**

| Pattern | Contribution |
| --- | --- |
| `A.19.CPM`, `A.19.SelectorMechanism`, `C.18`, `C.19`, `G.5`, and `C.11` | Comparison, selection, archive, front, pool policy, selected-set result declaration, and local choice. |
| `C.32.PAD`, `C.32.ADR`, and `C.32.ADA` | Project architecture decision, ADR-like projection, and decision adequacy. |
| `C.30.AD` | Architecture descriptions. |
| `A.6.3.NAR` | Architecture-mediated narrative renderings. |
| `E.17` | Source-backed publication faces and source return. |
| `E.24.PUB` | Publication occurrences and audience availability. |
| `A.3.1` and `A.3.2` | Method identity and `MethodDescription` membership, respectively. |
| `A.15`, `A.15.1`, `A.15.2`, and `A.15.5` | Method-work alignment, performed work, work plan, and readiness. |
| `A.3.4` | Each actual bounded change. |
| The pattern for the predicate, or `A.6.RCD` | Work-to-change claims and blockers. |
| `A.15.PROD` | Separate local production-work, entity-identity-inception, and production-completion claims. |
| `C.16`, `C.25`, `C.29`, `C.32.ACE`, `E.23`, `G.11`, and `E.18` | Measurement, Q-bundle, mathematical lens, eval, improvement, currentness refresh, and transformation-flow slice-local refresh. |


**Boundary:** Use C.32.P2S for the connected project-local architecturing transformation flow from architecture-relevant pressure to subject-side actual structures recovered under `A.22` from obtaining facts, and then to feedback.

`C.33`, `C.34`, and `C.35` deepen the structural-information slot group already present in P2S; they do not move the whole connected flow out of P2S.

C.32.P2S does not define or test architecture claims, architecture descriptions, structural views, candidate palettes, comparison, selected-set result declarations, decisions, ADR-like publications, publication forms, publication-use claims, methods, Work, measurement, eval, evidence, assurance, gate, release, improvement, currentness refresh, or formal structural-information theory.

