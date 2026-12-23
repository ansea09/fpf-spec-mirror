---
chunk_kind: "child"
pattern_id: "C.32.ADR"
pattern_title: "Architecture Decision Record Projection"
section_id: "C.32.ADR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ADR/C.32.ADR__006_archetypal-grounding.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "C.32.ADR — Architecture Decision Record Projection"
  - "C.32.ADR:5 — Archetypal Grounding"
line_start: 86459
line_end: 86468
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

### C.32.ADR:5 - Archetypal Grounding

**Example of recording a choice left to developers.** A team adopts event delivery. The decision fixes how consumers recognize the same event across consumers and retries. Developers choose the local storage layout. To assess another layout, they need to recover which identifier survives a retry, where the rule applies and any exceptions. They can then check whether a change to storage could make a repeated delivery look like a new event. A separately commissioned notice of adoption can be complete once it identifies the effective decision and its scope.

**Manufacturing trade-study record.** A fixture decision is published as a trade-study memo. It names the variants, the products that can share a base and the accepted setup time. The architect asks designers to check location accuracy and tool access together. The decision leaves adapter design to them (C.32.PAD §5). Preserve that freedom in the memo, along with the evidence and the condition for reopening the choice.

**Certification rationale.** A regulated product records a safety-architecture decision in a certification rationale. The record carries the decision outcome, rationale, evidence refs, architecture-description refs, and confirmation path, while evidence validity retains its direct grounds and assurance uses `B.3`. Use `A.10` when the source-to-use account needs recovery or replay.

**Example of recording a prescribed method.** Under its project charter the review board adopts an evidence handover procedure for all final reviews in the release. The record cites the decision and the Method description. It explains how the procedure keeps each finding linked to the evidence the next reviewer will need. A team proposing a different procedure takes it to the board for approval. To report what a reviewer actually did, recover the review Work and its result.

