---
chunk_kind: "child"
pattern_id: "C.21"
pattern_title: "Field Health & Structure (Discipline-CHR)"
section_id: "C.21:4"
section_title: "Solution — Discipline Health Characterisation (DHC)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.21/C.21__006_solution-discipline-health-characterisation-dhc.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.21 — Field Health & Structure (Discipline-CHR)"
  - "C.21:4 — Solution — Discipline Health Characterisation (DHC)"
line_start: 71921
line_end: 72007
dependencies:
  - "A.10"
  - "A.17-A.18"
  - "A.19"
  - "A.2.6"
  - "B.3"
  - "C.16"
  - "C.2"
  - "C.2.1"
  - "C.20"
  - "E.24.PUB"
  - "F.9"
  - "G.0"
  - "G.10"
  - "G.11"
  - "G.12"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.9"
keywords:
  - "alignment"
  - "discipline"
  - "disruption"
  - "diversity"
  - "evidence resolution"
  - "field health"
  - "formal recognition"
  - "practice adoption"
  - "reproducibility"
  - "standardisation"
---

### C.21:4 - Solution — Discipline Health Characterisation (DHC)

#### C.21:4.0 - The objects used by DHC

“DHC” names this vocabulary and method of use.

| Object | What it is | What it is not |
| --- | --- | --- |
| DHC Characteristic and Scale declarations | Exact A.17 Characteristic and A.18 Scale definitions, with Unit and polarity when applicable. | A dashboard field or a health verdict. |
| `DHCDefinitionSet` when a reusable selection is needed | One C.2.1 episteme about the already identified discipline. Its ClaimGraph states the intended use and selects exact Characteristic, Scale, Unit, and measurement-definition editions. | A slot-set kind, the discipline, or a publication. Ordinary one-coordinate use needs no such episteme. |
| `DHCMethodRef.edition` | The existing C.16 measurement-definition value for one Characteristic and Scale. It resolves the exact `U.Method`, any `U.MethodDescription` edition, model, calibration basis, uncertainty treatment, construction, and time or population policy used by the reading. | The Method, MethodDescription, measurement Work, or result. |
| DHC coordinate result | A C.16 measurement result and, when persisted as a claim, one C.2.1 result episteme about the discipline. | A time-series publication, dashboard row, or acceptance decision. |
| `DHCSeries` when repeated use needs one | One C.2.1 episteme whose EntityOfConcern is the discipline and whose ClaimGraph orders exact coordinate-result episteme refs by window under one intended use, ClaimScope, comparison basis, and definition basis. Changed claim content identifies another episteme; historical continuation is tested separately under C.2.1's applicable edition rule. | A publication occurrence, form, carrier, table, or the Work that assembled it. |
| dashboard row or slice | A C.29 or G.12 representation over exact result or series refs. | The result, evidence, series episteme, publication, or discipline. |
| publication occurrence | An obtaining E.24.PUB availability relation among one selected episteme edition, audience declaration, bounded-use declaration, form, carrier, and availability interval. | Rendering, upload, release, measurement, or series-assembly Work. |

Rendering, measuring, assembling a series, uploading, and maintaining availability may each be Work when performed. A work record or carrier does not make that Work occur.

#### C.21:4.0a - One replay basis for every persisted coordinate

Every persisted, compared, aggregated or published C.16 measurement coordinate makes the following values recoverable. This is a field group, not another public kind. An ordinary non-measurement health claim retains its own support; writing or publishing it does not create a measurement chain:

`DHCReplayBasis := <DisciplineRef, IntendedUse, ClaimScopeRef, ComparisonBasis, CharacteristicRef.edition, ScaleRef.edition, UnitRef.edition?, DHCMethodRef.edition, MethodRef, MethodDescriptionRef.edition?, MeasurementModelRef.edition?, CalibrationBasisRef?, TimeOrPopulationBasis, DHCDefinitionSetRef.edition?, TargetSliceRef?, DistanceDefRef.edition?>`

- `DHCMethodRef.edition` resolves the same Characteristic, Scale, Method, MethodDescription, model, calibration, and uncertainty semantics named by the active fields. A mismatch is not repaired by choosing one field as “primary.”
- `DHCDefinitionSetRef.edition` appears only when a named reusable definition selection exists.
- `TargetSliceRef` appears only when the named computation or publication consumes an A.2.6 selection. Every selected slice must be shown to belong to, or otherwise be covered by, the authoritative `ClaimScope`; the slice never substitutes for that scope.
- `DistanceDefRef.edition` appears only when the Scale comparison or target-distance rule uses a separately declared distance.
- Evidence paths, lane tags, currentness, assurance, acceptance, public names, and publication refs are added only when the receiving use consumes those separate results.

#### C.21:4.1 - Portable Characteristics

Each bullet below names one exact Characteristic and Scale family. A DHC use selects only the coordinates needed by its question.

1. **ReproducibilityRate** — ratio in `[0,1]`, Unit `replicated_claims/tested_claims`, for a nonempty tested population. Identify which claims were actually tested and how they entered the denominator. If several teams tried the same claim, say which results suffice to count it once. Declare the protocol, independent-team condition, source corpus or cohort and time window. A higher ratio means a greater share replicated among the claims tested. An estimate for a wider population also needs grounds for extending the result to the untested claims. To find teams that reproduced a body of work, turn the question around. Hold the team fixed across the claims, recover its preparation and help, and count the teams passing the stated test for that body of work. For a future assignment, trace what each success required. Will the same help, skills and conditions be available? Check that the team could undertake the required replications together within the agreed limits. A team may have used the same allowance on separate occasions. If only the success count per claim survives, [C.2.2 §4.3.1](https://fpf.tools/C.2.2:4.3.1) gives the possible and guaranteed numbers meeting a threshold and the further information needed to nominate a team. That calculation requires a common set of teams and tests with binary outcomes. An unattempted replication can leave the outcome open.

2. **FormalRecognitionStatus** — nominal by default. Values such as `none`, `draft`, `approved`, `withdrawn`, or another lifecycle vocabulary belong to one named standards body and exact status scheme. Use an ordinal only when that scheme itself supplies a lawful order. There is no general `de facto < de jure` ladder and no default health polarity.

3. **PracticeAdoptionRate** — ratio in `[0,1]`, Unit `adopting_units/eligible_units`, for a nonempty eligible population. Identify the eligible units and state which units enter each reported denominator. Give the adoption criterion, window and treatment of partial adoption. With incomplete observations, distinguish confirmed adopters, confirmed non-adopters and units whose status is unknown. A rate calculated over respondents answers a question about those respondents. To estimate adoption across the eligible population, account for how units were observed and what is known about the others. For a threshold of `t` adopters, count confirmed adopters `a` and unresolved units `u`. The threshold holds if `a ≥ t` and fails if `a + u < t`. Otherwise both answers remain possible if the unresolved statuses are unrestricted. When recovering statuses, update both bounds after each inquiry. A bound or a shared constraint can settle the threshold before all statuses are known. If that was the whole request, stop. Check any other required conclusion or observation separately.

4. **AlignmentDensity** — ratio; Unit `obtaining_relations/100_compared_cells`. For `c > 0` compared F.17 cells and `r` distinct obtaining directed F.9 relations in that set use `100r/c`. For each counted relation, state its orientation and admitted-use qualifier; keep observed loss in its evidence account, separate from any bounded-use claim under section 4.2. Count the directed relations themselves, not directions of use (F.9 §4). A higher value means more such relations per 100 cells. A receiving policy can select a subset for a particular use (G.7). Report that selection separately. Any preferred health band needs a receiving criterion, using G.4 when formal acceptance is selected.

5. **DisruptionBalance** — interval reading over one exact disruption/consolidation method and corpus. A receiving use may select target-is-best polarity with an explicit target band and distance rule. The raw reading supplies no preferred band; use G.4 when formal acceptance is required.

6. **EvidenceUnitResolution** — ordinal, compare-only, under one exact segmentation scheme whose levels are nested, for example `artifact < section < claim < subclaim`. Higher means a finer addressable unit under that scheme. It does not say how many claims an artifact contains or how densely claims are supported.

7. **ClaimsPerArtifact** — ratio; Unit `claims/artifact`, with exact claim segmentation and nonempty artifact population. It measures claim breadth or packing, not support density. Declare a target band when the use needs one; no universal monotone health polarity applies.

8. **SupportAnchorsPerClaim** — ratio; Unit `anchors/claim`, with exact anchor admissibility and segmentation into a nonempty set of claims. It measures support-anchor density, not claim size. For coverage of a finite set, count the distinct claims in scope reached by admissible anchors. Every claim has at least one if and only if that count equals the number of claims in scope. Extra anchors on one claim can raise the average while leaving others without any (§6.2). It has no universal monotone health polarity.

9. **TraditionShareEntropy** — How uncertain is the tradition of one randomly selected contribution? For mutually exclusive, exhaustive categories with shares `pᵢ`, average the information `−log₂ pᵢ` over the draw. This gives Shannon entropy `−Σ pᵢ log₂ pᵢ` bits over positive shares. For a fraction of the maximum divide by `log₂ K` for a fixed set of `K > 1` categories. Hold the population definition, categories, log base and normalization fixed. Higher entropy means greater dispersion on that scale.

10. **TraditionShareConcentration** — How often will two independent draws from the same distribution come from the same tradition? They both come from category `i` with probability `pᵢ²`. Sum over the disjoint possibilities for a match to obtain the Herfindahl–Hirschman index `HHI = Σ pᵢ²`. Its complement `1 − HHI` measures the probability of different traditions. Name the chosen Scale and direction. An alternative concentration measure needs its own definition. A preferred band for either question and a rule for comparing answers across measures require separate grounds.

    A large share contributes quadratically to matches. A very small share contributes little to matches but can have high information per occurrence. In fact both HHI and entropy can rise. Take shares `a > 2b > 0` and an empty category. Move `2ε < b` from the smaller share, half to the larger and half to the empty category. Expanding the squares gives an increase of `2ε(a − 2b) + 6ε²`. The changes in entropy from the two occupied categories are bounded in magnitude by a constant times `ε` for sufficiently small transfers, since their slopes stay finite. The gain `−ε log₂ ε` from the new category then outweighs both. See §6.4 for a finite change.

#### C.21:4.1a - Engineering-grade extension Characteristics

A discipline-health use may add these coordinates when its question needs them. They do not become evidence, assurance, gate, release, Work, or project-authority results.

11. **EngineeringClaimJustificationRecoverability** — ordinal, polarity higher-is-more-recoverable. It asks whether the exact construction, source, model, lens, or relation carrying an engineering claim's force can be recovered for the intended use. Start with what the engineer has to establish. Trace the stated justification in the material available to the intended reader. Fix the preparation and conventions the engineer can rely on. Reconstruct each inference from those and the available material. Identify any premise or step you had to supply. If the material admits different readings of the stated justification, report what follows on all of them and what remains unsettled. Failure to find a step alone does not show that it is unavailable. A different argument can justify the same conclusion without recovering the one under review. Cite the direct pattern and rule and say how much of the argument that reader could recover.

12. **SemioSubstitutionPressure** — ordinal or ratio as separately declared, polarity lower-is-less-substitution-pressure. It asks how often a representation, fluent wording, record, dashboard, view or source chain is mistaken for its engineering subject, relation or claim. Choose occasions independently of reported mistakes. For each occasion, compare what the representation establishes with the inference actually drawn. To assess unaided judgement, recover the response before any hint. For ordinary use include the help available then. Check the grounds the practitioner actually used, including independent sources. For a rate, count established substitutions under the declared rule and give the denominator. Keep unclear cases unresolved (§4.1, item 3). Wording alone can show a risk.

When either extension is active, explain the claim kind or use boundary and the direct pattern or rule that supports the reading. Include a limit, prohibited use or reopen condition when it changes how the result may be used.

#### C.21:4.2 - Comparison and legality rules

1. **Direct same-semantics comparison.** Compare readings under the same Characteristic and compatible Scale semantics and scope. Measured readings also retain C.16's applicable measurement-definition, model, calibration, Unit and time or population conditions. State the basis used; different source labels or editions alone require no Bridge. For a claim about the whole field based on part of it, give the sampling or measurement assumptions that support the extension, or show that at least one account of the population fits the records and report what holds for every such account. Vary eligibility and outcome together when they depend on the same facts (G.12 §4.2). Restricting a report to the observed population changes the population it describes. A new observation may settle an answer under the existing model. For strict model refinement under B.5.MR, the new model must preserve the earlier assertions under the shared interpretation, admit at least one possible case and exclude an answer the earlier model allowed for the same inquiry.
2. **Cross-local comparison.** When a comparison relies on a semantic relation between distinct F.17 local senses, cite the exact obtaining F.9 Bridge only after its predicate and dependencies hold. Keep its separate C.2.1 bounded-use claim, with the use, direction, correspondence rule, permitted-loss tolerance, and polarity, distinct from observed loss and current reliance. To rely on this relation for the comparison, establish an affirmative claim for that use. Follow F.9's A.10 reliance branch or, for a named assurance claim, its B.3 branch for the same bounded use. If the assurance use requires an R adjustment, cite the applicable domain model and keep the adjustment in that use's AssuranceResult. The relation supplies none of ClaimScope, measurement, comparison, or acceptance semantics.
3. **Reference-plane crossing.** When a reading is used across distinct world, concept, or episteme planes, cite the exact crossing basis. Any R adjustment follows the named assurance-use and domain-model condition in rule 2. A dashboard row or source label does not establish the crossing.
4. **Cross-scale transformation.** A conversion, normalization, distance, or aggregate names its exact Method, Scale, legal operation, and loss or uncertainty. No common scale is inferred from similar labels.
5. **Freshness.** A persisted or reused coordinate carries its observation window and applicable currentness rule. Staleness leads to the receiving pattern's degrade, abstain, or reopen result; it does not rewrite the historical measurement.
6. **Target bands.** “Target-is-best” is not “higher-is-better.” A comparison to a band uses an explicit distance-to-band rule and keeps the receiving acceptance criterion separate from the raw reading.

**Did practice change within the field?** A pooled rate can rise when work shifts toward traditions with higher rates. Split the eligible work into disjoint groups covering the field under the same definitions in both periods. Write the pooled rate in each period as the sum of the group rates multiplied by their shares of the denominator. To ask how the later rates would fare on the earlier mix, weight both sets of rates by the earlier shares. The difference is the contribution of changing rates on that mix. The remaining difference comes from changing the shares at the later rates. To establish a change in the practice of the same units, follow them across the two periods or bound the change despite membership differences. A group with a positive reference share and no later observation leaves the first comparison open unless other evidence or a bound suffices.

If the decision concerns the field as it now operates, retain the effect of the changed mix. If it concerns where the exchange between knowledge and practice broke down, locate which work stopped drawing on a claim or stopped returning evidence for its revision ([C.20 §4.5](https://fpf.tools/C.20:4.5)). Neither rate comparison identifies a cause.

| Scale family | Lawful ordinary operations | Prohibited shortcut |
| --- | --- | --- |
| nominal status | equality, membership, mode when justified | lifecycle ranking or arithmetic without an ordered scheme |
| ordinal resolution | order, median or mode where meaningful | mean, ratio, or affine arithmetic |
| ratio rate or density | operations allowed by its exact Scale and Unit | unit mixing or comparison across changed construction |
| interval balance | differences and target distance under its exact rule | ratios or silent target-band polarity |
| entropy and concentration | operations under their own definitions | treating entropy and HHI as interchangeable or assuming their changes always have opposite signs |

