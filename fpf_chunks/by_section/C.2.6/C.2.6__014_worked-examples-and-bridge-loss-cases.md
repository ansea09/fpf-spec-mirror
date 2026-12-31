---
chunk_kind: "child"
pattern_id: "C.2.6"
pattern_title: "Sources, Evidence and Conditions for Using an Episteme"
section_id: "C.2.6:13"
section_title: "Worked Examples and Bridge-Loss Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.6/C.2.6__014_worked-examples-and-bridge-loss-cases.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.2.6 — Sources, Evidence and Conditions for Using an Episteme"
  - "C.2.6:13 — Worked Examples and Bridge-Loss Cases"
line_start: 61707
line_end: 61721
dependencies:
  - "A.10"
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.18"
  - "A.19"
  - "A.2.4"
  - "A.6.6"
  - "A.6.P"
  - "A.7"
  - "B.4.1"
  - "B.5.2.0"
  - "C.2.1"
  - "C.2.2a"
  - "C.2.7"
  - "C.2.LS"
  - "C.2.P"
  - "F.9"
  - "F.9.1"
keywords:
  - "bodily observation"
  - "changed use"
  - "document access"
  - "evidence use"
  - "model derivation"
  - "operator interaction"
  - "provenance"
---

### C.2.6:13 - Worked Examples and Bridge-Loss Cases

#### C.2.6:13.1 - Bodily observation and its written report
An operator first notices vibration through bodily sensation. A prose report describes that observation. A later analyst who has only the report can recover its assertions but cannot repeat the operator's sensation from the text. Distinguish the source cue from the analyst's episteme; identify which observation circumstances the intended comparison or check needs and whether the report preserves them. Apply F.9 when the use claims a semantic correspondence between local senses from different semantic contexts.

#### C.2.6:13.2 - Model-derived score used by an operator
A score was calculated from a model state and published in an alert. Recover the inputs and calculation to check its derivation. The operator’s procedure requires acknowledgement before the next diagnostic choice. The console can supply the means. To establish acknowledgement, check what the operator actually did.

#### C.2.6:13.3 - Provenance, evidence and interaction in one alert
An alert E asserts that Pump P's pressure is below 90 kPa. The software produced E from trace T. An operator has acknowledged E and selected a diagnostic check under the stated procedure. Inspection then shows that T was a measurement of Pump Q.

The derivation from T remains established. T establishes a measurement of Q. To support the claim about P, look for another source about P or trace the link between the two measurement points. Check the piping, valve settings and operating conditions at the time. Can the plant model or paired measurements under those conditions bound the pressure difference? A valve operated after the alert could change that relation. For example, if T establishes 82 kPa at Q and an independently warranted relation for that configuration and time puts P at most 5 kPa above Q, P was below 90 kPa. Without such grounds, T alone leaves the alert's pressure claim open. A commission to measure P directly still requires that measurement.

The acknowledgement and selected check remain facts about the operator's work. Whether to continue, suspend or change that check follows its rule and purpose; neither derivation nor acknowledgement settles the truth of the pressure claim. A report can publish all these statements together with their different grounds.

