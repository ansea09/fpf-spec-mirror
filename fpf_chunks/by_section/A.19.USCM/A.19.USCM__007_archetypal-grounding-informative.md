---
chunk_kind: "child"
pattern_id: "A.19.USCM"
pattern_title: "Scoring Mechanism"
section_id: "A.19.USCM:5"
section_title: "Archetypal Grounding — informative"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.USCM/A.19.USCM__007_archetypal-grounding-informative.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.19.USCM — Scoring Mechanism"
  - "A.19.USCM:5 — Archetypal Grounding — informative"
line_start: 44616
line_end: 44640
dependencies:
keywords:
  - "CG-Spec.MinimalEvidence"
  - "CSLC-lawful transforms"
  - "ScaleComplianceProfile (SCP)"
  - "ScoringMethodDescription"
  - "score profile"
  - "scoring"
  - "tri-state admissibility (pass\\"
---

### A.19.USCM:5 - Archetypal Grounding — informative

#### A.19.USCM:5.1 - From admitted measurements to scores

What scores follow from these measures? Recover the admitted profile with its conditions (§4.1). Calculate the declared scores. For a claim about a past calculation, check what it took in and returned (§4.1, Audit). To see whether a later comparison can use those scores alone, hold them fixed and vary the inputs (A.19.CHR:4.5.1). For the exact Celsius score in A.19.UINDM §5.4, multiplying by 40 recovers the reading. A capped score can lose the difference you need.

#### A.19.USCM:5.2 - Evaluating plans for a product rollout

A program manager evaluates competing rollout plans for a product launch.

* The admitted profile includes measures like `{Cost, LeadTime, Reliability, RiskExposure, CarbonPerUnit}`.
* The CG-Spec's SCP states the allowed transforms and their output meanings. A rescaling that preserves a ratio chart uses a positive factor; an interval-chart conversion uses its admissible affine rule. A different scoring function declares its score Scale and valuation instead of claiming that any monotone function preserves the original quantity.
* The manager uses the declared scoring method to obtain a profile such as `{UtilityScore, RiskScore}`. Both dimensions remain available for comparison.
* A plan lacks sufficient evidence for RiskExposure. Here the remaining evidence confines exposure to `[L,U]`. With a nondecreasing risk score `g` on that range, `g(L) ≤ g(exposure) ≤ g(U)`. The declared method and failure policy permit this interval. ScoreEligibility returns degrade only if the non-evidence conditions still hold. Audit retains the interval meaning, limitation and CN/CG editions. If the method has no defined result on the available inputs, the result is abstain instead.

A downstream comparison can use that interval only under a rule that accepts its meaning and uncertainty. The audit identifies the grounds; it does not supply a missing comparison rule.

#### A.19.USCM:5.3 - Scoring model families across environments

A research lead compares several model families for deployment across heterogeneous environments.

* Indicators include calibration and robustness metrics; scoring is done using a calibrated probabilistic score plus uncertainty‑aware score dimensions.
* If an improvement on one indicator must never lower the score when the others stay fixed, check that direction throughout the permitted range. If users need to explain a score, check which contributions they can recover (§11.1). A separate prediction-uncertainty account may supply an interval under its own method and conditions; its interval is not another name for a vector of score dimensions.
* The declared score profile retains each score dimension and any justified uncertainty representation. Unknown input is not replaced by a point score. Downstream comparison explicitly handles the scalar, vector or interval meanings it consumes.

