---
chunk_kind: "child"
pattern_id: "F.11"
pattern_title: "Distinguish Method, MethodDescription, Work and Outputs"
section_id: "F.11:10"
section_title: "Anti-patterns & remedies"
source_path: "FPF-Spec.md"
output_path: "by_section/F.11/F.11__011_anti-patterns-remedies.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "F.11 — Distinguish Method, MethodDescription, Work and Outputs"
  - "F.11:10 — Anti-patterns & remedies"
line_start: 149056
line_end: 149072
dependencies:
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.2.1"
  - "A.3"
  - "A.3.1"
  - "A.3.2"
  - "B.1.5"
  - "C.2.1"
  - "E.10.D1"
  - "F.0.1"
  - "F.10"
  - "F.17"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.9"
  - "U.Method"
  - "U.MethodDescription"
  - "U.Work"
keywords:
  - "Method"
  - "MethodDescription"
  - "control or transformation output"
  - "dated Work"
  - "description use"
  - "enactment"
  - "performed-Work attribution"
---

### F.11:10 - Anti-patterns & remedies

| # | Anti-pattern | Symptom | Why harmful | Remedy |
| --- | --- | --- | --- | --- |
| **A1** | Design as occurrence | “The process achieved X” points to a diagram. | MethodDescription becomes Work. | Name the description and the actual Work separately. |
| **A2** | Approval as evidence | “Approved SOP, therefore target satisfied.” | A status about a description replaces outcome evidence. | Use observations of Work and the relevant evaluation relation. |
| **A3** | Work as record | `U.Work` is described as the record of an event. | Occurrence, episteme, and carrier collapse. | Keep Work actual; model report or record separately. |
| **A4** | Work = control output | A setpoint log is treated as the full execution. | Conditions, delays, and other Work facts disappear. | Name Work and its outputs separately. |
| **A5** | Universal Actuation | Every case receives an `Actuation` box or kind. | Domain-specific outputs are forced into a false umbrella. | Use the direct control or transformation pattern and actual output kind. |
| **A6** | Generic Bridge transfer | A Bridge is said to transfer facts between Method, description, Work, and output. | Different relation families collapse. | State MethodDescription membership, enactment, performed-Work, description-use, output, observation, or evidence claims under their own patterns. |
| **A7** | Source-word collapse | *Task*, *activity*, and *process* are interchanged by label. | Source-local claims vanish. | Recover exact meanings; use F.9 only for an actual semantic relation. |
| **A8** | Recipe as system role | A description is said to assign responsibility. | MethodDescription and system-role assignment collapse. | Use A.2 for the local system-role kind and A.2.1 for the assignment; F.4 only for a separately needed kind description and F.6 only for precise performed-Work attribution. A.3.2 governs the MethodDescription. |
| **A9** | `System-in-Role` shorthand | The acting participant is a mask-like pseudo-object. | System, kind, assignment, and Work attribution disappear. | Name those four claims separately where material. |
| **A10** | Retroactive description | A new description version is assumed to change past Work. | Historical occurrence claims become unstable. | Keep the edition used at the time identifiable. Correct an earlier account when new evidence warrants it. |
| **A11** | Signal-only compliance | Commands are treated as proof of outcome. | An intended effect is taken for an actual one. | Check what issuing the command itself settles. For a later effect establish what happened (§12, step 8). |
| **A12** | MethodDescription as kind | A description vocabulary is treated as a taxonomy of Methods. | Description and kindhood collapse. | Establish any kind claim through C.3 and A.3 and keep the description separate. |

