---
chunk_kind: "child"
pattern_id: "B.2.5"
pattern_title: "Supervisor-Subholon Feedback Relation"
section_id: "B.2.5:7"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.5/B.2.5__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.2.5 — Supervisor-Subholon Feedback Relation"
  - "B.2.5:7 — Common Anti-Patterns and How to Avoid Them"
line_start: 51381
line_end: 51392
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15.1"
  - "A.2.1"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.3.4"
  - "A.6.M"
  - "A.6.RCD"
  - "B.1"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30.LCA"
  - "E.10"
  - "F.19"
  - "G.6"
keywords:
---

### B.2.5:7 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
| --- | --- | --- |
| Unspecified supervision | The team is said to have received feedback. | Name the supervisor, the observed holon, the medium and the coupled return. Check their scope under §4. |
| Functional layer as component | A diagram places planning above tracking and the groupings are taken to be two physical parts of the installation. | Identify the responsibilities actually assigned or those proposed by the designer. Establish which devices perform them; one device can perform both. A grouping made for the analysis has its own stated purpose. Use `C.30.LCA` for the structural view. |
| Perfect communication | State access is assumed instant, complete, or lossless. | Check the limits of the medium or publication. Could the same information arrive too late to choose a response? For design, group situations by what the supervisor could still tell in time (§4.4). Use `C.27`, `A.3.3` or the evidence-use patterns for timing and information claims. |
| Episteme acts | A claim-bearing episteme is assigned sensing, judging, planning, or adaptation that a system performs. | Name the acting System and distinguish it from the episteme it uses. If the account asserts a dated Work, recover the acting System through A.13 and let A.15.1 independently admit that Work. Add F.6 only when the account consumes precise assignment-bound attribution through the obtaining A.13 assignment; F.6 identifies neither assignment nor performer; missing or failed attribution alone leaves independently admitted Work intact. If the same finding invalidates an A.13 or A.15.1 premise used for admission, recheck that premise and the conclusions that depend on it. A short sentence may omit an unused assignment identifier. Name the Method or review practice structuring the Work when relevant, and any publication or source-use relation. This Work rule does not make assignment or system-role classification a condition of the feedback claim itself. |
| Relation certifies safety | The feedback relation is treated as evidence, assurance, gate, or safety result. | Keep the relation and use the pattern for the stronger claim. |

A signed as-built diagram may be evidence of a particular connection. An operator following a displayed diagram, or a controller interpreting an executable configuration, may use that representation in actual control. For the actual exchange use :4.1 with the applicable edition of the rule. To attribute a change to supervision, check how the returned influence could have produced it and what else might account for it (C.28). For example, to report a speed reduction, compare the measured speeds across the command interval. To attribute the reduction to the supervisor when a local limiter could have produced it, inspect the drive’s source selection and the response to the command it accepted.

