---
chunk_kind: "child"
pattern_id: "E.17.0"
pattern_title: "Viewpoint and View Recognition for Multi-View Describing"
section_id: "E.17.0:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.0/E.17.0__002_problem-frame.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "E.17.0 — Viewpoint and View Recognition for Multi-View Describing"
  - "E.17.0:1 — Problem frame"
line_start: 114321
line_end: 114338
dependencies:
  - "A.22"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.6.5"
  - "C.13"
  - "C.2.1"
  - "C.29"
  - "E.10.D2"
  - "E.17"
  - "E.17.1"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
keywords:
---

### E.17.0:1 - Problem frame

Several accounts of one entity can serve different decisions. A viewpoint specifies which concerns and rules a description must satisfy for its intended use. For example, accounts of the same system can describe its function, safety, maintenance or allocation. Accounts of a method, structure or occurrence of work can likewise serve different concerns. One episteme may also be constructed from another by a query or projection, rendered in several forms, published several times, or compared with another view.

Those uses involve different objects and relations:

1. the EntityOfConcern of each episteme;
2. the episteme itself, identified under C.2.1;
3. a `U.Viewpoint` episteme carrying fixed concerns and conformance rules;
4. an obtaining `EpistemeViewpointConformanceRelation` occurrence;
5. dependent `U.View` membership of the same episteme individual;
6. an optional A.6.3 viewing relation recording how one episteme was constructed from another;
7. an optional viewpoint selected for one current describing use when it changes what that use reads or checks or may conclude;
8. exact correspondence relations and epistemes that assert or describe them;
9. publication occurrences, forms, carriers, and representations.

Use the list to choose the distinctions your task needs. Ordinary positive recognition needs items 1 through 5; a negative test stops without an obtaining conformance occurrence or `U.View` membership. Construction, selection, correspondence, and publication stay outside unless the receiving use calls for them.

