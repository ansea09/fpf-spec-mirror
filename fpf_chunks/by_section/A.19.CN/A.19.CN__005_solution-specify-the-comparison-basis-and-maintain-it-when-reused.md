---
chunk_kind: "child"
pattern_id: "A.19.CN"
pattern_title: "CN-frame: Specify and Maintain Comparability and Normalization"
section_id: "A.19.CN:4"
section_title: "Solution — Specify the comparison basis and maintain it when reused"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CN/A.19.CN__005_solution-specify-the-comparison-basis-and-maintain-it-when-reused.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.19.CN — CN-frame: Specify and Maintain Comparability and Normalization"
  - "A.19.CN:4 — Solution — Specify the comparison basis and maintain it when reused"
line_start: 42749
line_end: 42844
dependencies:
  - "A.10"
  - "A.19"
  - "A.6.1"
  - "C.16"
  - "F.9"
  - "G.0"
keywords:
  - "CN-Spec"
  - "CN-frame"
  - "RSG admission hooks"
  - "SCR/RSCR harness"
  - "WLNK discipline"
  - "chart"
  - "comparability modes"
  - "conformance checklist"
  - "indicator policy refs"
  - "loss evidence"
  - "maintained editions"
  - "normalization refs"
  - "optional CL"
  - "semantic relations"
  - "separate use claims"
  - "Γ-fold governance"
---

### A.19.CN:4 - Solution — Specify the comparison basis and maintain it when reused

#### A.19.CN:4.1 - The **CN‑Spec** (comparability and normalization specification)

Start with the two results to compare or the comparison you want to make. Work back to the objects, events and conditions each value must describe. Trace how each value was obtained or would be assigned. For summaries, check which observations enter each one and how missing observations are treated. Where the bases differ, establish a common basis that preserves the distinction you need or keep the results separate. For latency, place both pairs of start and finish events on a request’s path (§8.2). If only one of the two intervals includes the return trip, obtain comparable endpoints or keep the durations separate. Include requests without a reply in this check. For an evaluation use the corresponding assessment rules. A **CN‑frame** is described by a notation-free specification. The specification names the bearer and the boundary within which its readings may be compared:

```
CN‑Spec {
  name              : CN‑frameName
  edition           : <edition>
  bearer_ref        : <evaluated bearer or bearer kind>
  characteristic_space_ref : <CharacteristicSpaceRef>
  characteristicSpaceDescriptionRef? : <U.EpistemeRef to the exact defining/description episteme>  // required for UNM and UINDM
  scope_ref?        : <ClaimScopeRef>
  window?           : <qualification interval>
  reference_or_comparison_basis : <corpus, baseline, reference state, or declared comparison set>
  cs_basis          : [{
    slot_id         : <tech-token>,
    characteristic  : <Characteristic defined under A.17>,
    scale           : { type: nominal|ordinal|interval|ratio, unit?: <measurement unit under A.18/C.16>, bounds?: <…> },
    polarity?       : <preference rule when ranking desirability; e.g. up, down or target-range>,
    // if needed: missingness?, admissible_domain? (MM‑CHR-consistent metadata)
  }]
  chart             : { reference_state, coordinate_patch, measurement_protocol_ref?, value_ascription_basis? }
  normalization?    : {
    UNM_id?,
    methods: [NormalizationMethodId],
    instances?: [NormalizationMethodInstanceId],  // identify each instance used
    method_descriptions: [NormalizationMethodDescriptionRef],
    admissible_reparameterizations,
    invariants,  // state what is preserved and what is lost
    fix?: <NormalizationFixSpec>  // when a class representative is needed
  }
  comparability     : { mode ∈ {coordinatewise, normalization-based}, minimal_evidence }
  intended_use      : <claim, comparison, admission, or aggregation use>
  indicator_policy? : { IndicatorChoicePolicyRef, scope, edition }
  acceptance        : { checklist_for_admission, window?, evidence_anchors }
  aggregation?      : { Γ_fold, selected WLNK/COMM/LOC/MONO claims, time_policy }
  alignment?        : { semantic_uses?: <Bridges and separate bounded-use claims under §4.3>, plane_relation_refs?: <applicable plane relations> }
  maintenance?      : { responsibility, DRR_links?, applicable_deprecation_arrangement }
}
```

**Reading:** the CN-frame is the selected characteristic space and chart for the declared bearer or bearer kind and intended use. When `bearer_ref` identifies a kind to delimit the candidate bearers, the specification applies to readings about members of that kind. Each reading retains the individual subject or participant tuple required by its Characteristic under A.19. Apply the admission and comparison conditions to the actual operand pair.

The normalization block is needed for normalization-based comparison; coordinatewise comparison can omit it. Add maintenance arrangements when the specification is retained for later reuse or maintained as a shared edition. `CN‑Spec` fixes the editions, comparison basis, qualifying scope/window and admission evidence needed by that use, with normalization references and aggregation choices when used. A.19.UNM defines normalization semantics, A.19.UINDM defines indicatorization, C.16 supplies measurement grounds, and G.0 supplies the applicable admission conditions. A `Γ_fold` cites its law and applicability basis. Its property codes express only the claims needed by this use; A.9 supplies an unresolved law choice or property check, while ULSAM retains the CHR fold and admissibility rules.

The space reference selects the space itself. Add `characteristicSpaceDescriptionRef` when the selected use needs one definition or description edition; UNM and UINDM require this pin for their applications. Resolve the pair under A.19:5.1.1.1 and check that the description supplies the basis of that same space. An unchanged space may have a different description episteme, and a changed basis may require a different space even when the description retains its familiar title.

**How far back must I go to compare again?** Recover the comparison now wanted. What has changed in the measured property, the observation, the conversion or the preference? Could two sets of original observations agree on the retained values yet give different answers to the new comparison? If so, trace both sets forward to the first operation that erased the distinction. Recover enough of its inputs or use other evidence for those observations. A fresh measurement can answer a new comparison. To establish a past value from it you also need grounds linking the two occasions. If at least one set fits and all give the same comparison, carry that conclusion forward on those grounds. The original values can still be unknown. If preferences do not settle the exchange between properties, keep their separate readings available.

**Did the change occur before or after the calculation?** To reuse a difference, substitute the new readings at its two ends. The same [positive affine conversion](https://fpf.tools/A.18:4.2) at both ends of every pair multiplies all differences by the same positive factor. Their order survives. A strictly increasing conversion by itself preserves the order of the endpoints. It can stretch one part of the Scale more than another. If the same old difference can then have different values, recover the endpoints or establish bounds sufficient for the comparison. For a revised calibration, include the uncertainty shared by the readings ([C.16.IR §4.3](https://fpf.tools/C.16.IR:4.3)).

**Mechanism references.** `UNM_id` identifies the admitted normalization mechanism. `NormalizationMethodId` and `NormalizationMethodInstanceId` retain the meanings declared by A.19.UNM. Check the grounds for using that instance under CC‑A19.D1‑11. CN‑Spec neither redefines those terms nor implies transport or a cross-local relation.

**L‑CN‑Spec‑NORM‑IDs (by reference).** Cite the normalization identifiers defined by A.19.UNM.

#### A.19.CN:4.2 - CN-frame registry and conditional independent certification

First identify whether the receiving claim or applicable control requires independent certification of this CN-Spec edition or admission basis. When it does, the holder certifying it must not have authored or materially selected that basis. Include relevant earlier authoring whose content the certified basis retains. Renaming an assignment or waiting until an authoring assignment ends does not satisfy this condition.

Recover the relevant holders, Work, edition, grounds and history under A.2.1 and A.2.7. An overlapping appointment can satisfy a non-self-certification rule when different eligible holders did the work. Apply any additional independence rule to the judgement it requires. Who reached it, and could a supplied answer or prior selection have determined it? Grounds and routine calculations may be shared to the extent the rule allows. Separately establish who may issue the disposition and what was actually issued for this edition and scope. An applicable certificate can settle a question about the disposition already issued. A required fact about a participant’s work remains open when the evidence does not establish it.

When no independent-certification claim or control applies, an adequately grounded comparison made by a single assessor can remain explicitly uncertified. Its measurement, comparison and reliance requirements still apply.

One named registry edition may publish the CN-frame's names, editions, characteristic-space and bearer references, the maintenance assignment, and the deprecation relation. When certification affects the receiving use, it also makes the applicable control, relied-on edition, certification result and supporting references recoverable. Distinguish:

* an adequate comparison for the named use with independent certification not required and no such claim made;
* a certification with an established disposition for the edition and scope, supported by the participation, independence, authority and examination conditions that the control requires;
* a required condition that is unmet or unresolved, with its consequence for the dependent use under the applicable control.

These are different conclusions, not interchangeable registry labels. The registry helps discovery and currentness; it supplies no missing comparison, independence or certification evidence. A changed comparison basis reopens only the certification and receiving conclusions that rely on that change. A display-only registry change does not reopen them.

#### A.19.CN:4.3 - **Bridges between local meanings**

When a comparison or reuse needs a semantic correspondence or difference between two F.17 local senses, test the F.9 predicate. Cite a Bridge only when it obtains; otherwise retain the F.9 exit and its reason. A use that needs an absent or unresolved correspondence remains unsupported. A coordinate mapping or plane relation keeps its own grounds. A compact account may show an obtaining Bridge and its separate bounded-use claim together:

```
Bridge: <obtaining occurrence between exact source and receiving F.17 cells>
  predicate_profile: <relation kind, endpoint readings and obtaining condition>
BoundedUseClaim:
  applicable_use: <the receiving comparison, admission or aggregation>
  direction: <source-to-receiving use>
  correspondence_rule: <how the local claims are used together>
  tolerated_loss: <declared limit for this use>
  polarity: affirmative | negative
  grounds: <kept/lost distinctions and other support or counterevidence>
  coordinate_transform?: <separately justified pullback, pushforward, re-scaling, re-binning, etc.>
  plane_relation_ref?: <only when a separately defined plane relation obtains>
  reliance_ref?: <required reliance judgement for this use>
  assurance_ref?: <result for a current named assurance claim>
  extra_guards?: {additional evidence, required review, or an authorized exception within its applicable scope}
```

The Bridge is only the sense relation. The separate C.2.1 claim states whether it suits the named use, direction, rule and tolerated loss. For reliance on an affirmative claim, obtain or reuse the A.10 disposition required by F.9:4.2; a negative or unresolved claim supplies no positive use basis. Add a B.3 result only for a current named assurance claim. Matching names establish no Bridge, and a reverse use needs its own justified direction. B.3 determines any assurance consequence under the selected argument or model; CN-Spec may state additional receiving-use conditions. To exhibit one case admitted under both schemes, find a corresponding pair that passes both tests. To carry admission across for every case, establish coverage of the admitted sources in scope and show that the correspondence used cannot take one to a failing target. A missing match leaves that transfer unsupported (§8.4.3).

