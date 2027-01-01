---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:4"
section_title: "Causal Fairness Boundary"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__007_causal-fairness-boundary.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:4 — Causal Fairness Boundary"
line_start: 116623
line_end: 116632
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

### D.5:4 - Causal Fairness Boundary

Compare outcomes recorded for different groups to describe an association. For an interventional claim, compare how outcomes would be distributed under the proposed action and the alternative in question, such as changing a rule or leaving it in force. For a counterfactual claim about the same people or cases, explain how the evidence and assumptions connect what actually happened to what would have happened to them under the alternative. Two accounts can agree on the rates under both rules while disagreeing on who would gain. Spell out which comparison the fairness claim requires. C.28 supplies the causal-use question, rung, estimand, separate support components, common-threat result, and `CausalUseSupportResultRef`. D.5 keeps the bias/fairness audit and its conclusion.

When counterfactual fairness is consequential, reusable, published, or used for assurance, the cited C.28 components expose the additional counterfactual-identifiability assumptions required for that question. If the audit relies on an estimated fairness result, they also expose the estimate and its estimation-consistency result. Missing identification or consistency lowers the C.28 result to `bounded` or `unsupported`; more of the same data does not repair either gap.

When only metric disparity is claimed, give the qualified metric result and stop. When the audit relies on a C.28 result, identify it in the account, using `BiasAuditReport@Context` where §3.1 calls for it. An interventional proxy may support a bounded interventional fairness statement, but it does not establish counterfactual fairness without the required estimand and support components.

The C.28 result is one evidence basis for the audit conclusion. Interpret it within the declared audit scope. A release decision or ethical-assurance claim requires a judgement and supporting basis.

