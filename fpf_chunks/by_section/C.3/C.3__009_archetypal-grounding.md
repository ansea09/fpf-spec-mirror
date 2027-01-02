---
chunk_kind: "child"
pattern_id: "C.3"
pattern_title: "Kinds, Intent and Extent, and Typed Reasoning"
section_id: "C.3:7"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3/C.3__009_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.3 — Kinds, Intent and Extent, and Typed Reasoning"
  - "C.3:7 — Archetypal Grounding"
line_start: 63206
line_end: 63222
dependencies:
  - "A.1"
  - "A.11"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.6.0"
  - "A.7.1"
  - "A.8"
  - "B.3.5"
  - "C.2.1"
  - "C.29"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.5"
  - "C.3.A"
  - "E.24.UK"
  - "F.18"
  - "F.8"
  - "F.9"
keywords:
  - "KindSignature"
  - "SubkindOf preorder"
  - "admissibility"
  - "admitted U.Kind individual"
  - "distinct-kind KindBridge"
  - "membership distinction"
  - "optional extension"
  - "true/false/unknown judgment"
---

### C.3:7 - Archetypal Grounding

**What does a furniture catalogue count?** Under a definition of a stool as a seat designed for one person, with neither back nor arms, each stool is a seat. Ten distinct stools in stock, all listed under one heading, count as ten seats and represent one catalogue category. The same ten stools might belong to several models. To repair the stool by the door we must identify that item ([§5](https://fpf.tools/C.3:5)).

A buyer may need different fittings for two catalogue stools and the same fitting for a stool and a chair. What can the buyer learn about the mount before ordering?

To order fittings for **all** compatible seats, the buyer needs a way to find compatible chairs too. If the supplier recorded the mount on every seat, ask for a selection by mount. If the supplier only examined stools, who can check the other seats? For one replacement, finding a single suitable fitting may already settle the order. Return to the actual item and use before judging membership (§4, C.3.2 §7).

| Situation | C.3 typed-reasoning move | Boundary |
| --- | --- | --- |
| An operating report counts a pump if it circulated coolant through the exchanger during the interval. | The meter established that flow during the interval. It required a pump, and only pump #14 could have driven it. This qualifies #14 for the report (§0). | The pump and its cooling, flow, and measured-state facts remain under direct physical and measurement governors. |
| A maintenance episteme is classified by its instruction content while PDF and HTML forms circulate. | Judge the exact episteme against the local kind criterion. | Changing only publication form or carrier leaves this content-based judgment unchanged. |
| A temperature value is classified into an interval. | Keep the value under its unit and measurement interpretation and judge the value directly. | Do not fabricate a value-shaped entity merely to classify it. |
| A schema labels a row `Customer`. | Treat the label as a cue to recover the candidate and criterion. | Schema spelling alone yields neither `true` nor a public U-kind. |
| For an admissible pump a flow reading is missing for a criterion that requires both operation and adequate flow. | If the pump was off, return `false`. If it was running and the available facts leave its flow undecided, return `unknown`. | A guard can decline either result. Record the classification separately. |
| A log row is labelled `inspection work`. | First identify any exact dated `W : U.Work` under `A.15.1`; only then can W be a candidate for a local kind. | The row, plan, or label is not W, and `U.Work` never occupies W's individual position. |

