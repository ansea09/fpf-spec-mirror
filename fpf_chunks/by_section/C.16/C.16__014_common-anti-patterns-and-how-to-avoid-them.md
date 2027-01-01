---
chunk_kind: "child"
pattern_id: "C.16"
pattern_title: "Measurement & Metrics Characterization (MM‑CHR)"
section_id: "C.16:11"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16/C.16__014_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.16 — Measurement & Metrics Characterization (MM‑CHR)"
  - "C.16:11 — Common Anti-Patterns and How to Avoid Them"
line_start: 66997
line_end: 67006
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.6.1"
  - "B.1.6"
  - "B.3"
  - "C.11"
  - "C.16.P"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "G.11"
  - "G.4"
  - "G.6"
keywords:
  - "C.2.1 result episteme"
  - "Characteristic"
  - "Level/Coordinate"
  - "Scale"
  - "Scale order"
  - "Unit"
  - "actual bindings"
  - "bounded later use"
  - "calibration"
  - "comparability"
  - "dated measurement work"
  - "indication-producing procedure"
  - "input/output quantities"
  - "measurand"
  - "measurement result"
  - "measurement subject"
  - "measurement-model construction"
  - "method"
  - "model"
  - "provenance"
  - "uncertainty"
---

### C.16:11 - Common Anti-Patterns and How to Avoid Them

- **Template as occurrence.** A reusable measurement specification, model, signature, or calibration procedure is treated as proof that work occurred. Ground dated work and actual bindings.
- **Generic result field.** A record has `result=...` without saying whether it is output, indication, measurement result, diagnosis, verdict, or decision. Trace the entry to the operation that produced it. What did that operation establish? Use §8 to name the result and find what else a later claim would need.
- **Evidence algebra.** Evidence locators are unioned as though idempotence or count determined uncertainty or warrant. Use measurement-model uncertainty propagation and A.10/B.3 reliance separately.
- **Scale drift.** A template id is reused as though changed Scale, model, unit, or calibration requirements preserved the same specification. Publish a successor and state the relation; do not mutate historical readings.
- **Arithmetic on ordinal.** Encoded levels are averaged or ratio-compared. Would the conclusion survive every recoding that preserves the order and ties? Try changing the origin or the gaps between adjacent codes. To use a result that depends on those choices, justify the extra structure under a separate model or scoring method and Scale (A.18).
- **Multi-Characteristic stuffing.** A vector combines independent attributions as one reading. Keep a profile of the readings (§5.5.1) and declare any later aggregation.
- **From a reading to acceptance.** Compare the result and its uncertainty with the applicable criterion. If the rule gives a passing result binding effect, establish that the rule covers this item and occasion and that the result passes by that rule. If an authorized party must also accept the item, establish that party’s decision before reporting acceptance.

