---
chunk_kind: "child"
pattern_id: "C.32.ADR"
pattern_title: "Architecture Decision Record Projection"
section_id: "C.32.ADR:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ADR/C.32.ADR__003_problem.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.ADR — Architecture Decision Record Projection"
  - "C.32.ADR:2 — Problem"
line_start: 93391
line_end: 93402
dependencies:
  - "A.10"
  - "A.15"
  - "A.21"
  - "B.3"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32.ADA"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.11.PUR"
  - "E.17"
  - "E.24.PUB"
  - "E.8"
keywords:
  - "ADR projection"
  - "ArchitectureDecisionDescription@Project"
  - "ArchitectureDecisionRecordProjection@Project"
  - "architecture decision record"
  - "consequences"
  - "method-use instruction"
  - "publication boundary"
  - "rationale"
  - "section function"
  - "supersession"
---

### C.32.ADR:2 - Problem

ADR practice is useful because it makes architectural decisions small enough to read and update. It is also easy to misuse. A record can become a substitute for the decision relation, a loose essay about architecture, a copied architecture description, or a method prescription with no recoverable target structure.

C.32.ADR treats ADR as a publication projection. The project decision relation belongs to `C.32.PAD`. The architecture description belongs to `C.30.AD` and related view patterns. The method description or pattern-use recommendation belongs to `A.15`, `E.8`, and `E.11.PUR` when those claims are live. The ADR-like record publishes a decision description for a declared reader and use.

For a principle framework, use C.32.ADR only in the exceptional case where the accepted framework-architecture answer is also a project architecture decision with the `ArchitectureDecisionRelation@Project` and `ArchitectureDecisionDescription@Project` required by this pattern. Its prior basis may then cite the accepted answer and the exact `E.9` DRR that records it. Apply the governing terms to establish whether the authorized selection also gave the answer effect or a further decision was required. `E.4.PFAD` profiles the framework-specific content. An ADR-like publication may project the question, selected answer, alternatives, rationale, consequences, status, links, and supersession conditions for declared readers. That projection remains separate from the answer, its acceptance, the DRR, framework realization, pattern quality, and publication adequacy. When the principle-framework answer is not a project architecture decision, publish the selected decision episteme or reader-specific projection through `E.24.PUB`, with `E.17` when its face/source-return conditions apply; do not use C.32.ADR.

Which questions must this publication answer for its readers? Start with one task a reader needs to perform. From the headings try to locate what the reader needs for that task, even if it is just the status and scope of a decision. Repeat for the other intended uses. Where a reader needs to check an implementation or reconsider the decision, follow the record through to the required evidence, conditions for revision and source of authority.

Engineering trade studies, safety-certification rationales, design review memos, BIM decision logs and method-governance records can each carry a proposal or an effective decision. Identify what the intended reader can review, authorize or act on and what gives the document that effect. Choose the sections that supply the grounds for that use.

