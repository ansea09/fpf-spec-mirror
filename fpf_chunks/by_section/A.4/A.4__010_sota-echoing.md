---
chunk_kind: "child"
pattern_id: "A.4"
pattern_title: "Compare a System's Intended Design with Its Operating Conditions"
section_id: "A.4:9"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.4/A.4__010_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.4 — Compare a System's Intended Design with Its Operating Conditions"
  - "A.4:9 — SoTA-Echoing"
line_start: 15994
line_end: 16009
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.3.4"
  - "B.4"
  - "C.2.1"
  - "C.27"
keywords:
  - "comparison criterion"
  - "conformance"
  - "design account"
  - "discrepancy"
  - "missing basis"
  - "operating facts"
---

### A.4:9 - SoTA-Echoing

**Practice question.** How can an operating observation answer a design question while keeping the original criterion or prediction clear, matching the operating conditions and leaving any change for a separate decision?

**Which comparison can settle the question of use?** The NASA *Systems Engineering Handbook*, Rev. 2, NASA/SP-2016-6105, [§2.4](https://www.nasa.gov/reference/2-0-fundamentals-of-systems-engineering/) distinguishes verification against specified requirements from validation in the intended environment. Retain the two questions. Knowing which comparison a test passed still leaves open what that pass predicts for the enclosing System. Adapt the approach in A. Levenchuk, *Systems Engineering*, R8, chs. 3 and 8. In §4, step 1, link the tests across scales from the start. Follow the part’s contribution to its use in the whole. Could the whole still fail within the stated range even with that contribution and all other assumptions satisfied? One such possibility defeats the guarantee. Evidence from operation can establish what actually happened and expose a mistaken expectation even when the supplier has met every commitment.

For a quantitative requirement near a measurement limit, the competing answers are simple acceptance and guarded acceptance. [JCGM 106:2012, §§8.2–8.3](https://www.bipm.org/en/doi/10.59161/jcgm106-2012) supplies both: simple acceptance compares the measured value directly with the tolerance; guarded acceptance narrows the acceptance region to reduce false acceptance. The former is a suitable choice when the parties accept its risk and the measurement uncertainty is adequate for their purpose. The latter can cost more false rejections. Neither changes the specified tolerance itself.

[JCGM 106:2012 §§9.3–9.4](https://www.bipm.org/en/doi/10.59161/jcgm106-2012) distinguishes the risk for a particular measured item from the two joint probabilities for an item drawn from the process. Apply §4 steps 2–4. Follow the governing decision rule and recover its uncertainty basis. If the parties can choose, compare the protection each rule affords with the required protection and cost of false rejections. The availability of an uncertainty estimate alone does not settle the choice.

**When should we look again?** [Waymo, *Safe to Deploy* (2025)](https://waymo.com/blog/2025/06/safe-to-deploy/) describes comparing predictions made before deployment with performance observed afterwards. Adopt this return to the prediction in §4, steps 1–4. A change of operating conditions calls for checking comparability before counting an observation against the prediction. The account describes one company's practice. Our test of the inference across scales in §5.1 is a separate construction.

Reopen the chosen rule if the uncertainty or condition-translation basis changes, or the receiving use changes the tolerated decision risk. If the selected account instead contains a descriptive prediction, return to step 2 and recover its prediction-comparison rule; a conformity-assessment source does not authorize recalibrating the prediction or revising a requirement.

[Cimatti et al., *Exploiting Assumptions for Effective Monitoring of Real-Time Properties under Partial Observability*, Definition 1 and Lemma 2](https://arxiv.org/pdf/2409.05456#page=9) show how to judge a requirement from incomplete observations. The evidence can establish that the requirement holds or that it fails, leave both possibilities open, or conflict with the assumptions. More precise observations can settle an open question. [Deshmukh et al., *Robust Online Monitoring of Signal Temporal Logic*, Definitions 3–4](https://arxiv.org/pdf/1506.08234#page=4) bound how strongly a property holds across completions of a partial signal. Section 4.2 compares two ways of observing the same operation. Even when neither record determines the other, comparing attainable extremes can settle which conclusions about a lower limit survive. A measurement coverage interval can exclude possible values. Using its endpoints as attainable extremes would change the claim.

