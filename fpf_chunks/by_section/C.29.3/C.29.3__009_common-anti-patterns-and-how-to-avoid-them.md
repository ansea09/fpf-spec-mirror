---
chunk_kind: "child"
pattern_id: "C.29.3"
pattern_title: "Computational Realization"
section_id: "C.29.3:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.3/C.29.3__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.29.3 — Computational Realization"
  - "C.29.3:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 81481
line_end: 81491
dependencies:
  - "A.3.3"
  - "A.6.1"
  - "B.5.MPC"
  - "C.16"
  - "C.29.2"
keywords:
---

### C.29.3:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Why it fails here | Repair |
| --- | --- | --- |
| Send an unrepresentable answer | A signed field wraps or rejects a value that is valid in the calculation. | Change the encoding or realization, or check whether a narrower input range would still cover the task (§4.2). |
| Split a command without recovering composition | Two absolute targets do not add like relative increments. | Explain the state and rule connecting the completed commands. |
| Read the carrier by its familiar scale | The circuit's physical average uses a different decoding from its inputs. | Derive and use the receiving scale. |
| Infer current use from outstanding claims | Some claims may be reserved or awaiting release. | Trace the intermediate states at the same instant. If each unit in use has a distinct outstanding claim, the claim count bounds use from above. For an exact answer count usage directly or account for every claim and how it relates to use (§§4.4, 5.3). |
| Treat one successful run as every required run | An untested endpoint or interleaving can change the result. | Supply the argument or evidence that covers the declared use. |
| Require a trial just to justify an already adequate conditional design | Its stated conditions already support that conclusion. | Return the conditional result. Complete any separately required trial. Weigh optional testing against its contribution and cost (C.11.DUA §4.2). |

