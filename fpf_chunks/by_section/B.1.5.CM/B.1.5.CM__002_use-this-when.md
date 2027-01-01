---
chunk_kind: "child"
pattern_id: "B.1.5.CM"
pattern_title: "Construct and Qualify a Composite Method"
section_id: "B.1.5.CM:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.CM/B.1.5.CM__002_use-this-when.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.5.CM — Construct and Qualify a Composite Method"
  - "B.1.5.CM:0 — Use This When"
line_start: 49274
line_end: 49295
dependencies:
  - "A.3.1"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.32.MWA.PP"
keywords:
---

### B.1.5.CM:0 - Use This When

Use this pattern when someone needs a reusable way to achieve a result or maintain a condition through several contributions, or when a decision depends on a proposed Method's constitution. The designer may have a working problem and no list of constituent Methods yet.

Begin with what the recipient must be able to do or rely on, the circumstances covered and the choices entrusted to the designer. If an arrangement is already proposed, recover its semantics and the relations that carry its contributions. If construction is commissioned, use §4.1 to choose those contributions and organize them into a candidate.

A design comparison can finish with a prospective account. To conclude that the parts form one Method, identify the whole and the participant Methods and establish the relations that carry their contributions. A separately commissioned realization or trial remains due on its agreed terms.

Use a proposal from C.32.MWA.PP or equivalent content directly. A coherent description, selected architecture, WorkPlan, tool implementation or successful first trial alone leaves the Method’s identity open.

#### B.1.5.CM:0.1 - Working Distinctions

| Name used here | Meaning |
| --- | --- |
| proposed Method whole | A claim that several contributions form one reusable Method for a stated use. It may be no more than a candidate account. |
| whole semantics | What the combination is to achieve or sustain and when, how the operations work together and what they have to maintain at each step, applicability, participants, permitted variation, bounds, and reidentification rule. |
| participant status | Whether each named participant is an identified Method, candidate account, other kind, or unresolved subject. |
| obtaining composition result | A result about an identified whole and identified participant Methods whose required `B.1.5` relations are independently shown to obtain for the bounded claim. |
| prospective candidate account | An episteme proposing a possible reusable whole while identity or relation conditions remain unresolved. |
| relation set | Named proposed or obtaining composition, order, result-use, allocation, support, authority, or other relations. Their truth statuses remain explicit. |
| realization/test WorkPlan | A plan for later Work that could implement the proposal and return observations. It is not performed Work and does not by itself establish that the Method exists. |

