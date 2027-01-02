---
chunk_kind: "child"
pattern_id: "C.2.2"
pattern_title: "Reliability R in the F–G–R triad"
section_id: "C.2.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.2/C.2.2__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.2.2 — Reliability R in the F–G–R triad"
  - "C.2.2:5 — Archetypal Grounding"
line_start: 60617
line_end: 60672
dependencies:
  - "A.2.6"
  - "A.21"
  - "B.1.3"
  - "B.3"
  - "C.16"
  - "C.2"
  - "C.2.3"
  - "C.21"
  - "C.3"
  - "C.3.3"
  - "C.3.A"
  - "E.14"
  - "E.17"
  - "E.18"
  - "F.17"
  - "F.9"
  - "G.2"
  - "G.6"
  - "G.7"
keywords:
  - "ClaimScope (G)"
  - "Congruence Level (CL / CL^k / CL^plane)"
  - "F–G–R"
  - "Reliability (R)"
  - "TA/VA/LA lanes"
  - "direct relation"
  - "evidence-bound"
  - "pathwise justification (PathId)"
  - "qualitative synthesis"
  - "support dependencies"
  - "warrant"
  - "weakest-link limits"
---

### C.2.2:5 - Archetypal Grounding

Informative; non-binding.

#### C.2.2:5.1 - System illustration

**System.** A brake controller `S` has a claim:

> `c1:` “For road friction μ ∈ [0.2, 0.9] and vehicle mass m ∈ [900, 2200] kg, wheel slip stays in [0.05, 0.25] under ABS control.”

* The formality assessment of `c1` identifies the declared model variables, constraint predicates and execution semantics of the test harness under C.2.3. These properties enable the specified checks and tests; their results and the model's fit to the physical plant require the separate evidence below.
* `G(c1)` has the stated μ/m bounds, but this illustration leaves the speed domain and admissible tire set unspecified. Under A.2.6, those domains and any coupled restrictions are needed to decide membership of a slice satisfying the stated bounds; that membership remains unresolved here. A product set in `(μ, m, speed, tire)` space is justified only if its scope predicate admits every combination of the selected domains.
* Evidence:

  * VA: model-checking of a simplified plant/controller model (strong, but only for the simplified plant).
  * LA: HIL simulation + track tests under sampled conditions, with the observation windows and any currentness qualification required by the receiving claim.
  * TA: check how the simulation uses μ, what the estimator predicts and which measurements feed it. Do these refer to the same tire, surface conditions and moment? Establish the typed correspondence. To rely on the estimates, check the errors and delays against independent measurements in the intended conditions.

If track telemetry is used as evidence for the road claim, establish the grounds for that reuse, including the road claim, telemetry edition, operating scope, intended use, and any validity window on which that use depends. Apply only the fit or loss declared for that evidence reuse; `G(c1)` changes only through a separate A.2.6 scope revision.

#### C.2.2:5.2 - Episteme illustration

**Episteme.** A paper asserts two claims about an algorithm `A`:

* `c2:` “A terminates for all inputs in domain D.” (axiomatic / proof-carrying)
* `c3:` “A achieves ≥ 0.92 F1 on dataset family F under deployment preprocessing P.” (empirical)

`c2` can have strong VA under its axioms with empirical LA inapplicable. To use the proof for an implementation, connect D and the proved algorithm to its actual inputs and execution model. Termination permits a run too long for the intended use.

**Can the recipient recheck `c3`?** Recover which datasets, preprocessing and scoring rule the claim requires and which the evaluator used. Suppose the rule is binary F1 pooled across a fixed set after P. Use §4.3 again. Of *n* items, *a* have a positive reference label, *b* a positive prediction and *x* both. For `a + b > 0`, `F1 = 2x/(a+b)`, so F1 is at least 0.92 exactly when `50x ≥ 23(a+b)`. Try the overlap bounds first. With *a = b = 90* the required count is at least 83. For `a = b = 0` use the prescribed zero-denominator convention or leave that verdict open. A pooled score can conceal a failure on one dataset. If each must meet the target, apply the comparison to each.

**What if preprocessing changes?** Keep the items and reference labels fixed, with *a > 0*. Find the predictions you can still justify. A change to a shared normalization can affect even unedited items. Of the predictions you can keep, let *b₀* be positive and *x₀* true positives. Let *u* and *v* count the items still in question with positive and negative reference labels respectively.

Apply §4.3 at threshold *t* in [0,1]. Start with `s = 2x₀ − t(a+b₀)`. Each further positive prediction adds *2 − t* on a positive item or subtracts *t* on a negative one. A negative prediction adds zero. Hence

`s − tv ≤ 2x − t(a+b) ≤ s + (2 − t)u`.

Pass if the lower bound reaches zero. Fail if the upper bound falls short. Otherwise the verdict remains open. To resolve it, check which changes the shared normalization allows or obtain new predictions (§4.3).

Who chose P and the scoring rule? Who implemented them, who ran the comparison and who used the score? Can the recipient change P and rerun the classifier, or only ask for the old score? To develop a better version, find where earlier work stopped, if known. Trace a misclassification or costly step back through the data and operations. Even after a successful run, try a new input or condition the intended use includes. Which step would it put to the test? Vary a choice you can still change and compare the results under the same scoring rule. If earlier proposals survive, can you also vary a rejected proposal and test the result (C.40 §4.2, C.39.MC §4.4.1)?

For production, check dataset and preprocessing applicability, assess loss on reuse for R and revise G separately if the claim changes. Apply B.3.4 to material shifts and required review or validity windows. An unchanged use with current support needs no new freshness rule.

#### C.2.2:5.3 - Check the exposure throughout the interval (§4.4.A)

A materials-lab claim says:

> `c_lab:` "Adhesive X on Al6061 retains at least 85% of its initial tensile strength throughout exposure at 120–150 °C for up to two hours."

The lab accepts tests from rig `Calib-v3` for one year after testing. How can an engineer use the claim at Plant B?

1. **Restrict the scope** `G_lab` under A.2.6. Assume `|T_actual − T_reported| ≤ 2 °C` throughout operation (C.16). With Al6061 and the same exposure limit, a reported temperature confined to [122,148] °C throughout exposure keeps actual temperatures in range. With readings only at intervals, account for possible excursions between them. For instance, suppose that over any `t` minutes the temperature can rise or fall by at most `vt` °C. If each moment is within `d` minutes of a reading, allow `2 + vd` °C either way from that reading. It then suffices for every reading used for coverage to lie in `[122 + vd, 148 − vd]` °C. Include both ends of the exposure when finding `d`. Without coverage between readings, limit the temperature inference to the times observed. The claim about strength throughout exposure would still lack that premise. A reading of 149 °C could mean 151 °C. Two copies of that reading leave the same possibility. To infer from a reading of 149 °C that the temperature did not exceed 150 °C at that instant, establish that the instrument read low by at most 1 °C (C.16.IR §4.3). For the upper limit at nearby times, upper bounds on the underreading and on the rise from the time of the reading suffice if they sum to at most 1 °C. If they sum to more, check which errors and changes can occur together before concluding that the temperature could exceed 150 °C. Restricting [122,148] °C to [125,145] °C for safety would be a separate ΔG− decision. For intermittent readings keep the coverage check as well.
2. **Judge support.** Which tests used that rig? Are they current and applicable to the material, load and measurement conditions at the plant? The temperature argument establishes coverage. Strength still needs evidence. A fit of `CL=2` describes the reuse relation. State its actual limitation. A numerical change to `R_eff` needs a model for that quantity and loss. Otherwise keep the separate grounds and qualified conclusion.

If reuse depends on a correspondence between local senses of a material term in different semantic contexts, establish the F.9 Bridge between the exact F.17 cells and check its suitability for the proposed use. Keep its semantic loss separate from calibration and from the judgement about the tests. In general, revise each assessment only on its own grounds.

