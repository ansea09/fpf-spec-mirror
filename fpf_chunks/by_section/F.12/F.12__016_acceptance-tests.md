---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:15"
section_title: "Acceptance tests"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__016_acceptance-tests.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:15 — Acceptance tests"
line_start: 153463
line_end: 153489
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.2.3"
  - "A.3.2"
  - "A.6.1"
  - "A.6.RCD"
  - "B.3"
  - "C.16"
  - "C.16.P"
  - "C.2"
  - "E.13"
  - "F.0.1"
  - "F.1"
  - "F.10"
  - "F.11"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.9"
  - "U.PromiseContent"
keywords:
  - "ClauseStatus"
  - "EvidenceStatus"
  - "PromiseContent"
  - "declared result scale"
  - "delivery Work"
  - "evaluation Work"
  - "indicator recovery"
  - "measured value"
  - "observation"
  - "operation result binding"
---

### F.12:15 - Acceptance tests

#### F.12:15.1 - Static conformance

* **SCR-F12-S01 (actual subjects).** What made the promise applicable? Could a recipient have been owed a result even if no work was recorded? Identify what was owed, to whom and under which conditions. What does the evidence establish for the delivery, occurrence or population selected by that promise? Recover observations, measured values or a particular evaluation procedure when the commissioned judgement or the terms require them.
* **SCR-F12-S02 (scope match).** Evidence covers the decision claimed. For a result about linked undertakings, establish the connection that the agreement makes material, including any separately outstanding obligation.
* **SCR-F12-S03 (evidence).** The cited grounds support the finding about the promised outcome, including any shortfall or uncertainty, in the conditions judged. When a measurement supplies those grounds, its observations concern that characteristic or reach it through an established indicator relation.
* **SCR-F12-S04 (evaluation explicit).** The selected inputs, applied rule, supported result, characteristic, scale, unit, aggregation, threshold and exclusions are recoverable as required by the acceptance claim. Any claimed or rule-required performing System, evaluation Work, enacted Method and exact A.6.1 application satisfy their direct admission and binding conditions.
* **SCR-F12-S05 (indicator boundary).** Direct measurement adds no proxy. For a distinct indicator, identify both participants and apply the defining or testing rule. Return A.6.RCD `missing-governor` if no such rule is available. Limit the acceptance conclusion to the evidence the rule supports.
* **SCR-F12-S06 (direct relations).** Promise use, delivery, fulfilment, measurement, indicator, evidence use, assurance or material reliance, evaluation, status, and any verdict assertion use their defining or testing patterns.
* **SCR-F12-S07 (result and status).** The operation result stays on its declared scale; ClauseStatus and EvidenceStatus are mapped separately, and evidence insufficiency is never implicit target falsity.
* **SCR-F12-S08 (optional episteme).** Identify a durable C.2.1 verdict episteme when a receiving use needs that assertion, keeping it distinct from result and status.
* **SCR-F12-S09 (no generic Bridge).** F.9 is used only for a real local-meaning relation and establishes none of the other relations.
* **SCR-F12-S10 (temporal identity).** No timeless or retroactively rewritten result or status assertion appears.

#### F.12:15.2 - Regression

* **RSCR-F12-E01 (relation update).** Check which evaluations used the changed grounds and which open questions the new evidence can now settle. Keep the original basis visible.
* **RSCR-F12-E02 (edition change).** Source-local meaning remains tied to the edition used by each evaluation.
* **RSCR-F12-E03 (population drift).** Add an eligible case with no matching delivery record. Does the evaluation still cover the case and distinguish missing evidence from established non-delivery? Evaluate a changed definition of eligibility separately. Then keep the cases and observations fixed and change only the rule for counting missing records. Which result, if any, changes? Move the point of observation past a filter that can reject an eligible case. Which conclusion can still be justified from the surviving records (§6.1)? Let one eligibility decision affect several cases, then allow separate decisions. Can you still settle the verdict from the same evidence (§6.2)?
* **RSCR-F12-E04 (window partition).** Weekly and monthly results and statuses remain distinct; any roll-up states its aggregation.
* **RSCR-F12-E05 (indicator retirement).** Can direct measurement now serve under the agreed rule? Retain prior indicator-dependent results and assertions with their original scope.

#### F.12:15.3 - Didactic distillation

> “Find the terms that apply. Who was owed what, and when? Start with the cases those terms cover, including any that might be missing from the work log. Ask what would establish the promised act, outcome or continued ability to choose. For a choice left open, start with what the provider had actually prepared. Throughout the time the right held, could the provider honour every permitted choice, including any obligations on silence, by one rule using what it could tell at each step (§4)? Check an indicator against what it stands for. Apply the agreed rule and see whether the remaining uncertainty could change the verdict. Report the result, its scope and any separate status the rule warrants.”

