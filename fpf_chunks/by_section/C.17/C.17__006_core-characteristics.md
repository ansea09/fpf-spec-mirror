---
chunk_kind: "child"
pattern_id: "C.17"
pattern_title: "Characterising Generative Novelty and Value"
section_id: "C.17:4"
section_title: "Core characteristics"
source_path: "FPF-Spec.md"
output_path: "by_section/C.17/C.17__006_core-characteristics.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.17 — Characterising Generative Novelty and Value"
  - "C.17:4 — Core characteristics"
line_start: 69450
line_end: 69501
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.ECS"
  - "A.3.1"
  - "A.3.2"
  - "B.3"
  - "B.4"
  - "C.11"
  - "C.11.CRC"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.40"
  - "E.10.LRN"
  - "F.18"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.5"
keywords:
  - "ConstraintFit"
  - "Novelty"
  - "Use-Value"
  - "bounded quantitative result"
  - "evidence"
  - "incomparability"
  - "named comparison basis"
  - "qualitative-first evaluation"
  - "uncertainty"
---

### C.17:4 - Core characteristics

Each selected characteristic has a declared Scale, polarity, admissible operations, missingness rule, and evidence route. An ordinal value is not averaged unless a declared model justifies an interval interpretation.

#### C.17:4.1 - Novelty: unlike which admitted set?

Novelty describes supported difference from a finite corpus. Suppose the declared Method gives a similarity calibrated or lawfully normalized to `[0,1]` for each like-for-like comparison. Keep each result on its Similarity Scale. On the corresponding Novelty Scale a smaller maximum similarity gives greater Novelty.

`Novelty = 1 - max similarity(bearer, corpus member)`

Use a nonempty set of comparable members. Establish the maximum directly or bound every remaining similarity by an attained value. Otherwise report bounds or name the subset assessed. For an empty corpus a value requires a separate initialization rule. For normalization to `[0,1]` name the source Scale and transformation. On another Scale give its own coordinate construction and resulting Scale.

When comparing representations or observations, identify the bearers and what was compared. Trace a difference of interest from the designs, acts or results through the encoding to the comparison. Try changing only the expression of the same content, then changing the feature in question and encoding it again. If the first change affects the comparison or the second goes undetected, check the original work or other evidence for the claimed difference. State what the comparison actually supports. Use compatible representations or give the mapping and its loss. If you compare like epistemes directly, there may be no intervening projection to check. For novelty of a claim, put the terms of earlier claims into correspondence and compare what follows under which assumptions (§9.5). For novelty of expression, the wording itself may be the feature of interest.

Identify the Characteristic and Scale editions, corpus and inclusion rule, source editions, window, Method, model or encoder edition, distance definition, invariances, calibration, uncertainty, ClaimScope, evidence and use. A change to a premise changes the comparison basis or result edition (§8). To reproduce it, who can obtain the inputs and run the Method?

**Can I reuse the old maximum?** With fixed similarities and only withdrawals, a surviving closest match keeps the maximum. Suppose suppliers have disjoint collections. At most `k` of these collections may disappear, each as a whole. All other members stay. Keep the maximum over any fixed comparable members. For each supplier with comparable members take the maximum over those members. Keep the leading `k + 1` such suppliers and values, or all if fewer. At least one of any `k + 1` survives. No omitted value can beat the largest surviving one of those kept. When you know which of these suppliers remain, take the greatest of their surviving maxima and the fixed one, if present. If notices are incomplete, try each withdrawal still possible on your information. Is there a comparable member in every case, and is the greatest value the same? This may settle the value while leaving the identity of a surviving match open. If the recipient must supply one, check what they can [identify and deliver in time](https://fpf.tools/C.2:4.3). If no comparable member remains, report that limit. Apply the empty-corpus rule if the corpus itself is empty. When one withdrawal can affect several choices, see C.18 §4.4.5.

These extra values serve to recover one maximum. A top-k measure such as a mean over neighbors is a different Method. When a comparison or pool decision depends on Novelty, check sensitivity. For example, examine the nearest matches and distances, vary a plausible corpus or Method, or remove a claimed invariance and report the effect. Claim robustness only to changes the evidence covers.

#### C.17:4.2 - Use-Value: useful for which objective?

Use-Value, historically also called `ValueGain`, reports the bearer's supported usefulness or contribution to one declared objective or acceptance criterion. An ordinary usefulness statement may use an ordinal Scale such as `Fail | Partial | Pass`; it does not need a counterfactual merely because the bearer is useful for the stated purpose.

For a gain, compare what the recipient could achieve with and without the candidate for the same objective, starting from the same circumstances and respecting the same binding limits. When it would join a set, include what the set already supplies, what the candidate enables in combination and what it would displace (C.11.CRC). For a change over time, `metric_after − metric_before` describes a difference when the Scale admits subtraction and the measurements have comparable grounds, including windows. To attribute the change, establish what would have happened over that period without the candidate (C.28). A prediction needs its model, baseline, uncertainty and conditions for revision. Cite the measurements, Work or other evidence for the comparison you made.

Use-Value may be one member of a declared Q-set, but it is not the whole Q-set by default. If it stays outside Q, name its use as a side condition or tie-breaker. Do not silently promote Novelty, Surprise, `DeltaDiversity_P`, or Illumination into dominance.

#### C.17:4.3 - Surprise: unexpected under which model?

Surprise reports how improbable one declared sample of the bearer is under one generative model. For a discrete probability, a common raw result is `-log p(sample)` in bits or nats. State the modeled sample unit and encoding and how bearer size is handled. Compare bearers only under a justified common extent, a declared per-unit or code-length normalization, or another calibrated rule suited to the model. For a continuous model, identify the measure as well as the representation; a density value alone is not representation-independent. Otherwise keep the raw model result within its exact basis and do not treat it as a comparable Surprise coordinate. Also identify the model episteme and edition, training basis, preprocessing, fit and out-of-distribution checks, calibration, refresh condition, and limits.

Novelty and Surprise answer different questions. A bearer may be unlike the selected corpus yet unsurprising under a broad model, or close to known examples yet surprising under a narrow model. Keep both results visible when both matter.

#### C.17:4.4 - ConstraintFit: which must-criteria hold?

ConstraintFit reports satisfaction of the declared must-constraints under their predicates and source epistemes. Where eligibility depends on being able to perform several operations together or in sequence, trace what each needs, consumes or leaves available. Establish that the same permitted arrangement supports the complete use (§9.1). Use `E.5`, `D.1`-`D.5`, or a service-acceptance pattern only when it supplies the predicate or source for the current must-criterion. A ratio such as `passed applicable must-constraints / all applicable must-constraints` is allowed when the applicable set is nonempty and the count treats each condition equally. State separately which applicable conditions are unverified and which failed. A weighted result needs its own declared rule and weights. If no must-constraint applies, omit the ratio and state that fact when the receiving use needs it; other eligibility conditions remain to be satisfied.

An unresolved must-criterion leaves any admission requiring its satisfaction unestablished. Keep any usable conditional comparison. A failing must-constraint makes the bearer ineligible for the affected use unless the receiving constraint or decision pattern recognizes an independently obtaining exception or waiver effect. A waiver speech act alone does not change eligibility. If no pattern defines the needed effect, return the missing relation rather than treating communication as authorization.

#### C.17:4.5 - AttributionIntegrity

AttributionIntegrity reports how completely the applicable provenance, authorship, source, and licence duties are met. First identify the duty set and the source that makes each duty applicable. One bounded local construction is `satisfied required duties / all applicable required duties` on a declared ratio Scale; mark unresolved and inapplicable duties separately rather than treating them as satisfied. Provenance links, licence scans, and acknowledgements are example evidence routes.

When the applicable-duty set is empty, do not compute the ratio. Omit AttributionIntegrity when the receiving use does not need it; when that use needs an explicit disposition, return `not applicable` under the declared Scale and missingness rule. That disposition is not a pass and cannot by itself pass a filter, break a tie, establish legal adequacy, or satisfy a must-constraint. Keep it distinct from an unresolved duty that does apply.

This reading does not by itself establish legal adequacy. It is measurable but not in the default dominance set; an applicable policy may use it as a filter or tie-breaker. When a duty is a must-constraint, its pass or failure belongs in ConstraintFit and affects eligibility there.

#### C.17:4.6 - EffortCost

EffortCost reports actual resource outlay through `A.15.1` dated Work, `B.1.6` resource aggregation, `C.16` measurement, and `A.10` evidence. Planned effort remains `A.15.2` WorkPlan content. Use cost-normalized readings for planning or comparison only under a declared rule; cost is not itself creativity, and a profile does not carry operational actuals.

