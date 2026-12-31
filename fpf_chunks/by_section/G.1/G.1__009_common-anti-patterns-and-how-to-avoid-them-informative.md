---
chunk_kind: "child"
pattern_id: "G.1"
pattern_title: "Author a Reusable CG-Frame Generator and Selector Kit"
section_id: "G.1:8"
section_title: "Common Anti‑Patterns and How to Avoid Them (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.1/G.1__009_common-anti-patterns-and-how-to-avoid-them-informative.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "G.1 — Author a Reusable CG-Frame Generator and Selector Kit"
  - "G.1:8 — Common Anti‑Patterns and How to Avoid Them (informative)"
line_start: 156008
line_end: 156024
dependencies:
  - "A.10"
  - "A.15.2"
  - "A.15.3"
  - "A.19.CN"
  - "C.17"
  - "C.18"
  - "C.19"
  - "C.23"
  - "E.10"
  - "E.19"
  - "E.8"
  - "G.0"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.Core"
keywords:
  - "CGFrameLibraryId"
  - "CGKitId manifest"
  - "RSCR linkage surfaces"
  - "RefreshReadinessCardId"
  - "ShortlistId"
  - "SoTA_SetId"
  - "UTS/Name Cards"
  - "VariantPoolId"
  - "and set-result scaffold"
  - "edition pins"
  - "generator"
  - "generator chassis"
  - "selector"
  - "set-result outcome"
  - "set-return selection"
  - "shipping and refresh boundaries"
  - "six-card kit (M1-M6)"
---

### G.1:8 - Common Anti‑Patterns and How to Avoid Them (informative)

* **Anti‑pattern: “Shadow CN/CG spec inside the chassis.”**
  *Repair.* Cite the governing CN and CG specifications and refer to their definitions by the applicable edition pins.

* **Anti‑pattern: “Chassis hard‑codes a favourite algorithm.”**
  *Repair.* Keep M3 independent of the method. Add algorithm families only through Extensions with explicit governing patterns and edition pins.

* **Anti‑pattern: “Shortlist = one winner.”**
  *Repair.* Return the selected set even if it has one member. Choosing one among several selected candidates requires an explicit downstream decision rule.

* **Anti‑pattern: “Refresh plan described as prose triggers.”**
  *Repair.* Record the canonical `RSCRTriggerKindId` and payload pins. Use a local alias only as a label with its declared mapping.

* **Anti-pattern: “Packaging implies shipping governance.”**
  *Repair.* Use M5 as a library index and M6 to declare what is ready for refresh and how to trigger it. Ship only via `G.10`.

