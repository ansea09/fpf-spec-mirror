---
chunk_kind: "child"
pattern_id: "B.1.1"
pattern_title: "Dependency Structure and Relation Grounding"
section_id: "B.1.1:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.1/B.1.1__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.1.1 — Dependency Structure and Relation Grounding"
  - "B.1.1:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 46901
line_end: 46910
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

### B.1.1:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
| --- | --- | --- |
| DependencyGraph as ontology | The graph is treated as the thing being built. | Check what the line stands for against the design or the assembly, or follow the work it depicts. Use §4.2 for the inference from the graph and §4.3 for the relation you find. |
| External supplier as part | Drawing a supplier inside the product is used to justify parthood. | Apply §4.3. To unpack contract wording use `A.6.C`. |
| Mapping as parthood | A model, dashboard or digital twin is counted as a part solely because it represents the asset. | Recover the representation, publication, architecture-description or evidence relation. Check any parthood claim separately (§4.3). |
| Order as component | A subsequent step is represented as a component of an earlier step. | Use the pattern that defines the order, method, description, or Work-occurrence claim. |
| Acyclicity as adequacy | The graph has no cycles, so the model is accepted. | Check whether the selected relation is grounded and whether graph checks answer the current concern. |

