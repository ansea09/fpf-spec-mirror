---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:6.1"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__010_bias-annotation.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:6.1 — Bias-Annotation"
line_start: 115252
line_end: 115261
dependencies:
  - "A.10"
  - "B.3"
  - "C.11.DUA"
  - "C.16"
  - "C.28"
  - "D.1"
  - "D.2"
  - "D.3"
  - "D.4"
  - "D.7"
  - "E.13"
  - "E.5.4"
keywords:
---

### D.5:6.1 - Bias-Annotation

| Bias risk | Failure | Mitigation |
| --- | --- | --- |
| Audit as document ritual | The report never establishes what the findings mean for the intended use. | State the finding or decision the audit supports and the limits of that use. For an assurance claim, show which protection the evidence supports and what exposure remains (§5). |
| Metric fairness overclaim | A metric comparison is published as causal or counterfactual fairness. | Recover the fairness claim kind. For counterfactual fairness, require C.28 identification assumptions and estimation consistency when an estimate is used before D.5 consumes the support result. |
| Assurance as authorization | Ethical assurance is treated as permission to proceed. | Record assurance as assurance or evidence relation and keep `D.4` and `D.5` use separate. |
| Bias category replaces object | REP, ALG, VIS, MET, or LNG code is treated as the governed object. | Use codes only as concern locators; keep audited EntityOfConcern and intended use explicit. |
| Loss before registration | A service improves its reported rate by turning people away before counting them. | Establish whom the claim covers before selection. Separate an observed denial of access from an unobserved outcome (§2.1). |

