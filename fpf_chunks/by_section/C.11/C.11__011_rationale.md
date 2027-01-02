---
chunk_kind: "child"
pattern_id: "C.11"
pattern_title: "Decision Theory (Decsn-CAL)"
section_id: "C.11:10"
section_title: "Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11/C.11__011_rationale.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.11 — Decision Theory (Decsn-CAL)"
  - "C.11:10 — Rationale"
line_start: 65429
line_end: 65440
dependencies:
  - "A.10"
  - "A.13"
  - "A.18"
  - "A.19"
  - "A.6.5"
  - "A.6.P"
  - "C.11.CRC"
  - "C.11.DUA"
  - "C.17"
  - "C.18"
  - "C.19"
  - "C.24"
  - "C.26"
  - "C.38"
  - "C.39"
  - "C.40"
  - "C.9"
  - "E.10.LRN"
  - "G.5"
keywords:
  - "ChoiceResult"
  - "ChoiceRule"
  - "DecisionSubject"
  - "OptionSet"
  - "ValueOfComputation"
  - "ValueOfInformation"
  - "choose now"
  - "comparison basis"
  - "decision theory"
  - "non-shared comparison frame"
  - "probe again"
  - "probe-worthiness"
  - "question order"
  - "reject current set"
  - "reroute"
---

### C.11:10 - Rationale

A live option set and a live choice among that set are not the same question as generating options, governing a candidate pool, or sequencing execution. Keeping that distinction explicit is what makes the doctrine usable rather than ceremonial.

`DecisionSubject` covers a person, a technical system or an organized body for the particular decision. Use `A.13` when a claim about agency itself needs examination.

A comparison needs a rule the chooser can justify and apply. A rule may state conditions on acceptable results. To turn it into instructions, start with what the chooser can obtain in time. For each decision, identify an operation that supplies what the next one needs. Check whether the instructions finish in time, what they could return and which permitted choices must remain open. A test of a proposed answer alone may leave its construction unresolved ([C.47 §4.3](https://fpf.tools/C.47:4.3)). A relation among values may let us calculate in either direction. Inferring the effect of acting takes separate grounds (§4.3.2).

The receiving work can use the selected option, retained alternatives or next probe together with the grounds and limits of that choice.

At the same time, this pattern should not treat a full quantum-like or geometry-heavy package as settled merely because those neighboring lines exist.

