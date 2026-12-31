---
chunk_kind: "child"
pattern_id: "C.32.ADR"
pattern_title: "Architecture Decision Record Projection"
section_id: "C.32.ADR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ADR/C.32.ADR__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.ADR — Architecture Decision Record Projection"
  - "C.32.ADR:5 — Archetypal Grounding"
line_start: 93456
line_end: 93465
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

**Checking a certification rationale.** A record can cite the approved design and still leave a certifier unable to tell which design was installed. Where that distinction matters, trace the cited evidence to the configuration actually examined and check whether it covers the installation in question. Keep the grounds for evidence validity and the confirmation path accessible. Use `A.10` for recovery or replay of the support and `B.3` for assurance.

**Example of recording a prescribed method.** Under its project charter the review board adopts an evidence handover procedure for all final reviews in the release. The record cites the decision and the Method description. It explains how the procedure keeps each finding linked to the evidence the next reviewer will need. A team proposing a different procedure takes it to the board for approval. To report what a reviewer actually did, recover the review Work and its result.

