---
chunk_kind: "child"
pattern_id: "E.17.1"
pattern_title: "Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
section_id: "E.17.1:17"
section_title: "Edition and Migration Notes"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.1/E.17.1__018_edition-and-migration-notes.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "E.17.1 — Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
  - "E.17.1:17 — Edition and Migration Notes"
line_start: 133090
line_end: 133112
dependencies:
  - "A.16.0"
  - "A.22"
  - "A.6.2-A.6.4"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.7"
  - "C.13"
  - "C.2.1"
  - "C.2.2a"
  - "C.29"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
  - "E.7"
  - "F.9"
  - "F.9.1"
keywords:
---

### E.17.1:17 - Edition and Migration Notes

#### E.17.1:17.1 - Rename vs semantic change

Renaming an external alias can leave L unchanged. Changing a family designator in `G_L`, the effective scheme or the collection changes L. Issue the revised declaration under the applicable edition rule when membership, concerns, admissibility or member meanings change.

#### E.17.1:17.2 - Migration from local `Sigma` lists

For a legacy `MultiViewDescribing` list, migrate the groupings worth reusing:

1. Start with the recurring references in the lists. Compare their coverage rules, the questions the authors intended them to serve and, where available, the questions and grounds in earlier uses. Which viewpoints were selected together, which did the work require and why? Trace exceptions back to the conditions that made a different choice possible or necessary.
2. To constitute a family, establish every member’s admitted viewpoint edition, their collection and the catalogue declaration.
3. On import resolve the referenced editions you need. Name any omitted positions in a partial import. Keep earlier references resolvable and preserve exceptions and selection grounds.

This sequence preserves provenance and avoids pretending that the reusable family had always existed.

#### E.17.1:17.3 - Migration from publication-face/form-bound naming

If a legacy practice uses one label interchangeably for a viewpoint family, a viewpoint, a report section, and a publication face, distinguish those uses of the label during migration. The ordinary family designator remains at the declaration layer. `U.ViewpointRef` values resolve P while any reader-facing viewpoint token is only P's designator. Publication-face names remain publication-layer vocabulary.

#### E.17.1:17.4 - Boundary to annex growth

Annex references are useful, but a declaration should not become a thin shell hiding all of its meaning elsewhere. The core declaration must state enough about its members and their organization as a family to stand on its own. Annexes deepen reuse, but they do not replace the declaration's primary claims.
