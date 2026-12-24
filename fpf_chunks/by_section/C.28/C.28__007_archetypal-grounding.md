---
chunk_kind: "child"
pattern_id: "C.28"
pattern_title: "CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
section_id: "C.28:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28/C.28__007_archetypal-grounding.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.28 — CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
  - "C.28:5 — Archetypal Grounding"
line_start: 72897
line_end: 72914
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

### C.28:5 - Archetypal Grounding

**System.** Higher completion among recipients of X than other eligible users in the same period gives a group difference. With recipients alone use :4.16. For deployment examine assignment, comparison and conditions of use.

**Counterfactual fairness.** For this claim after a policy change, recover the rung, estimand and extra identification assumptions. If using an estimate, check consistency too. Missing grounds reduce support even with more data. D.5 makes the audit judgement in `BiasAuditReport@Context`.

**Policy.** For a new rule evaluated on logs use :4.6 and :4.16. State the horizon, changed endpoints, estimate, uncertainty and limits on optimality. C.11 or the policy owner makes the choice.

**Causal RL.** An online learner combines logs, interventions and a proposed counterfactual source. Can it obtain samples? Did it? What do they establish? Replay reward alone cannot settle optimality.

**Evidence Work.** A lab's `CounterfactualSamplingRealizabilityResult` gives its Method and construction. The WorkPlan still looks ahead. Apply :4.8 to dated Work, resulting samples and any relied-on assignment before claiming `realizedCounterfactualSamplingData`. Identification remains separate.

**Simulation.** Assumptions and validation may support rehearsal or sensitivity analysis only. See :0 for pure output reports.

**Transport.** Care environment and measurement can change for the same population. Give both environments and data-generating regimes, assumptions and transfer formula.

**Benchmark.** Comparing an observational predictor, intervention optimizer and counterfactual policy in G.9 may yield a set or abstention after :4.16.

