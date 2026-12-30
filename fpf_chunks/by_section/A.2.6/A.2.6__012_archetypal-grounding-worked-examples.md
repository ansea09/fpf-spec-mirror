---
chunk_kind: "child"
pattern_id: "A.2.6"
pattern_title: "Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
section_id: "A.2.6:11"
section_title: "Archetypal Grounding - Worked Examples"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.6/A.2.6__012_archetypal-grounding-worked-examples.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.2.6 — Unified Scope Mechanism (USM): Test Scope Membership and Combine Scopes"
  - "A.2.6:11 — Archetypal Grounding - Worked Examples"
line_start: 8431
line_end: 8511
dependencies:
  - "A.1.1"
  - "A.15.1"
  - "A.2.2"
  - "A.22"
  - "A.6.0"
  - "A.6.1"
  - "A.7"
  - "C.2.1"
  - "C.2.2"
  - "C.2.3"
  - "C.29"
  - "C.3"
  - "E.24.UK"
  - "F.9"
keywords:
  - "alone"
---

### A.2.6:11 - Archetypal Grounding - Worked Examples

#### A.2.6:11.1 - Claim-scope membership boundary

Claim-bearing episteme `E_adhesive` states that Adhesive X retains at least 85 percent tensile strength on Al6061 throughout a two-hour hold at 120-150 °C, including the 90-minute point, under rig edition `Calib-v3`. It designates claim scope `G_adhesive`.

* `slice_in = {substrate=Al6061, temp=140°C, dwell=90min, rig=Calib-v3}`. `member(slice_in, G_adhesive)` is true.
* `slice_out = {substrate=Al6061, temp=160°C, dwell=90min, rig=Calib-v3}`. Membership is false; the attempted use stops.
* `slice_unknown = slice_in`, evaluated with an interpretation basis whose required rig-edition resolution is unavailable. Evaluation returns `unknown`; it neither excludes the slice nor permits the use.

`LabEvaluator_A` may perform membership-evaluation work through the declared USM operation. When a named audit or replay use needs a judgment to persist, a C.2.1 episteme may record it. A table can display all three rows. If an inference depends on how they represent the scope, check that correspondence (C.29).

The same `G_adhesive` may participate in two independently governed model-applicability relation occurrences and may be referred to by exact applied constraint claims in two A.22 structures. Only a selected obtaining model-applicability occurrence or an exact constraint claim as applied contributes through its corresponding A.22 discriminator; the common scope itself contributes through neither path and neither merges nor identifies the relations or structures. A declared applicability interval in either occurrence description is separate from the actual maximal continuous obtaining extent.

#### A.2.6:11.2 - Translation only when local senses require it

Apply §7.5 to the temperature limit. An assembly use expresses temperature through an exact local calibration sense different from the laboratory sense used in `G_adhesive`. F.9 Bridge `B-lab-assembly-temp` obtains between those two cells under its calibration-correspondence profile; the profile contains no translation-use rule or loss tolerance.

Separate C.2.1 claim `C-adhesive-scope-translation` has that Bridge as EntityOfConcern and affirmative polarity. Its content names use `translate G_adhesive for the assembly membership check`, direction laboratory-to-assembly, the calibration rule for mapping the source interval, and tolerance `no selector-meaning loss and at most 2 °C boundary uncertainty`.

Use that translation only while A.10 relation `EP-adhesive-scope-translation` connects the claim and that bounded use to evidence record `CalibrationComparisonRecord.Calib-v3-to-AssemblyCalibration-v5.2026-07-25`. Provenance edge `CalibrationComparisonRecord.Calib-v3-to-AssemblyCalibration-v5.2026-07-25 --carriedBy--> CalibrationComparisonRegister.Calib-v3-to-AssemblyCalibration-v5.2026-07-25.csv` names its carrier. The window runs from `2026-07-25` through `2026-10-23` and closes earlier if either calibration edition, the mapping rule, or the 2 °C tolerance changes.

Check that the comparison actually supports the correspondence and the 2 °C tolerance for this use. In this case the record does so. If the record, carrier or provenance edge is missing or stale or the window closes, stop and reopen the check. Use the translation only with A.10 `RelianceDisposition=pass` for this bounded use. This path supports neither reverse use, wider mapping, assurance nor a claim that either operation occurred.

For this worked case, let the named calibration rule associate each assembly reading `t` with possible laboratory temperatures in `[t−2,t+2]°C`, throughout the range being considered. Let the acceptance rule require this whole interval to lie within the supported laboratory range `[120,150]°C`. Then `t−2 ≥ 120` and `t+2 ≤ 150`, so the accepted assembly readings are `[122,148]°C`.

These are assumptions of this example; a boundary-uncertainty limit alone does not supply the calibration rule or the acceptance rule. With the other selectors preserved, the actual A.6.1 application `deriveTranslatedScope(G_adhesive, B-lab-assembly-temp, C-adhesive-scope-translation, AssemblyReferenceScheme)` returns the scope with this temperature range. The receiving membership evaluation uses that scope.

If the receiving use merely uses another designation for the same sense under an ordinary resolvable reference scheme, introduce no Bridge, use claim, or translation.

#### A.2.6:11.3 - Capability: robotic weld Work scope

A decision to rely on a capability can turn on two different questions. Do the conditions of the proposed job fall within those covered by the capability claim? Is the evidence still qualified for this decision at the time it is made? Inspect the job for the first question and the applicable qualification rule for the second. In this welding example an unchanged job can receive a different reliance decision as its certificate ages.

* **Context:** `RobotCell‑Weld@2026`.
* **Holder and ability claim:** `WeldRobot_3`; `WeldAbilityClaim` states that this System can weld seam W at bead width 2.5 ± 0.3 mm and cycle ≤ 12 s under the conditions below.
* **Work scope:** `{humidity<60 %, current∈[35,45]A, wire=ER70S‑6, controller=FW‑2.1}`.
* **Job slice:** `{humidity=55 %, current=40A, wire=ER70S‑6, controller=FW‑2.1}`. The job requires seam W with bead width 2.5 ± 0.4 mm and cycle time at most 13 s.
* **Qualification policy:** in this example, `Recertification90d` considers reliance on `WeldAbilityClaim` qualified for 90 days from the certification date recorded in the controller certificate.
* **Qualification evaluation time:** `2026-07-25`, outside the Work-scope tuple.
* **Guards (WG‑1..3):** coverage **true**; measures satisfied; `qualificationWindowHolds(WeldAbilityClaim, Recertification90d, 2026-07-25)` is **true** because certification occurred on `2026-05-26`.
* **Outcome:** the capability-related guards pass for this Work. Authority, assignment state and other required entry conditions remain separate.

Controller certificate age does not change Work-scope membership in this case. When the 90-day qualification condition fails, WG-3 stops operational use without removing the Job slice from the scope.

#### A.2.6:11.4 - Serial intersection (API + dataset compatibility)

* **Claim A (API Standard):** `v2.3` request schema with constraint “idempotent under retry”.
* **Claim B (Dataset cohort):** “metrics valid for cohort K with schema `ds‑14`”.
* **Same-slice question.** Suppose the decision is whether the API and metric claims both apply to one installation. Specify its API version, cohort and dataset edition. Assume the installation conforms to the specified retry rule. The slice `{api=v2.3, cohort=K, schema=ds‑14}` meets the two stated conditions. Changing only the schema to `ds‑15` takes it outside the dataset scope.
* **Successive stages.** Suppose the service must compute a valid metric for each accepted request by noon. For requests from cohort K, suppose the service produces `ds‑15` with the required measurements and permitted retries preserve the intended effect. Idempotence alone leaves the output schema open. A converter that preserves cohort membership and the required measurements and produces `ds‑14` can make that output usable. For the noon promise, establish also that the service can get the compatible dataset to the metric stage and finish the calculation by noon in every allowed history. A bound on the full time, including permitted retries, queueing and conversion, can suffice if the needed resources and choices are available. If retries may continue past noon, compatibility remains warranted. One reachable completed calculation can establish feasibility on its slice. Return the conclusion that answers the commission.

#### A.2.6:11.5 - Parallel support (SpanUnion) in a safety case

Which situations does at least one line of evidence cover, and could one shared error undermine both lines? To answer the first question, find a warranted basis for each case on which the user relies. To assess independence, trace the sources on which those grounds depend. In the braking example, surface and speed delimit the cases, and the calibration records matter to the independence question.

* **Line L1:** tests on **dry asphalt** support braking property; scope `S1={surface=dry, speed≤50 km/h}`.
* **Line L2:** simulations for **wet asphalt**; scope `S2={surface=wet, speed≤40 km/h}`.
* **Independence basis:** partition `P-braking` identifies complete disjoint essential-component sets for this braking claim: L1 uses `DryTrackTestRecord` and `DryRigCalibration`; L2 uses `WetBrakeModel`, `WetValidationRecord`, and `WetRigCalibration`.
* **Published scope:** `SpanUnion({S1,S2})` = `{(dry, ≤50), (wet, ≤40)}`, with reference to `P-braking`.
* **Guard:** allowed; union does **not** include `(wet, 45)` because not supported.

If both lines rely on `CalibrationRecord-Q`, establish that its calibration is valid for each claimed range and that the respective test and simulation warrant the braking property there. Those grounds can establish the property on dry asphalt up to 50 km/h and wet asphalt up to 40 km/h by cases. They leave wet asphalt at 45 km/h outside the supported area. A defect in the shared calibration may undermine both conclusions. The disjointness required for P-UNION fails even when this ordinary coverage argument succeeds.

#### A.2.6:11.6 - ML model deployment with different local feature senses

Can an evaluation made in one setting support a decision in another? Identify what was evaluated, which conditions its result depends on and what the target changes. A translation of an input can preserve its interpretation while the computation using that input changes. Here both the feature sense and the pipeline named by the target differ from those in the training evaluation.

* **Model claim:** “AUC >= 0.92 on cohort K, pipeline P, feature sense `Training.F`.”
* **Claim scope:** `{cohort=K, pipeline=P, exactLocalSense=Training.F}`. No `gammaTime` selector is present because this example does not claim that model applicability changes with the slice time.
* **Target slice:** product `On-Device@v7`, pipeline `P-prime`, feature sense `Device.F-prime`.
* **Translation trigger:** ordinary designation resolution fails because `Training.F` and `Device.F-prime` have different declared semantics, not merely different labels. F.9 Bridge `B-training-device-feature` obtains between those cells under a lossy-subset correspondence profile; the profile carries no device-use rule or tolerance.
* **Bounded translation claim:** current C.2.1 claim `C-device-feature-scope-translation` has that Bridge as EntityOfConcern and affirmative polarity. It names use `translate the training claim scope for the On-Device@v7 membership check`, direction training-to-device, the subset-mapping rule, and tolerance `no feature-kind substitution and no target slice outside the tested mapped subset`.
* **Evidence and reliance:** Before translating, verify that A.10 relation `EP-device-feature-scope-translation` connects claim `C-device-feature-scope-translation` and this bounded use to both records below. Check that the findings support the training claim and the proposed correspondence within the specified loss tolerance.
  * **Mapping evidence:** `MappingTestRecord.TrainingF-to-DeviceFprime.OnDevice-v7.2026-07-25`, with carrier edge `MappingTestRecord.TrainingF-to-DeviceFprime.OnDevice-v7.2026-07-25 --carriedBy--> MappingTestReport.TrainingF-to-DeviceFprime.OnDevice-v7.2026-07-25.json`.
  * **Training evidence:** `TrainingEvaluationEvidence.K-P-TrainingF.2026-07-25`, with carrier edge `TrainingEvaluationEvidence.K-P-TrainingF.2026-07-25 --carriedBy--> TrainingEvaluationReport.K-P-TrainingF.2026-07-25.json`.
  * **Window and stop:** the 180-day window runs from `2026-07-25` up to but excluding `2027-01-21` and closes earlier if pipeline `P` or `P-prime`, either feature-sense edition, or the tested mapped subset changes. If a record, carrier, or edge is missing or stale, the window closes, or a named dependency changes, stop before translation and reopen the check. Proceed only with A.10 `RelianceDisposition=pass` for this bounded use.
  * **Boundary:** the path supports neither feature-kind substitution, a target outside the tested subset, material release or assurance, nor a claim that deployment occurred. No assurance claim is made; a material release use stays with its direct release rule, and an actual assurance claim uses B.3.
* **Guard:** bind `translatedScope := deriveTranslatedScope(G, B-training-device-feature, C-device-feature-scope-translation, ProductReferenceScheme)`, then evaluate `evaluateMembership(TargetSlice, translatedScope, InterpretationBasis)`; separately require the chosen formality predicate. The translated scope covers only the tested mapped subset.
* **Outcome:** admit only a target slice in the returned subset after checking every relevant selector, including the pipeline. A justified mapping from `Training.F` to `Device.F-prime` establishes only the feature part. If the claim requires pipeline P and P-prime falls outside that condition, the target is outside the translated scope. If the question is whether P-prime also attains the performance bound, look for grounds that it preserves the relevant scoring behavior on the specified cohort or for an evaluation of P-prime. For ordinary empirical binary ROC AUC, use the same labelled cases and finite nonnegative weights, with positive total weight in each class. Compare each positive case with each negative one. Count 1 if the positive scores higher, ½ for a tie and 0 otherwise. AUC is the mean of those values weighted by the product of the two case weights. If both pipelines give the same comparison for every pair, they give the same AUC. If any change, recompute or bound the mean and compare it with 0.92. Until grounds for the bound are available, the training result leaves that performance question open.

