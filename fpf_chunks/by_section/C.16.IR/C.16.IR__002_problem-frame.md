---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:1 — Problem frame"
line_start: 67743
line_end: 67754
dependencies:
  - "A.3.3.PI"
  - "B.5.MPC.R"
  - "C.11.DUA"
  - "C.16"
  - "C.16.MR"
  - "C.29.1"
  - "C.29.2"
keywords:
---

### C.16.IR:1 - Problem frame

Use this pattern when an available measurement relation leaves open what you can infer from an indication, a report or the absence of a report. A loaded voltmeter reading can fit several source voltages. A saturated sensor can establish that a quantity exceeds one threshold while leaving a higher threshold unresolved. A stored counter remainder can correspond to several event counts.

**First useful move.** Start with the evidence available when you need the answer. If you have only a summary or no report, which observations, omissions and delivery outcomes could explain that (§4.2)? Work back through the procedure to a value of the property that fits the evidence. Try changing the value enough to affect the requested answer. Could an unknown offset, the response of the instrument or a change during the measurement still leave you the same evidence? Test both cases against the measurement model and what you know about the subject and procedure. If you are checking a limit, keep possible violations in the comparison. On what independent grounds could you exclude either case (§§4.1, 5.4)?

The Method determines what the indication resolves under the available relation, domain and uncertainty assumptions. Its result can be a value, a compatible range, a settled comparison, two remaining alternatives or an incompatibility among the premises. C.16 supplies the subject, Characteristic, Scale, performed measurement and result meanings. C.16.MR constructs a missing measurement relation.

The examples require elementary equations, inequalities and integer remainders. More difficult relations can require subject-specific inverse methods, probability models or validated numerical computation.

Apply an already suitable conversion or analysis function directly when it supplies the answer with adequate uncertainty. Use this construction when ambiguity, omitted influences or the meaning of a computed range can change that answer.

