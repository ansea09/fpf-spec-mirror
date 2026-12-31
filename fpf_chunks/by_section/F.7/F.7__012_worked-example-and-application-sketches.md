---
chunk_kind: "child"
pattern_id: "F.7"
pattern_title: "Display Source-Local Comparisons in a Concept-Set Table"
section_id: "F.7:11"
section_title: "Worked example and application sketches"
source_path: "FPF-Spec.md"
output_path: "by_section/F.7/F.7__012_worked-example-and-application-sketches.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "F.7 — Display Source-Local Comparisons in a Concept-Set Table"
  - "F.7:11 — Worked example and application sketches"
line_start: 148045
line_end: 148078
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

### F.7:11 - Worked example and application sketches

Section 11.1 supplies exact source bases for one contrast row. Sections 11.2–11.5 show further applications; complete their source-local claims, relations and evidence before treating them as finished tables.

#### F.7:11.1 - Actor wording across BPMN and PROV

| Comparison or use | Exact entries | Relation | Boundary | Basis | Conclusion |
| --- | --- | --- | --- | --- | --- |
| Choose a plain-language heading for a teaching paragraph | BPMN 2.0.2 §9.3.1 `Participant`: a Collaboration element representing a PartnerEntity, PartnerRole, or both. PROV-O, 30 April 2013, §3.1 `prov:Agent`: something responsible for an activity, an entity's existence, or another agent's activity. | None asserted; this is a contrast row. | BPMN's representation within a Collaboration and PROV's responsibility meaning remain distinct. | [BPMN 2.0.2 §9.3.1, p. 113](https://www.omg.org/spec/BPMN/2.0.2/PDF#page=143); [PROV-O §3.1](https://www.w3.org/TR/2013/REC-prov-o-20130430/#description-starting-point-terms); each term is interpreted within that cited source scheme. | Use **Parties in the comparison** as this paragraph's heading, then retain the two source-specific sentences. This explanatory heading asserts no common kind, identity or substitutability. |

#### F.7:11.2 - Runtime occurrence comparison

| Comparison or use | Exact entries | Relation | Boundary | Basis | Conclusion |
| --- | --- | --- | --- | --- | --- |
| Report selected PLC task runs as provenance activities | IEC task-execution claim; PROV Activity claim | A stated source-local semantic or representation relation, direction IEC → PROV, when established for those entries | PROV omits scan-cycle and scheduling semantics | F.9 or the direct representation pattern plus evidence | Report only the covered occurrence facts; do not infer that every PROV Activity is an IEC task run. |

For actual Work and its performer use A.15.1 and A.13. Add F.6 for attribution to an exact assignment. The table alone establishes none of these.

#### F.7:11.3 - Measured value and target

Return to the 180 ms mean in §9.2. Another agreement keeps the 200 ms limit and counts each timeout as 2,000 ms. In the same hour, n > 0 chargeable requests completed with that exact 180 ms mean and m timed out. These classes exhaust the chargeable requests without overlap. The agreement's mean is (180n + 2,000m)/(n + m) ms. It meets the limit exactly when n is at least 90m. With a rounded mean, take the range of completion means that could give the displayed value under the rounding rule. Multiply by n and add 2,000m ms. Compare this range with 200(n + m) ms, allowing for which endpoints are included. If both verdicts remain possible, seek more precise data. For n = 90 and m = 1, completion means of 179.9 and 180.1 ms both round to 180 ms to the nearest millisecond. The allowed total is 18,200 ms. The totals of 18,191 and 18,209 ms give opposite answers. A sample or composite indicator requires separate grounds for the agreed statistic and population.

| Comparison or use | Exact entries | Relation | Boundary | Basis | Conclusion |
| --- | --- | --- | --- | --- | --- |
| Does the service meet the limit this hour under the revised agreement? | Monitor mean over completions and counts by outcome | Add completed time and timeout charges over the same hour | Disjoint, exhaustive outcomes, same timing rules, exact completion mean 180 ms | The agreed arithmetic mean over all chargeable requests | For n > 0 completions with this exact mean and m timeouts charged at 2,000 ms each, the 200 ms limit holds iff n ≥ 90m. Check bounds if the mean is rounded. |

#### F.7:11.4 - Class inclusion and FCA order

A contrast row may show OWL class inclusion, FPF `U.SubkindOf`, and FCA concept order together. FCA orders formal concepts by inclusion of their extents, equivalently reverse inclusion of their intents, within a selected formal context ([Rudolph, Săcărea and Troancă, 2015, §2.1](https://iccl.inf.tu-dresden.de/w/images/a/aa/RST-IJCAI2015.pdf)). That order does not by itself establish an OWL class axiom or an FPF subkind fact. A positive correspondence requires an explicit interpretation and grounds for the chosen domain and membership criteria.

#### F.7:11.5 - *Role* trigger word

Use the permission-grouping meaning of **role** in [NISTIR 7316, glossary](https://nvlpubs.nist.gov/nistpubs/legacy/ir/nistir7316.pdf#page=54). Beside it, show the local claim that identifies a system-role kind whose members are Systems. Mark them **distinct subjects**. Use E.10.ROLE to recover other uses such as relation participation or signature position. Shared spelling alone gives no basis for assigning one `senseFamily`.

