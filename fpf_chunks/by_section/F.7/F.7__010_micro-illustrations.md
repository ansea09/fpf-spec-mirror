---
chunk_kind: "child"
pattern_id: "F.7"
pattern_title: "Display Source-Local Comparisons in a Concept-Set Table"
section_id: "F.7:9"
section_title: "Micro-illustrations"
source_path: "FPF-Spec.md"
output_path: "by_section/F.7/F.7__010_micro-illustrations.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.7 — Display Source-Local Comparisons in a Concept-Set Table"
  - "F.7:9 — Micro-illustrations"
line_start: 151046
line_end: 151078
dependencies:
  - "A.6.9"
  - "B.3"
  - "C.16"
  - "E.10.D1"
  - "F.0.1"
  - "F.1"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.9"
keywords:
  - "comparison surface"
  - "direction"
  - "evidence"
  - "exact local claim"
  - "loss"
  - "obtaining relation"
  - "optional SchemeSenseCell"
  - "receiving use"
---

### F.7:9 - Micro-illustrations

> The examples show table shapes. To use a row for a particular comparison, recover the source entries and give grounds for each relation you claim holds or fails.



#### F.7:9.1 - (a) Class-order comparison


| Comparison or use | Exact source-local entries | Obtaining relations | Loss and boundary | Basis | Conclusion |
| --- | --- | --- | --- | --- | --- |
| Explain two class-order notations | OWL 2 `SubClassOf`; FPF `U.SubkindOf` claim | An explicit representation or semantic relation, if established for the selected expressions | OWL profile semantics and FPF kind criteria may differ | C.3.1, C.29, A.6.3.RT, and cited sources | Use one didactic gloss only within the stated notation comparison; do not include FCA order by resemblance. |



#### F.7:9.2 - (b) Measurement comparison

Can the service owner use the monitoring report to accept this hour of service? Suppose the agreement limits the **mean response time over a nonempty set of all requests completed in that hour** to 200 ms. The monitor reports exactly 0.18 s as the mean over those same requests, with the same start and stop events. Converting the unit gives 180 ms, so this report supports acceptance on that condition. If 0.18 s is the median instead, the owner can report that at least half the completed requests took at most 180 ms. For a single request the median also gives the mean. With three requests, 180, 180 and 180 ms pass, while replacing the last duration by 300 ms raises the mean to 220 ms without changing the median. For acceptance, use the mean, a bound that settles the threshold, or the durations from which to calculate it.


| Comparison or use | Exact source-local entries | Obtaining relations | Loss and boundary | Basis | Conclusion |
| --- | --- | --- | --- | --- | --- |
| Does the hour meet its target? | Agreement and monitoring report | Compare the population, start and stop events, hour, statistic and treatment of timeouts. Convert seconds to milliseconds. | A median can conceal long waits. | The agreed mean on the same completed requests | An exact mean of 180 ms meets the 200 ms limit. For the three requests the same median allows both verdicts. |



#### F.7:9.3 - (c) Contrast: *process*


| Comparison or use | Exact source-local entries | Obtaining relations | Loss and boundary | Basis | Conclusion |
| --- | --- | --- | --- | --- | --- |
| Prevent homonym collapse | BPMN Process (flow elements describing how activities proceed); PROV time-bounded activity; thermodynamic trajectory | **None asserted by this row** | Process definition, occurrence and trajectory answer different questions | F.0.1, F.3, and direct source passages | Keep distinct. A later claim about their relation needs its own grounds. |

