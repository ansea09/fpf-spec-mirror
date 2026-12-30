---
chunk_kind: "child"
pattern_id: "G.3"
pattern_title: "CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
section_id: "G.3:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/G.3/G.3__003_problem.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "G.3 — CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
  - "G.3:2 — Problem"
line_start: 156156
line_end: 156167
dependencies:
  - "A.10"
  - "A.15.2"
  - "A.15.3"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CHR"
  - "B.3"
  - "B.3.4"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "E.10"
  - "E.5.1"
  - "E.5.3"
  - "F.0.1"
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.Core"
keywords:
  - "CHR Pack@CG-Frame"
  - "CHR authoring"
  - "CSLC lawfulness"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "characteristics"
  - "coordinates"
  - "edition pins"
  - "levels"
  - "scales"
  - "typed measurement"
  - "Φ/CL policy pins"
---

### G.3:2 - Problem

Numbers alone do not tell a downstream user which measurements and operations are admissible. Common failures include:

* **Meaning leaks** when the same token is reused after its referent or sense, bearer, scope, applicable validity window, evidence basis, or intended use has changed.
* **Illicit arithmetic** (e.g., reading a difference of mean category codes as an amount of improvement, adding numbers in different units without conversion, reversing the direction of preference unnoticed).
* **Hidden normalizations** that silently change scale type, polarity, or admissible transforms.
* **Unreproducible comparisons** (missing edition pins for methods/distances/policies; unclear reference plane).
* **Unscoped reuse** (the characteristic or scale lacks an exact edition, bearer, scope and any required temporal qualification, reference plane, evidence basis, or intended downstream use; any relation needed for reuse is left unstated).
* **Un-auditable aggregation** (no explicit legality surface and guard surface; no proof hooks; unclear governing definition for the Γ‑fold).
* **Refresh chaos** (changes in names/editions/policies do not map to typed RSCR causes).

