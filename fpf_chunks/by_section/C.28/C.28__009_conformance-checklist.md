---
chunk_kind: "child"
pattern_id: "C.28"
pattern_title: "CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
section_id: "C.28:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28/C.28__009_conformance-checklist.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.28 — CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
  - "C.28:7 — Conformance Checklist"
line_start: 77595
line_end: 77615
dependencies:
  - "A.10"
  - "A.15"
  - "A.2.4"
  - "A.3.2"
  - "A.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.19"
  - "C.24"
  - "C.26"
  - "C.27"
  - "D.5"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "CausalUseSupportResult"
  - "Pearl Causal Hierarchy"
  - "Structural Causal Model"
  - "association"
  - "causal diagram"
  - "causal estimand"
  - "causal fairness"
  - "causal support components"
  - "causal-RL evaluation"
  - "causal-use question"
  - "causality ladder"
  - "counterfactual"
  - "counterfactual sampling realizability"
  - "identification"
  - "intervention"
  - "natural choice"
  - "off-policy causal evaluation"
  - "target trial"
---

### C.28:7 - Conformance Checklist

1. The outcome, intervention or offered claim and the causal question it raises remain identifiable through to the supported answer and its limits.
2. Every reference required by the current use resolves to the exact question, target or result defined at :4.0; a sentence-level triage can finish without such references.
3. Data regime, identification, estimate, sampling realizability, performed sampling evidence, simulation, and transport remain distinct and may be combined.
4. Those using a causal-support result for a decision stay within its stated limits. They use the receiving pattern to check what else the decision needs and who may act (:4.9).
5. For identification (§4.4), give the identifying expression or derivation, the bound on possible values or the obstruction to identification, as applicable. For a narrower supported use (§4.9), state what the evidence supports and what remains open.
6. A causal estimate cites an identification or explicit design-based result. Method-family details appear only when that Method is selected.
7. Resolve each relevant threat from available grounds or restrict the affected conclusion (§4.3).
8. Non-causal simulator reporting and simulation-supported causal use take different routes at first entry.
9. A counterfactual sampling feasibility result gives its decision Method, any derivation, and the required construction or obstruction. For `unclear` state the gap. `realizable` alone claims no Work or data. Keep quantity bounds under identification.
10. Using performed counterfactual sampling as evidence requires independently admitted dated Work and the resulting data through A.10. Losing the data can leave evidence that the run took place.
11. Apply :4.8 to evidence design. Cite a MethodDescription or WorkPlan only if used. For Work, check the performers (A.13), occurrence (A.15.1) and any attribution through a precise assignment (F.6).
12. Transport identifies every changed population/domain/environment/data-generating-regime endpoint separately from semantic schemes.
13. A counterfactual-fairness escalation exposes its additional identification assumptions and, when an estimate is used, estimation consistency before D.5 consumes it.
14. For `CausalActionPolicyClass` preserve :4.10’s rule or family, reductions, mixtures and unknowns across uses. Omit unused fields. Check the information required to act separately from that required to evaluate.
15. Every specialist field changes support, a downstream decision basis, evidence work, or a reopen condition.
16. A target-trial mapping result identifies the observational source and every protocol-to-data mapping, gap, residual-confounding assessment, and sensitivity mapping needed for its bounded use.
17. Every retained specialist result that can independently change support can enter `CausalSupportComponentRefs`; when it shapes further evidence, the evidence-design record can cite the same result without copying it.
18. The whole pattern remains understandable to a practitioner without requiring the formal graph vocabulary on the ordinary path.

