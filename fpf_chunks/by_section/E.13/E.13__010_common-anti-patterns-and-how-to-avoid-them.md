---
chunk_kind: "child"
pattern_id: "E.13"
pattern_title: "Pragmatic Utility and Proxy-to-Value Alignment"
section_id: "E.13:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/E.13/E.13__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.13 — Pragmatic Utility and Proxy-to-Value Alignment"
  - "E.13:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 132611
line_end: 132621
dependencies:
  - "A.10"
  - "A.21"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "E.12"
  - "E.14"
  - "E.19"
  - "E.2"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.8"
  - "E.9.DA"
keywords:
  - "Campbell"
  - "Goodhart"
  - "minimally viable value slice"
  - "pragmatic utility"
  - "proxy-to-value alignment"
  - "surrogation"
---

### E.13:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
| --- | --- | --- |
| Score as value | A higher score is reported as practical improvement. | Name intended value, proxy use, and value slice. |
| All-`5` targeting | A pattern or DRR is rewritten to make every coordinate defensible as `5`. | Use each judgement to locate what needs improvement. Check what the change would cost the other qualities you need to protect. |
| Source-count proof | More citations or source rows are treated as better decision quality. | Ask what changed in the substance of the decision. |
| Dashboard myopia | A visible dashboard metric improves while unmeasured harm rises. | Who depends on the work? Compare what happens to them with what the dashboard counts. Who might be turned away before counting starts, or bear a cost the figures leave out (§4.3)? What loss would call for action, what could reveal it and who could act in time? |
| Proxy as gate authority | A proxy is treated as authority for release or gate passage without satisfying the rule that governs that decision. | Apply the governing release rule for release, `A.21` for gate passage, and `B.3` for an assurance claim; keep proxy use bounded. |
| Unsupported payoff | A passage promises a gain without showing why it follows for the recipient or what happened in use. | Supply the missing connection or observation. Limit the conclusion to what those grounds support. |

