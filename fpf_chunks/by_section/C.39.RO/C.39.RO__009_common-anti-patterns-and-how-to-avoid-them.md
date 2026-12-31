---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 101527
line_end: 101537
dependencies:
  - "A.3.1"
  - "A.3.2"
  - "B.5.QD"
  - "B.5.RC"
  - "B.5.RR"
  - "B.5.TU"
  - "C.39"
  - "C.40"
keywords:
---

### C.39.RO:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Consequence | Repair |
| --- | --- | --- |
| Copy the successful constants | A later input receives the earlier case's answer. | Recover how the constants were chosen. Apply the rule where it still holds. If you cannot recover a suitable rule, start with the property the result must have or what the next operation needs. Work back to the values that would suffice and check which you can use (§§4.2–4.3). |
| Turn every fixed fact into a parameter | A premise needed by the operation disappears. | State the proposed variation and retain or replace the conditions that support it. |
| Hide a missing operation behind a name | The next practitioner can request a result but cannot obtain it. | If the step worked elsewhere, trace how it produced the result there (§4.1). If a step is missing, compare what you can supply with what the next operation needs. Try adapting a step that supplies part of it (§§4.2–4.3, C.39.INV §4.1). |
| Compose matching labels | The next operation needs a different input. For example, the display shows the setting and the operator needs the actual flow. | Trace what the first step actually supplies and what the next needs. If these can differ, establish the missing relation or obtain the needed input independently (§§4.2, 4.5). |
| Extend a physical action from one successful run | The result may depend on the original apparatus or operating conditions. | Trace the prediction to its physical premises. Check which still hold and how to obtain the missing evidence, or limit the claim (§§4.4–4.5). |
| Discard a failure witness | The practitioner repeats a search that the result already rules out. | Use the obstruction to change the attainable result, permitted operation or next question. |

