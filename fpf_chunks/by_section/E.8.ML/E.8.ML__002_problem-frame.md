---
chunk_kind: "child"
pattern_id: "E.8.ML"
pattern_title: "Construct a Pattern Language for Connected Methods"
section_id: "E.8.ML:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/E.8.ML/E.8.ML__002_problem-frame.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "E.8.ML — Construct a Pattern Language for Connected Methods"
  - "E.8.ML:1 — Problem frame"
line_start: 122354
line_end: 122363
dependencies:
  - "A.3.2.DE"
  - "B.1.5"
  - "C.39.MC"
  - "E.11.PFP"
  - "E.4.CM"
  - "E.8"
  - "F.0.2.MA"
  - "F.0.2.RC"
keywords:
---

### E.8.ML:1 - Problem frame

**Use this when.** The Method-related content has been recovered and allocated, but a linear description leaves recurring users without a way to start from their own problem, reach a neighboring decision or return to a source when they need to. You must decide which patterns and relations will make that content usable as a language.

The working reader is a Method engineer or domain-framework author. Start with a user's question, such as “May I reuse this review after the source changed?”, and name the first useful result. Work back from that result to what the user needs to obtain or choose at each step. Match those needs to the available contributions and try a direct account, then a cooperating set where necessary (§4.1). If a shorter account could make readers dependent on another text, [find what must remain available together](https://fpf.tools/E.8.ML:4.3.1).

The first useful result is a brief account of how to organize the language. State the problem that brings the user to the language, each needed contribution and what it concerns, the relation between contributions that matters for this use, and where to stop or return.

One direct MethodDescription can be the correct answer. For a mathematical method, first try [expressing the reasoning in the language of the work](https://fpf.tools/C.47). Use A.3.2.DE without a language when it already serves the use. Use E.11.PFP alone when only public arrangement or navigation is missing.

