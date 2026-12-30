---
chunk_kind: "child"
pattern_id: "A.19.CN"
pattern_title: "CN-frame: Specify and Maintain Comparability and Normalization"
section_id: "A.19.CN:8"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CN/A.19.CN__009_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.19.CN — CN-frame: Specify and Maintain Comparability and Normalization"
  - "A.19.CN:8 — Archetypal Grounding"
line_start: 42178
line_end: 42317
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

### A.19.CN:8 - Archetypal Grounding

On the welding line, we need to distinguish a difference in physical porosity from a difference in grey-level calibration. Which measurements go into a porosity estimate comparable across welds?

> For coordinate normalization identify the A.19.UNM method and instance and the backing required by C.16. Distinguish the work that produces the estimate to be compared.

#### A.19.CN:8.1 - **Industrial line** — *Weld‑quality CN‑frame* (`AssemblyLine_2026`)

* `cs_basis`: *BeadWidth\[mm] (target 6.0±0.2)*, *Porosity\[ppm] (↓)*, *SeamRate\[1/min] (↑ until limit)*
* `chart`: reference jig, fixture ID, torch type; `MethodDescription#Weld_MIG_v3`
* `measurement`: apply the affine gray-level calibration within its validated range. Recompute porosity using the correspondingly calibrated pore criterion. For each weld keep the inspected region and denominator fixed when recalculating. Across welds apply the same rules for selecting the region and forming the denominator. Carry the allowed calibration errors through the pore test, applying a shared correction together wherever the model requires it. For the 500 ppm limit below, an upper bound of 500 suffices for the porosity condition. To disprove a guarantee, exhibit an admissible result above 500. A loose upper bound above 500 leaves the question open.
* `comparability`: compare the recomputed values coordinatewise on the common chart.
* `aggregation`: a minimum bound only for a declared bottleneck quality model; commutative count addition only for disjoint contributions; time = per-shift histograms
* **RSG hook.** This frame lets the evaluator compare bead width with its width tolerance and calibrated porosity with its porosity limit for the same seam. To evaluate `WelderRole.Ready`, recover the actual holder, the assigned role, its readiness rule and which welds that rule admits as evidence for this decision. If an identified operator made this seam under the required conditions and the rule accepts that single demonstration at 6.0 ± 0.2 mm and at most 500 ppm, its compliant readings satisfy that condition. If the order concerns several operating conditions, establish the coverage the rule requires.

#### A.19.CN:8.2 - **Software/SRE line** — *Latency CN‑frame* (`SRE_Prod_Cluster_EU_2026`)

* `cs_basis`: *P50Latency\[ms] (↓)*, *P99Latency\[ms] (↓)*, *Load\[req/s]*
* `chart`: client vantage, trace sampler v4; `MethodDescription#HTTP_probe_v4`
* Before comparing a client end-to-end reading with a server processing reading, resolve their Characteristic and observation basis. Both may use ms yet answer different questions. Keep separate coordinates or obtain readings for the same declared characteristic and basis; a unit conversion alone cannot supply that match.
* `measurement`: convert the start and finish of each request to the calibrated time scale, then subtract to obtain client latency in milliseconds. A common correction of the form `t_corrected = a × t + b` with `a > 0` multiplies each duration by the same factor and preserves their order. For a varying clock rate, recompute the latencies before finding P50 and P99. For example, if recorded times 0, 2 and 3 map to 0, 1 and 3 ms, consecutive durations of 2 and 1 become 1 and 2 ms.
* `comparability`: compare the percentiles coordinatewise on the common chart. For the same percentile reported in seconds, use the declared UNM instance to convert seconds to milliseconds.
* `aggregation`: use a max-of-mins latency fold only when the declared service model justifies it; a WLNK bound needs its own bottleneck model. Neither follows from latency percentiles alone.
* **RSG hook.** The client-side P99 reading can settle the named service-level condition over its admission window. Apply it to `DeployerRole.Active` only through the applicable role-state rule, for the holder and the service it covers. Establish that the particular assignment is in force at the relevant time and that its state predicate holds. The rule determines any further conditions for the transition.

#### A.19.CN:8.3 - **Clinical/episteme line** — *Trial‑outcome CN‑frame* (`Cardio_2026`)

* cs_basis:
  - slot_id: ΔBP
    characteristic: BloodPressureChange
    scale: { type: ratio, unit: mmHg }
    polarity: down
  - slot_id: AdverseRate
    characteristic: AdverseEventRate
    scale: { type: ratio, unit: "%" }
    polarity: down
  - slot_id: Age
    characteristic: Age
    scale: { type: ratio, unit: years }
    polarity: none
* `chart`: cohort definition; `MethodDescription#TrialProtocol_v5`
* `chart` for comparison — estimate the same ΔBP contrast for the same target population under the declared covariates and propensity-score adjustment assumptions. Keep the residual limits visible. Case-mix adjustment needs the observations from which the contrast is estimated.
* `comparability`: compare supported estimates **coordinatewise** on the common chart. Use UNM only for a declared conversion of individual Coordinates.
* `aggregation`: recombine subcohorts only under the declared population and weighting model; select the law or supported bound for each named safety outcome under its own justified dependency model.
* **RSG hook**: evidence-use validation of an admission requires CN-frame acceptance. A named assurance claim uses B.3 and the relation or bounded-use evidence its argument needs; CL may summarize that evidence but supplies no automatic assurance result.

#### A.19.CN:8.4 - Worked mini-schemas (entity and relation mixtures across CN-frames, informative)

The three small schemas below show an operations use, an assurance use, and an alignment use. They are explanatory representations, not storage requirements. Each keeps the bearer, system-role kind and assignment, measurement or evaluation result, source-local relation, and evidence use distinct.

##### A.19.CN:8.4.1 - Operations CN‑frame — runtime gating and enactment

May this holder start the work now? The entry rule tells you which assignment and state matter and when they must obtain. Look for the actual assignment under its declaring species and a state assessment that covers the required time. To report work already performed, identify its performer and enactment from that occurrence.

_Entity graph view:_

```
System ── classifiedAs ──> SystemRoleKind
System + SystemRoleKind ── obtaining assignment predicate of its declared species ──> SystemRoleAssignment
Entry check ── tests assignment coverage ──> required scope and window
Role-state graph ── lists ──> State
Checklist ── tested by evaluation Work ──> StateAssertion
Work ── performed by ──> performer System
Work ── enacts ──> Method
```

The System is classified under the local system-role kind and participates in the obtaining assignment used by this RSG account.

An asserted evaluation or operational Work additionally needs the complete A.13 core: the performing System, local agential-role kind and its membership criterion, and an obtaining assignment of its declared direct species for the relevant scope and time. A.15.1 independently admits the Work; F.6 applies afterward only when precise assignment-bound attribution is needed. The schema abbreviates these grounds; its arrows do not establish them.

A role-state graph lists states such as Ready, Waiting, or Degraded. Evaluation applies the state checklist and supports a StateAssertion. In this gating use, operational enactment requires an admissible assertion that an enactable state obtains; the Work, Method, assignment, and result remain different objects.

_Relational stub:_

| Table | Key columns (essential) |
|---|---|
| **ROLE_ASSIGNMENT** | `RA_ID`; `HOLDER_SYSTEM_ID`; `SYSTEM_ROLE_KIND_ID`; `REFERENCE_SCHEME_ID`; `SCOPE_REF?`; `WINDOW_FROM`; `WINDOW_TO` |
| **RCS_SNAPSHOT** | `SNAP_ID`; `RA_ID`; `WINDOW_FROM`; `WINDOW_TO`; `CHAR_ID`; `VALUE`; `UNIT?`; `SCALE_TYPE`; `RESULT_REF` |
| **RSG_STATE** | `STATE_ID`; `SYSTEM_ROLE_KIND_ID`; `NAME`; `ENACTABLE` |
| **CHECKLIST** | `CHK_ID`; `STATE_ID`; `PREDICATE_TYPE`; `PREDICATE_SPEC` |
| **STATE_ASSERTION** | `SA_ID`; `RA_ID`; `STATE_ID`; `CHK_ID`; `WINDOW_FROM`; `WINDOW_TO`; `VERDICT`; `NORMALIZATION_INSTANCE_ID?`; `BRIDGE_USE_CLAIM_REF?` |
| **WORK** | `WORK_ID`; `PERFORMER_SYSTEM_ID`; `METHOD_ID`; `WINDOW_FROM`; `WINDOW_TO`; result and evidence refs as needed |

The RCS snapshot keeps the characteristic, value, any applicable unit, scale, window, and result identity visible. A StateAssertion separately identifies any normalization instance and any claim that uses a Bridge. For entry, find the assertions the rule requires for this assignment and window. Resolve conflicting reports by that rule. A later report may concern another state. Check the required state, verdict and other entry conditions (A.15.5). To claim performance, establish the acting System and Work (A.13, A.15.1).

##### A.19.CN:8.4.2 - Assurance CN‑frame — evidence freshness and related local meanings

_Entity graph view:_

```
NormalizationMethodInstance ── used for ──> characteristic re-expression
F.9 Bridge ── relates ──> exact source and target F.17 cells
ComparisonClaim ── cites ──> normalization instance and/or Bridge-use claim
RelianceClaim ── cites ──> evidence status and assurance limits
```

The normalization instance identifies the declared re-expression and its validity window. The Bridge identifies only an obtaining relation between two local senses. A comparison that relies on either one says so in its own use claim; its evidence and assurance limits remain explicit.

_Relational stub:_

| Table | Key columns (essential) |
|---|---|
| **NORMALIZATION_METHOD** | `NORMALIZATION_METHOD_ID`; `KIND`; `DESCRIPTION_REF` |
| **NORMALIZATION_INSTANCE** | `NORMALIZATION_INSTANCE_ID`; `NORMALIZATION_METHOD_ID`; `SRC_CHAR_ID`; `TGT_CHAR_ID`; `FORMULA_SPEC_OR_LUT_REF`; `VALIDITY_WINDOW`; `EVIDENCE_REF` |
| **BRIDGE** | `BRIDGE_ID`; `SOURCE_CELL_REF`; `TARGET_CELL_REF`; `PREDICATE_PROFILE` |
| **BRIDGE_USE_CLAIM** | `BOUNDED_USE_CLAIM_ID`; `BRIDGE_ID`; `DIRECTION`; `CORRESPONDENCE_RULE`; `APPLICABLE_USE`; `TOLERATED_LOSS`; `POLARITY` |
| **COMPARISON_USE** | `USE_CLAIM_ID`; `RESULT_REF`; `NORMALIZATION_INSTANCE_ID?`; `BRIDGE_USE_CLAIM_REF?`; `EVIDENCE_USE_REF`; `ASSURANCE_REF?` |
| **ASSURANCE_EVENT** | `AE_ID`; `USE_CLAIM_ID`; `EFFECT`; `DETAILS`; `WINDOW` |

The table can express the relevant claims and their audit path; its presence supplies no missing evidence. A changed assurance result, stale normalization instance, or revised evidence can reopen only the comparisons whose grounds it changes.

##### A.19.CN:8.4.3 - Alignment CN‑frame — design-time reuse across local schemes

_Entity graph view:_

```
Checklist for target state ← re-expression (N when normalization is used) ─ Checklist for source state
source F.17 cell ── obtaining Bridge under its predicate profile ──> receiving F.17 cell
SystemRoleKind' ── stated refinement relation ──> SystemRoleKind
```

A checklist re-expression cites the normalization instance when it uses normalization. When it also needs a semantic correspondence or difference between local senses, apply §4.3: test the F.9 predicate, retain any missing or unresolved required correspondence, and separately ground the use of an obtaining Bridge. A stated refinement between system-role kinds records how their state distinctions correspond; it must preserve the entailment needed for enactability rather than relying on similar role names.

_Relational stub:_

| Table | Key columns (essential) |
|---|---|
| **RSG_REFINEMENT** | `REFINEMENT_ID`; `SOURCE_SYSTEM_ROLE_KIND_ID`; `TARGET_SYSTEM_ROLE_KIND_ID`; `SOURCE_STATE_ID`; `TARGET_STATE_ID`; `ENTAILMENT_RULE`; `EVIDENCE_REF` |
| **CHECKLIST_REEXPRESSION** | `REEXPRESSION_ID`; `SRC_STATE_ID`; `TGT_STATE_ID`; `NORMALIZATION_INSTANCE_ID?`; `BRIDGE_USE_CLAIM_REF?`; `SOURCE_EDITION`; `TARGET_EDITION`; `VALIDITY_WINDOW?` |

For a request to exhibit one case admitted under both schemes, a single grounded correspondence can suffice. To reuse admission under the source scheme for every case in scope, show that each enactable source case in that scope meets the receiving condition under the correspondence. A source case that can pass while its target fails defeats that general reuse claim. The re-expression record fixes the two editions and any validity window required by the re-expression or receiving use, so later changes can reopen the affected alignment rather than silently changing an old checklist. A referenced UNM instance retains its required validity window.

#### A.19.CN:8.5 - Same basis, different holder and timing cases

For this worked case, the receiving comparison cites `CN-Spec E7`, and its commissioning control requires independent certification of E7's comparison basis. Alice authored that basis. After her stewardship assignment ends, she receives a certifier assignment and examines E7. The holder condition fails: the later assignment still certifies her own basis.

Bob's certifier assignment instead overlaps Alice's stewardship assignment. When Bob neither authored nor materially selected E7's basis, this local holder condition is satisfied despite the overlap. The receiver must still establish Bob's authority for E7, the required examination and any stronger organizational-independence condition from the commissioning control. Bob could examine E7 and decline to certify it, or certify it only for a limited scope. To report certification, use the disposition actually issued. To credit Bob with an independent judgement, establish his work when that is required. Forwarding Alice’s verdict alone leaves his own judgement open.

In an ordinary comparison with no independent-certification requirement or claim, Alice may use a sufficiently supported E7 basis and publish the comparison as uncertified. If E8 later changes the compared population or normalization basis, reopen only uses and certification claims depending on that changed basis. Correcting E7's registry display while its content and evidence stay fixed does not have that effect.

