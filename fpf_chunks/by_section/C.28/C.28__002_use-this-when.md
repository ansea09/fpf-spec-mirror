---
chunk_kind: "child"
pattern_id: "C.28"
pattern_title: "CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
section_id: "C.28:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28/C.28__002_use-this-when.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.28 — CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
  - "C.28:0 — Use This When"
line_start: 77981
line_end: 78051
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

### C.28:0 - Use This When

Use C.28 when an explanation or decision depends on **what caused an outcome or what a change would achieve**. “Recipients did better, so the method works”, “this policy would have prevented failure”, “the metric proves fairness” and “the benchmark establishes causal superiority” all need the question behind the claim. Which conclusion will someone rely on?

**When to stop.** A measurement, temporal change or simulator trace can stand as a report (:4.11). If the trace is used to predict what a policy would cause, establish the model, assumptions, validation and supported use.

#### C.28:0.1 - What Goes Wrong If Missed

- association becomes an intervention-effect claim;
- a changed metric becomes causal fairness;
- a simulated trace becomes realized counterfactual evidence;
- an estimated number is treated as proof that its estimand was identified;
- support for one population or environment is transported to another without an endpoint or assumption; or
- a support verdict is mistaken for permission to publish, deploy, or certify.

#### C.28:0.2 - What This Buys

Find which claims survive across the accounts compatible with the evidence. A range can settle a choice even when the exact effect is unknown (§§4.4, 4.13). If the answer remains open, identify what could settle it. Add a specialist result (:4.0) only when the question needs it.

#### C.28:0.3 - First-Minute Questions

1. Which outcome, proposed change or claim needs explaining or assessing?
2. Do we need an association, an intervention result or a counterfactual?
3. Which observations, experiments, assumptions and derivations do we have?
4. Could confounding, timing, missing comparisons, interference, measurement error or a change of population overturn the answer?
5. What can we say now? What evidence or calculation would change it?

Assessing the evidence may finish a review. An explanation also needs a mechanism and grounds. Use an adequate model or develop the missing relations and alternatives in C.28.CM. If still open, give what follows and the exact gap. For a rule correcting an initial choice, separate what we can infer about the rule from whether we can get that choice in time (:4.10).

#### C.28:0.4 - First Output

**Ordinary first result.** State the comparison the evidence warrants and what else could account for it. To find another explanation, follow the cases from before the first possible difference to the outcomes recorded. Could a change in which cases were included or how the outcome was measured account for the comparison (§4.3)? Follow the rival explanations to the consequence in question. Where they disagree, look for an observable difference and check what each account predicts we could record (C.28.CM §§4.5–4.6). A bound may already settle the question (§4.4, illustrated in §5.1).

That answer can stand alone. For separate references use:

```text
CausalUseTriageRecord:
  causalUseQuestionRef?: CausalUseQuestionRef
  causalUse: yes | no | unclear
  targetCausalityLadderRung?: CausalityLadderRung
  comparatorOrCounterfactualRef?
  availableSupportCues?
  liveThreats?
  supportedUse?
  unsupportedUse?
  nextCausalUseAction?
```

`supportedUse` states the warranted claim or reliance within its limits. `unsupportedUse` gives the nearby stronger use still open. In triage or on the local card (§4.2), omit `nextCausalUseAction` when returning the assessment completes the task.

```text
nextCausalUseAction =
  stopNoCausalUse |
  reportAssociationOnly |
  keepNonCausalSimulationUse |
  downgradeCausalWording |
  requestIdentificationOrBound |
  requestEstimate |
  requestCounterfactualSamplingRealizabilityCheck |
  requestPerformedSamplingEvidence |
  requestTransportCheck |
  requestEvidenceDesign |
  requestModelConstruction |

  sendFairnessUseToD5BiasAuditReport |
  sendParityUseToG9 |
  abstainDownstream
```

Use triage to locate any explanatory work still needed.

