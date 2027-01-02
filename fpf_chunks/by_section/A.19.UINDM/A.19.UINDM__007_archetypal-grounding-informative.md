---
chunk_kind: "child"
pattern_id: "A.19.UINDM"
pattern_title: "Indicatorization: Select Indicators Under a Declared Policy"
section_id: "A.19.UINDM:5"
section_title: "Archetypal Grounding (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.UINDM/A.19.UINDM__007_archetypal-grounding-informative.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.19.UINDM — Indicatorization: Select Indicators Under a Declared Policy"
  - "A.19.UINDM:5 — Archetypal Grounding (informative)"
line_start: 44310
line_end: 44344
dependencies:
keywords:
  - "CHR suite stage indicatorize"
  - "CN-Spec.indicator_policy"
  - "IndicatorChoicePolicy"
  - "indicator set"
  - "indicatorization"
  - "tri-state admissibility (pass\\"
---

### A.19.UINDM:5 - Archetypal Grounding (informative)

#### A.19.UINDM:5.1 - Tell

Resolve the policy for this use against the declared basis (§4.1). The result identifies positions. A projection to those positions retains their values and Scale meanings.

If attribution matters, distinguish who chose the policy for this use, who approved it if approval was needed, and who applied it. Trace the choice to the plan, settings or act that selected the policy. Compare these and any approval with the edition and arguments actually used (§4.1, Audit). The calculation record alone may leave the choice unattributed. A manager may specify the weekly report and a program may select its columns. Before passing on just the projection, vary omitted values together over admissible profiles that agree on the projection. With the other evidence the recipient can use held fixed, could that change what they can conclude, justify or report (§4.2), or which method they can choose or develop next? If so, use A.19.CHR:4.5.1 to locate where that distinction disappears. Check that the profiles really are possible. In §5.4, for instance, the two temperatures describe the same reading in different units.

#### A.19.UINDM:5.2 - Show (U.System) — cross‑unit engineering dashboard

A program manager maintains a `DeclaredCharacteristicSpace` for manufacturing sites, including ~30 characteristics (quality, safety, cost, throughput, sustainability). Which readings belong on the weekly executive dashboard? Look up the indicator policy for that use and resolve each selection to a position and its Scale. A missing weekly observation raises a different question: what does the policy allow the manager to report about that position?

* The CN‑Spec’s `indicator_policy` for the “weekly executive dashboard” selects a subset:
  `{DefectRate, IncidentRate, UnitCost, LeadTime, EnergyPerUnit, OnTimeDelivery}`.
* In this example each named Characteristic has one basis position. UINDM resolves the six names to those positions and returns S; each position retains its original Scale.
* One site lacks reliable incident reporting for the last week. This example's evidence-gated policy permits retaining the fixed six-position set under `degrade`, with that gap explicit. IndicatorizeEligibility therefore returns `degrade`, and the audit retains the effective MinimalEvidence and edition pins. The selected IncidentRate position supplies no missing value; a downstream comparison depending on that value follows its own insufficient-evidence rule.

Downstream mechanisms can now be held to the invariant: **they may only score/compare/select using the declared indicator profile (or abstain/degrade).** This avoids “dashboard drift” where different teams silently score on different subsets.

#### A.19.UINDM:5.3 - Show (U.Episteme) — robust evaluation across environments

A research lead wants indicators for model robustness under distribution shift (different hospitals, sensors, geographies).

* The declared characteristic-space basis includes many candidate metrics (accuracy slices, calibration, subgroup error, OOD detection quality).
* The indicator choice policy is “invariance-driven”: prefer indicators whose meanings remain applicable across the selected environments; deprioritize proxies with an established environment-sensitive interpretation. Trace how a case enters a subgroup and how its outcome becomes known at each site. If one site follows up only flagged cases, distinguish errors among those cases from errors in the whole subgroup. Check which cases enter the denominator and what grounds, if any, support an estimate for cases without follow-up. For example, a constructed policy retains subgroup-error positions only when the subgroup definition, target label and error criterion match the intended comparison in each environment.
* UINDM returns the positions resolved by that policy. An unresolved choice between different position sets yields no selection. Once the positions are resolved, insufficient evidence follows the declared degrade/abstain rule. Keeping the same error definition does not establish stable model performance under distribution shift; the later evaluation needs the values and evidence for that claim.

#### A.19.UINDM:5.4 - One Characteristic at two Scale positions

Let the space declaration `CS7` have ordered positions `i1=(Temperature, Celsius)` and `i2=(Temperature, kelvin)`, followed by an unrelated cost position. A state contains `x_i1=20 °C` and `x_i2=293.15 K`. The policy “select Celsius temperature” returns `S={i1}`. The all-matches policy “all Temperature positions” returns `{i1,i2}`, with `x|_S` in the original order and both Scale meanings retained. UINDM converts neither value. This use retains the reference to CS7 and a separate `characteristicSpaceDescriptionRef` to the episteme defining that basis.

For the first policy, a separately admitted USCM scoring use can read the Celsius value under its declared method `g_C(c)=(c-0)/(40-0)` on Celsius interval `[0,40]`, returning `0.5` at 20. The interval endpoints are part of this illustrative scoring declaration. Supplying 293.15 as though it were Celsius violates that method's input basis; a TemperatureRef alone would not reveal the error. All-matches selection requires a receiving method that accepts those two Scale-specific positions, or a narrower selection; it is not a universal default.

Suppose a different space `CS8` reverses these two positions. Select CS8 and its description episteme, preserving CS7, its description and the earlier result. Resolving “Celsius temperature” now selects its CS8-local position i2. Reusing CS7's naked integer 1 would select kelvin and is invalid. If the policy says “Temperature” and supplies no rule for the two matches, return its unresolved/abstain disposition. A missing indicator policy retains the defined abstain result, and evidence gating still applies only when the selected policy requires it.

