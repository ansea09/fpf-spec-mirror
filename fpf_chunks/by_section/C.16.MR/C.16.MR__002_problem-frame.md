---
chunk_kind: "child"
pattern_id: "C.16.MR"
pattern_title: "Construct a Measurement Relation"
section_id: "C.16.MR:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.MR/C.16.MR__002_problem-frame.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.16.MR — Construct a Measurement Relation"
  - "C.16.MR:1 — Problem frame"
line_start: 66456
line_end: 66467
dependencies:
  - "A.3.3"
  - "B.5.FM"
  - "B.5.MPC.R"
  - "B.5.RC"
  - "C.11.DUA"
  - "C.16"
  - "C.26"
  - "C.26.1"
  - "C.29.2"
keywords:
---

### C.16.MR:1 - Problem frame

Use this pattern when you have an indication or a proposed measurement procedure, but the relation between that indication and the property you want to determine is missing or unsuitable. A connected voltmeter can change the voltage. A test response can depend on both capability and the assistance offered. A counter can report the remainder after a wrap rather than the total number of events.

**First useful move.** Follow an indication back through the procedure that produced it. For a proposed procedure, start with a possible value of the property. Follow what the equipment or assessor would do, deriving the response at each step as far as the available laws or observations allow (§4.2). Name the sought property and conditions. Which interaction or transformation relates the property to the indication? Express that relation, even if it gives equality under these conditions. Try keeping the indication fixed and changing an unknown feature of the arrangement. Could the value you want then be different (§5.1)?

The Method constructs a measurement relation: how sought values, the measuring arrangement and relevant influences produce an indication, or how those contributions jointly constrain the sought value. The relation may use laws, an applicable calibration, an empirical response model or their combination. It can be used to plan a measurement or interpret an obtained indication.

The worked constructions concern quantities and event counts; they require elementary algebra and, in the assessment case, conditional probabilities. Subject Methods supply the physical laws, instrument response, assessment meaning or computational operations. C.16 supplies the Characteristic, Scale and performed-measurement account. This construction can return a conditional relation before any measurement is performed.

If the available relation settles the question under the current procedure and conditions, use it. If you need to know what the indication can resolve, use C.16.IR. If the measurement disagrees with a prediction or cannot answer the question, compare possible repairs to the models and arrangements (C.16.RM).

