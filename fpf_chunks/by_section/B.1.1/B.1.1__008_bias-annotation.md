---
chunk_kind: "child"
pattern_id: "B.1.1"
pattern_title: "Dependency Structure and Relation Grounding"
section_id: "B.1.1:6"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.1/B.1.1__008_bias-annotation.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "B.1.1 — Dependency Structure and Relation Grounding"
  - "B.1.1:6 — Bias-Annotation"
line_start: 44244
line_end: 44252
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.22"
  - "B.1"
  - "B.1.4"
  - "B.3.5"
  - "C.13"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.AD.BA"
keywords:
---

### B.1.1:6 - Bias-Annotation

| Bias risk | Failure | Mitigation |
| --- | --- | --- |
| Graph as ontology | A graph node or edge is treated as the represented object or relation. | Recover the dependency structure and the relations, then use the patterns that define or test them before graph expression. |
| One-edge-fits-all | `depends on` hides several contributions. | Separate them under §4.3. Could one disappear while another remains? |
| External influence as parthood | Supply, measurement, teaching, source use or control is drawn as a component. | Establish what crosses the boundary and test parthood separately. |
| Design-description and run-occurrence collapse | A planned dependency graph is treated as evidence of performed work. | Separate design description, work occurrence, and evidence relations. |

