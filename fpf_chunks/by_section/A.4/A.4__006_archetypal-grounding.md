---
chunk_kind: "child"
pattern_id: "A.4"
pattern_title: "Compare a System's Intended Design with Its Operating Conditions"
section_id: "A.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.4/A.4__006_archetypal-grounding.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "A.4 — Compare a System's Intended Design with Its Operating Conditions"
  - "A.4:5 — Archetypal Grounding"
line_start: 15106
line_end: 15141
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.3.4"
  - "B.4"
  - "C.2.1"
  - "C.27"
keywords:
  - "comparison criterion"
  - "conformance"
  - "design account"
  - "discrepancy"
  - "missing basis"
  - "operating facts"
---

### A.4:5 - Archetypal Grounding

#### A.4:5.1 - One continuing pump, two selected design accounts

In this constructed case, `Pump37` operates under condition set C. A justified domain comparison uses exact flow values in L/min under those matched conditions. The available observation is 105. Account D1 requires at least 100; account D2 requires at least 110.

| Selected basis | Comparison | Bounded result |
|---|---|---|
| D1, C, minimum 100 L/min | 105 ≥ 100 | This flow requirement is met. |
| D2, C, minimum 110 L/min | 105 < 110 | Flow misses this requirement by 5 L/min. |
| D2 under C, observation under C′, with no justified translation | The comparison premise is missing. | Unresolved comparison, not a failed pump or a false design. |

Selecting D2 changes the comparison basis; it does not physically change Pump37. Editing D1 into D2 changes the account's claim content. Its historical edition relation, if claimed, must independently obtain. The discrepancy against D2 may justify a later response question, but supplies neither change authority nor a requirement to revise the design.

#### A.4:5.2 - Distinguish the actual event and its next use

| Working situation | Correct exit |
|---|---|
| A pump circulates coolant while its CAD account is edited. | Compare the observed circulation of the continuing pump with the selected design claim. Check whether the edit changes that claim, its expression or both. If the question attributes the circulation to dated Work, establish that occurrence, its performer and its relation to the circulation. |
| An author cites an unchanged theorem. | Use the direct episteme-use rule for the citation; the cited theorem remains unchanged. |
| An unused pump weathers. | A.3.4 can qualify the actual material change without invented Work. If later design conformance matters, compare the resulting condition with the selected criterion. |
| A sensor measurement produces a new observation record. | Use the observation as warranted input to the comparison. Measurement and result do not by themselves establish target change. |
| A pump's internal control System performs maintenance. | A.12 distinguishes acting and changed participants. The System's identity rule can preserve the same pump; compare its relevant resulting facts if the intended use requires it. |

#### A.4:5.3 - Example of replacing two pump readings with one number

Suppose a pump must deliver at least 100 L/min at each of two scheduled checks. A meter measures both flows exactly. After the second check a recorder sends the pair to a reviewer, who has no other evidence of the flows. Could a replacement send just the mean?

At first, each flow can only be 90 or 110 L/min and every pair is possible. A mean of 100 L/min tells us that one reading was 90 and one was 110. Either check could have shown 110, but those two high readings cannot belong to the same run with this mean. We know the pump fell short even though we cannot say when. Means of 90 and 110 identify both readings. We can recover the lower of the two readings in every case, so we can still check any required minimum.

Now suppose the pump can also deliver 100 L/min and all nine pairs are possible. A mean of 100 could also come from two readings of 100. The lower of the two flows could be 90 or 100 L/min. For a required minimum of 105 we can still establish a discrepancy from this mean. For 100 we have lost both kinds of finding. The old pair (90, 110) established a discrepancy and (100, 100) established conformance.

**How much detail must the recorder keep?** For the original requirement, one bit can tell the reviewer whether both readings reached 100 L/min. If the next engineer may set any minimum, report the smaller reading. Two different minima must give different reports because setting the limit at the larger minimum separates the two answers.

**Back to your comparison.** Which changes of requirement must your record accommodate? When must the recipient be able to use it? Even a full report can arrive too late if a low reading at the first check calls for immediate action.

