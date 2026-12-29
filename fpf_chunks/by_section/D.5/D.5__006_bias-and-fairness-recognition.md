---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:3"
section_title: "Bias and Fairness Recognition"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__006_bias-and-fairness-recognition.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:3 — Bias and Fairness Recognition"
line_start: 114318
line_end: 114366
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

### D.5:3 - Bias and Fairness Recognition

| Claim | What to establish for this use | Neighboring owner |
| --- | --- | --- |
| "This metric shows the system is fair." | Distinguish metric disparity, proxy choice, subgroup impact, and intended use. | `C.16` for metric construction |
| "This intervention makes outcomes fair." | Declare the causal fairness use, C.28 support components and causal-use support result. | `C.28` |
| "The model is unbiased." | From the decision that uses the model, trace who encounters its consequences in access, treatment or the outcome at issue, and who can be screened out before a record exists. Select the comparisons that bear on the claimed protection and establish whose outcomes their records actually cover. Records of applications can suffice for a claim about those applications. | `C.16`, `D.5`, and `A.10` when a source-to-use account is needed |
| "The release is ethically assured." | Separate audit findings, mitigations, accepted residuals, and the assurance or evidence relation. | `B.3`, `D.5` |
| "The policy is acceptable because it helps the whole." | Who bears the costs, and which ethical claims might conflict? | `D.2`, `D.3`, `D.4` |

#### D.5:3.1 - Optional Audit Records And Depth

A `BiasRegister@Context` can keep concerns recoverable during ongoing work:

```text
BiasRegister@Context:
  auditedEntityOfConcernRef
  intendedUseRef
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?
  affectedPopulationRefs?
  affectedSystemRefs?
  biasConcernCode
  evidenceRefs
  mitigationOrConstraintRef?
  acceptedResidualRef?: risk accepted for this use and the decision or rule that covers it (§5)
  nextReviewTrigger?
```

Choose depth from the claim and consequence that the recipient needs to judge. A bounded finding, corrected metric statement, or identified conflict can complete the present use, including when it concerns an affected group or appears in a publication. Retain the limitation that prevents that result from being read as a wider fairness or assurance claim.

Use a fuller `BiasAuditReport@Context` when the receiving decision needs to inspect the combined evidence, mitigations, and residuals behind an audit or assurance conclusion. A consequential or reusable causal-fairness audit retains this report and the C.28 support it consumes. A release that relies on a protective claim needs the evidence and audit account required to support that claim. Reuse a matching existing account for the findings it supports. Where the commission orders an independent audit or a named auditor's own examination, establish what that auditor examined, which sources and prior conclusions were supplied and what judgement the auditor reached. After a material change, reopen the claims whose basis or use changed. The report is a Description episteme or publication-use object, with scope and depth set by that reliance.

A concrete indication of harm, a missing basis for an intended claim, or an applicable assurance rule or agreement can make further investigation necessary before that use. Identify the finding needed and who can obtain it. Carry out required checks. For optional inquiry, compare its attainable contribution with its full cost and delay, using `C.11.DUA` if the comparison is unresolved. If the needed basis remains unavailable, state which intended claim remains unsupported and give any feasible narrower use, mitigation, or stop with its conditions.

When exposure, repetition, automation, publication or a change of population affects the consequences, check whether the available examination still supports this use. Choose optional work by what it could add to the finding, decision or its grounds. For a disputed safeguard or record, use `C.11.DUA` to identify the hazard, the grounds for the threshold, how much protection the measure offers, whether it is feasible and who bears the burden. Identify any rule or agreement in force and who can amend it.

#### D.5:3.2 - Bias Concern Taxonomy

| Code | Concern | Typical question |
| --- | --- | --- |
| REP | Representation, coverage, sampling, proxy choice, missing group, or shifted population. | Who or what is missing, over-weighted, proxied, or moved out of scope? |
| ALG | Algorithmic, modeling, objective, ranking, optimization, or threshold behavior. | Which model or optimization choice changes outcomes for whom? |
| VIS | What the presentation makes visible or authoritative. | What becomes easy to see, hard to see, or too authoritative by display? |
| MET | Measurement and comparison. | What does the metric count, hide, compare, or turn into a pass or fail claim? |
| LNG | Language, naming, category, definition, group label, or claim wording. | Which words change what can be asserted, counted, blamed, or done? |

The codes are only concern locators. They do not replace the governed object, affected parties, intended use, evidence, mitigation, or accepted residual.

