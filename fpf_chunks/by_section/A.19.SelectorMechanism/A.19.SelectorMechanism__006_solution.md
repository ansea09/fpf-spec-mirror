---
chunk_kind: "child"
pattern_id: "A.19.SelectorMechanism"
pattern_title: "Selection Kernel"
section_id: "A.19.SelectorMechanism:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SelectorMechanism/A.19.SelectorMechanism__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.19.SelectorMechanism — Selection Kernel"
  - "A.19.SelectorMechanism:4 — Solution"
line_start: 45192
line_end: 45362
dependencies:
  - "A.19.CHR"
  - "A.19.CN"
  - "A.19.CPM"
  - "A.19.ULSAM"
  - "A.19.USCM"
  - "A.6.0"
  - "A.6.1"
  - "C.22"
  - "E.18"
  - "G.0"
  - "G.5"
keywords:
  - "ComparisonResultSlot"
  - "SelectEligibility"
  - "SelectorMechanism"
  - "explicit criteria"
  - "finite basis of binary CPM applications"
  - "pass/degrade/abstain"
  - "required comparison coverage"
  - "selected candidate set"
  - "selection kernel"
---

### A.19.SelectorMechanism:4 - Solution

Identify the candidates, criteria and effective policy. Recover the required CPM comparisons. Which decisions do the results support? Use §4.2 to work this out and §4.1 for eligibility and selection. If selection is meant to enable further development, trace the alternatives from those available to the supplier to those the developer can obtain and change in time. Check which permitted changes remain possible after selection (C.18 §4.4.3, §5.1 below).

Method semantics and SoTA algorithm families do not live inside the kernel: they connect via `G.2` SoTA packs and wiring modules, and via declared specializations subject to the local restrictions in CC‑A19SelectorMechanism‑10. A claimed refinement, conservative extension or equivalence uses its own comparison test in `A.6.1 §4.8`; the labels `⊑` and `⊑⁺` do not supply that test.

#### A.19.SelectorMechanism:4.1 - Operation declaration — normative core

* **Declaration boundary:** this A.6.1 intension declares `Select` and `SelectEligibility`; it does not bind project-specific pins or create selection scope, dated work, an operation application, gate decision, selected-set episteme, evidence use, provenance path, currentness relation, or publication relation. Each neighboring object or relation uses its governor.
* **Declaration identity:** SelectorMechanism.IntensionRef cites this A.6.1 U.Mechanism episteme. The CHR select stage resolves to its local Select operation. A changed argument, selection law or guard requires explicit selection of the changed declaration; another realizer of the same declaration changes no suite member.

* **IntensionHeader:** `id = SelectorMechanism`, `version = 1.0.0`, `status = stable`.

* **IntensionRef:** `SelectorMechanism.IntensionRef` designates this `U.Mechanism` episteme as the suite member named in `A.19.CHR:4.2`; it is not the `EntityOfConcernRef` of the declared operation family.

* **Purpose:** universal set‑returning selection kernel over candidates and criteria; defaults remain policy‑bound; **no hidden thresholds**.

* **Imports:** `A.6.1:4.8 (declaration comparisons)`, `A.6.1 (operation-local declarations and bindings)`, `A.19.CN (CN-Spec comparison basis and use conditions)`, `C.22 (TaskSignature as a policy-reference artifact when used)`, `G.5 (selector conformance and default selection policy)`, `G.0 (CG‑Spec admissibility and evidence gates)`, `A.19.CHR:4.2.1 (CHR SlotKind Lexicon)`.

* **EntityOfConcernRef:** the selection operation family declared by `Select` and `SelectEligibility` in this section.

* **Effective reference scheme:** the CHR suite reference scheme in which the A.19.CHR SlotKind lexicon, CN-Spec, CG-Spec, and any current TaskSignature tokens are interpreted.

* **Signature components:**

  * **SubjectKind:** candidate set, supplied through `CandidateSetSlot` in both `Select` and `SelectEligibility`. An incomplete eligibility proposal can leave this argument unbound under the rule below.
  * **RangedValueKind:** pair of values `<admitted candidate set, relation or poset token set over the same candidate universe>`, carried respectively by `CandidateSetSlot` and `ComparisonResultSlot` in both operations.
  * Results are operation-local: the selected candidate set and the separate guard judgment.
  * Input qualification: selection ranges over one admitted candidate set and the union of justified relation or poset tokens from a finite basis of binary CPM applications whose pair endpoints lie in that candidate set and whose coverage satisfies the explicit selection conditions, all in one `U.ClaimScope`; selected `U.ContextSlice` values are members of that scope under A.2.6 and do not create duplicate membership.

  These are A.6.0 declaration components. They do not form another selector-content container, and they do not absorb candidate admission, comparison work, dated selection work, result, evidence-provenance, or replay relations.

**Operation-local argument and result declarations**

Each argument below is declared separately for Select and SelectEligibility, except the realized eligibility argument of Select itself. ByValue carries the stated value; a named Ref or ByRef resolves one value and edition. Cardinality is per application. The guard can assess an incomplete proposal with 0..1 of each required argument; missing inputs have no binding and prevent pass.

| Direction | Local designator | Meaning and ValueKind | Designation; cardinality |
| --- | --- | --- | --- |
| Argument | CandidateSetSlot | Set of admitted candidate values, each retaining its governing kind and identity | ByValue; 1 set |
| Argument | ComparisonResultSlot | Set of relation/poset tokens, the union of the comparisonBasis members' own returned values | ByValue; 1 set |
| Argument | CriteriaSlot | Set of selection clauses and explicit tie-breakers used to determine the selected set; acceptance thresholds remain in their own declarations | ByValue; 1 set |
| Argument | TaskSignatureSlot | TaskSignature supplying selector policy defaults when used; it does not replace CN-Spec or CG-Spec | TaskSignatureRef; 0..1 |
| Argument | CNSpecSlot | CN-Spec supplying admission/acceptance and candidate-use conditions | CNSpecRef; 1 |
| Argument | CGSpecSlot | CG-Spec supplying selector admissibility and default evidence conditions | CGSpecRef; 1 |
| Argument | MinimalEvidenceSlot | MinimalEvidence override used instead of CGSpecSlot.MinimalEvidence | MinimalEvidenceRef; 0..1 |
| Argument | comparisonBasis | Finite set of binary CPM Compare application references, each with its left/right pair, comparator, realized eligibility and own output binding or explicit absence | ByValue set; 1 |
| Argument | requiredComparisons | Finite set of required binary comparisons derived from the candidates, criteria and effective policy, including direction/comparator distinctions that affect selection | ByValue set; 1 |
| Argument | tokenProvenance | For each use of a token, a producing CPM output binding for that pair, direction and comparator in comparisonBasis | ByValue, 1 mapping |
| Argument | claimScope | `U.ClaimScope` for claims about comparability and selection under the specified conditions. `CandidateSetSlot` binds the candidates considered in this application. | ByRef; 1 |
| Argument | selectedSlices | Set of selected U.ContextSlice members of claimScope under A.2.6 | ByValue set of references; 1 set |
| Argument | characteristicPredicate | A.19 CharacteristicSpacePredicate basis shared as required with the relevant CPM members | ByValue; 0..1, explicitly absent when none governs the use |
| Argument | referenceScheme | `EpistemeInterpretationScheme` (C.2.1:4.1.2), governing this selection | ByRef through C.2.1 SchemeDesignation; 1 |
| Argument | referencePlane | CHR:ReferencePlane value qualifying selection | ByValue; 1 |
| Argument | evaluationTime | Selection-evaluation point or interval in the declared time basis | ByValue; 1 |
| Argument | selectorPolicy | Effective selection policy and resolved defaults, including candidate-level failure behavior when degrade is used | ByRef to the declared policy; 1, resolved through TaskSignature when it supplies that policy |
| Select argument | eligibility | GuardDecision determined by SelectEligibility for these same proposal arguments, used to admit this selection | ByValue; 1, with its producing guard-result binding recoverable |
| Select result | SelectionSlot | Set of candidate values selected under those criteria and policy | ByValue; 1 set on completed admitted selection, 0 on abstain |
| SelectEligibility result | GuardDecision | Judgment determined by the eligibility predicates: pass, degrade or abstain | ByValue; 1 on completed evaluation |

Resolve the scheme designation under C.2.1:4.2.6 to one rule collection, then check its C.2.1:4.1.2 range and the rules needed by these selection inputs. The reference token is not the bound scheme. An unresolved required interpretation cannot support a completed admitted selection; apply the guard and abstention rules below.

Membership alone supplies neither successful selection nor a cross-scheme correspondence. The application and result bindings below remain independently required.

For each argument row, its **bindingPredicate** holds when that application uses the resolved value for its stated purpose: candidates supply the selection universe, criteria/policy supply the choice rule, specifications/evidence requirements govern admission, and the basis, coverage and provenance supply the comparisons on which the choice relies. Scope, slices, predicate, scheme, plane and time bind only when they qualify that application. A nearby policy or copied comparison record does not supply those bindings.

The **SelectionSlot bindingPredicate** holds when that Select application returns the candidate subset determined by its bound criteria/policy from the justified comparison basis, under its declared pass/degrade conditions. The **GuardDecision bindingPredicate** holds when that SelectEligibility application returns its assessed judgment. An equal selected set or guard value stored elsewhere is insufficient.

A.6.1 governs each binding's identity and continuous extent within the application; result binding begins at its return.

**SlotIndex (derived projection).** Project the designators, ValueKinds, designation and cardinalities above. Historical Slot names support CHR lookup. The other local names declare operation arguments, not new U-kinds or CHR SlotKinds; A.6.5 relation SlotSpecs supply none of their semantics.

**OperationAlgebra.** The select stage resolves to Select with the declared candidate/token, criteria/specification and selection-use arguments, returning SelectionSlot. SelectEligibility evaluates that proposal under the guard below. ComparisonResultSlot contains only the token union; application references, coverage, scope and provenance remain separate arguments. A completed Compare can return an empty set under a declared rule (§5.2). If CompareEligibility abstains, there is no Compare application for that attempt. In the eligibility proposal identify the missing comparison and, where available, the guard return that explains its absence. Neither supplies a basis member. Every required comparison needs a producing member. A reduced use retains complete coverage under its declared failure policy.

**ApplicationPredicate.** Select obtains when a selection act applies the bound criteria and effective policy to the candidate universe using the bound justified CPM outputs and use restrictions, with pass or an explicitly permitted degrade outcome under SelectEligibility. It returns the resulting set; on abstain no Select act proceeds. SelectEligibility obtains when an evaluation checks that proposal's coverage, provenance, admission and evidence conditions and returns the corresponding judgment. A valid proposal or an equal saved selected set does not establish that selection act.

**ApplicationIdentityRule.** One application is one selection invocation or guard-evaluation invocation at its calculation locus, from taking up its declared arguments until return or termination. References to that same episode reidentify it. Two independently begun invocations remain distinct even when the complete CPM basis, criteria, policies, qualification window and results are equal. Law 6 additionally makes a changed binding a new selection application; a completed prior application cannot acquire the replacement basis or result.

**ApplicationExtentRule.** Select extends from use of its candidates, CPM basis and choice rules through selected-set return or termination; SelectEligibility extends from proposal assessment through judgment or termination. An unfinished invocation has an open extent and no unreturned result binding.

The selection-evaluation window qualifies the use and does not determine these calculation intervals. A trace designates an established episode; ordinary set-selection mathematics asserts no dated U.Work.

Two selections may use the same comparison return (A.19.CPM §5.1). For each selection establish its own return and trace each comparison token used to its producer. Copying a selection result establishes no second selection. A token whose producing CPM return is unestablished fails `tokenProvenance` and requires `abstain`.

* **LawSet** (minimum): the selection kernel is set-returning and policy-bound

  1. **Set‑returning by default:** a conformant `Select` MUST return a declared selected set by default. It MUST NOT silently collapse partial orders or incomparabilities to a single winner; a singleton outcome MUST follow from the explicit criteria applied to the admitted comparison outcomes.
  2. **No hidden thresholds or constants:** a conformant publication MUST NOT smuggle thresholds, weights, dominance rules, or tie‑breakers. Selection‑level commitments MUST be explicit in `CriteriaSlot` and, where needed, in policy defaults exposed through `TaskSignatureSlot`. Admissibility and acceptance thresholds are applied only via `SelectEligibility` using `CNSpecSlot.acceptance` and the effective evidence policy (`MinimalEvidenceSlot?` or `CGSpecSlot.MinimalEvidence`).
  3. **Use the justified relations.** `ComparisonResultSlot` contains the union of the finite basis members’ justified outputs. For every use of a token identify a producing application for that pair, direction and comparator. A missing pair, empty output or guard judgement alone supplies no relation. Under `degrade` use only relations `Compare` establishes for the permitted use. Scalar summaries are report-only unless explicitly promoted by policy outside suite closure.
  4. **Evidence gating is explicit:** when selection depends on evidence, it MUST cite either `MinimalEvidenceSlot` or the effective `CGSpecSlot.MinimalEvidence` policy and evaluate selection with the tri-state predicate. Candidate-level ineligibility handling MUST be explicit in current criteria or upstream results and bound by the selection application; the kernel MUST NOT invent evidence thresholds.
  5. **No competing defaults:** effective `PortfolioMode`, dominance regime, and other defaults come from declared policy refs and are bound by the application.
  6. **Binding changes require a new selection:** `Select` does not change candidate universe, comparison-application basis membership, required comparison coverage, any member's pair, eligibility or output binding, selection conditions, A.19 predicate basis, claim scope, selected context slices, reference scheme or plane, or evaluation window. A changed binding is another selection application and may require new binary comparisons.
  7. **Guard-output separation:** `GuardDecision` is not a selected-set member. On `abstain`, no `SelectionSlot` value is fabricated. A `degrade` eligibility value restricts use as the bound policy and criteria prescribe. The set may stay the same.

* **AdmissibilityConditions** (tri-state guard; fail-closed on missing admissibility, comparison coverage, token provenance, or evidence)

  * `SelectEligibility(CandidateSetSlot, ComparisonResultSlot, CriteriaSlot, CNSpecSlot, CGSpecSlot, TaskSignatureSlot?, MinimalEvidenceSlot?; selection-use bindings) → GuardDecision ∈ {pass|degrade|abstain}`.
  * `pass` requires: (i) every basis member's pair lies inside `CandidateSetSlot`; (ii) the basis covers every binary comparison required by the candidate universe and explicit selection conditions; (iii) each token use traces to the corresponding member output and the justified relations suffice for the requested selection; (iv) explicit selection conditions and tie-breakers; (v) compatible claim scope, selected A.2.6 context slices, reference plane, and evaluation window across the basis and selection, together with any A.19 predicate governing the comparisons or selection criteria; (vi) coherent CN-Spec and CG-Spec editions; and (vii) satisfied admission, acceptance, and effective MinimalEvidence predicates under their owners.
  * If `MinimalEvidenceSlot` is absent, `SelectEligibility` MUST evaluate evidence against `CGSpecSlot.MinimalEvidence`, and missing or unknown evidence MUST NOT yield `pass`.
  * A member with `GuardDecision = degrade` permits only a use specified by current selector policy. The policy states which candidates remain eligible and for what purpose. The basis MUST still cover the required comparisons and establish the relations needed for that use. Bind the policy and the selector’s own eligibility result.
  * Return `abstain` for a missing required `Compare` application (including abstention by `CompareEligibility`) or untraceable token use. If the relations leave the selection open and no expressly permitted restriction settles it, also abstain. Return no selected set.

* **Applicability:**

  * Intended for the CHR `select` stage after the required finite set of admissible binary comparisons and produces a selected-set value. Selection remains distinct from comparison, acceptance, gate decision, publication, and telemetry.
  * Applicable only when `CNSpecSlot`, `CGSpecSlot`, explicit criteria, the effective evidence policy, and a finite comparison-application basis with complete required coverage and token provenance are current for the candidate universe. Missing declarations or coverage fail closed.
  * Inside the CHR suite, `A.19.CHR:4.5` alone determines stage ordering and optionality.
  * Every selection application binds one `U.ClaimScope`, selected A.2.6 `U.ContextSlice` members, the finite basis of binary CPM applications and their pair, eligibility, and output bindings, the derived token union, any A.19 predicate governing the comparisons or selection criteria, effective reference plane, selection conditions, and explicit evaluation point or interval. There is no implicit latest value and no default window inherited from the predicate or comparison label.
  * A selection across reference schemes or planes follows the relations the case needs. When it relates two F.17 `SchemeSenseCell` values from different semantic contexts, test the F.9 `BridgePredicateProfile` and cite the Bridge only when its predicate obtains; state suitability for the named selection use in a separate C.2.1 claim. If that predicate is false or unresolved and the semantic crossing is required by the selection conditions, `SelectEligibility` cannot be `pass`; follow the already declared `degrade` policy when applicable, otherwise `abstain`.

  When the selection crosses ReferencePlanes, cite the plane relation and policy. If both facts are current, state both under their own predicates. A cell or plane difference alone establishes neither relation, and one branch never fabricates the other. Neither relation supplies candidate universe, comparison-application basis or coverage, relation tokens, selection conditions, scope, predicate, or time.

* **Neighboring semantic-Bridge, bounded-use, and reference-plane relations:**

  When candidates or comparison tokens require interpretation across different semantic contexts, resolve the two F.17 `SchemeSenseCell` endpoints and test one F.9 `BridgePredicateProfile`. For an obtaining Bridge, state its endpoints and profile separately. State suitability for the named selection use in a C.2.1 assertion whose EntityOfConcern is that Bridge and whose ClaimGraph designates `<u,d,r,t>` and polarity. Include `CL` or an observed-loss note only when the receiving use consumes it; permitted loss remains `t` in the bounded-use claim.

  For a ReferencePlane crossing, cite the plane relation and policy separately.

  Open A.10 only when bounded reliance is current and B.3 only when a named assurance claim is current. If that assurance argument consumes a locally declared `R_eff` calculation, cite its domain model and calculation; neither the Bridge nor `CL` creates a penalty.

  Adding or changing any of these neighboring objects does not by itself change the selector declaration.

* **Neighboring dated work, operation application, result binding, and evidence relations:**

  The identified Select application binds the candidate set, finite comparison basis, required coverage, token union, selection-use arguments, policies and returned SelectionSlot. If the account also asserts dated selection U.Work, first establish its A.13 core: the performing System, local agential-role kind and membership criterion, and an obtaining assignment of its declared direct species for the relevant scope and time. A.15.1 independently admits that performance; F.6 applies afterward only for assignment-bound attribution. The Work identity and extent are not automatically those of one Select application.

  When the account asserts them or the receiving use consumes them, A.2.4 governs evidence use with its own claim scope and relevance window, A.10 governs reliance and provenance, and G.11 governs source or assertion-edition currentness.

  A durable selected-set episteme, when needed, is governed by C.2.1, and any current entity-identity inception claim by A.15.PROD. No universal work-result, comparison-result, or selection-result relation is presumed.

  To replay the selection, recover:

  * the candidates, required pairs and any missing results, including known abstentions by CompareEligibility. For each basis member recover the CPM application, pair, comparator, realized GuardDecision and returned token set or explicit absence. Trace each token use to its corresponding output.
  * one `U.ClaimScope`, selected A.2.6 context slices, the optional A.19 predicate basis (explicitly absent when none governs), effective reference scheme and plane, and evaluation point or interval shared as required by the selection conditions;
  * `CNSpecRef.edition`, `CGSpecRef.edition`, and `TaskSignatureRef.edition` when TaskSignature is used;
  * the effective MinimalEvidence policy, either the explicit override or `CGSpecSlot.MinimalEvidence`;
  * the Selector's realized `GuardDecision` and, for `degrade` or `abstain`, the current failure-behavior policy;
  * the candidate-set value and derived union bound to the Selector's `ComparisonResultSlot` argument;
  * the effective criteria and selector-default refs; and
  * the selected-set result; any current obtaining F.9 Bridge and its separate C.2.1 bounded-use claim; any optional `CL` or observed-loss note consumed; and any ReferencePlane relation and policy. Recover A.10 reliance or B.3 assurance only when the selection use consumes it.

  These neighboring objects support replay. The finite basis is a binding of the selection application, and none of them is selector-declaration content or a generic result container.

#### A.19.SelectorMechanism:4.2 - Selection boundaries and dependencies

0. **Use explicit selection conditions.** Bind `CriteriaSlot`, effective policy refs, defaults and failure behavior. `SelectionSlot` contains only the selected candidates. Eligibility, scope, conditions, evidence and replay metadata stay outside that value.

1. **Selection consumes a traceable finite basis of upstream CHR products; it does not invent them.** Any indicator-derived scoring or comparison input retains its A.19 basis and the UINDM positions selected under that declaration. A changed basis requires rechecking affected upstream position resolutions and dependent results, preserving reuse where their grounds still hold; the selector cannot carry old naked indices into the new declaration.

   The selection application binds binary CPM applications separately and supplies `ComparisonResultSlot` only as the union of their justified outputs. If two comparisons both report “left wins”, read each result with its own pair. A union containing those words once cannot identify the two winners. The kernel MUST NOT perform normalization (UNM), indicatorization (UINDM), scoring (USCM), folding (ULSAM), comparison (CPM), batch-result fabrication, or missing-pair completion inside `Select`. If a scalar “overall score” is desired, it must be declared upstream as an admissible scoring or comparator choice, not invented inside selection.

   **Are we choosing one member or a combination?** When the result depends on several members, derive eligible combinations before selection. Trace each required use to the contributions it needs. Try a member or group that supplies one and add partners to cover what remains. Check shared resources, compatibility and the means to recognise the occasion and call on the members in time. If you must reserve a resource before you can tell which use will arise, look for one reservation that permits completion in every case still possible. At each later choice, bring together the cases the chooser still cannot distinguish in time. Can the participants follow rules on that evidence that work together in every case? Failure of one combination leaves the others open. A better member in isolation can duplicate a contribution already available. To discard members on grounds of substitution, try to rebuild each relevant combination from the members that will remain. Preserve eligibility, the required comparison and any later choices promised from the same preparation. When removing one member at a time, repeat the argument on the remaining set. Two members can each replace the other and neither may have a replacement if both go. Must we preserve the best value, a way to attain it or [every winning combination by identity](https://fpf.tools/C.18:4.4.3)? [Compare the resulting alternatives](https://fpf.tools/C.18:4.4.1) on that basis.

   **Do the results settle the selection?** If any one eligible nondominated candidate will do, look for one whose eligibility and freedom from dominance you can establish in every jointly possible outcome. The set of such outcomes must be nonempty. To return just one through `Select`, the declared criteria must also determine which one (§4.1, Law 1). For the full nondominated set among eligible candidates, first apply the independent eligibility rules. A survivor needs every possible dominator ruled out. Each candidate excluded for dominance must have a dominator. With uncertainty, establish the same front throughout the jointly possible outcomes supported by the comparisons. Require at least one such outcome. The dominator of an excluded candidate can vary (C.18 §4.4). Use the relations that the policy and comparison results warrant. If a remaining uncertainty could change the selection, restrict the use as §4.1 permits or abstain.

2. **Threshold discipline (acceptance is not selection).** Acceptance and admission thresholds are not selection criteria: they remain in their governing declarations and are applied only through `SelectEligibility`. Selection-level tie-breakers, `PortfolioMode`, and selected-set constraints may exist, but they MUST be explicit in current criteria or policy refs and bound by the selection application, never hidden as unnamed constants.

3. **Report‑only summaries inside suite closure.** Any scalar summaries, illumination metrics, or auxiliary “why not chosen” telemetry are report‑only unless explicitly promoted by policy, and MUST NOT be used as hidden dominance rules (`A.19.CHR:4.3.3`).
   Publication and telemetry are separately governed continuations outside suite closure. `G.10` governs shipping Part-G outputs as a `SoTA-Pack`; `E.24.PUB` governs a claim about episteme availability, form or carrier.

4. **Declare specializations under these restrictions.** A proposed specialization of `SelectorMechanism` must retain these local restrictions:

   * SlotKind invariance for inherited operations,
   * no new mandatory inputs to inherited `Select`,
   * added capabilities appear as declared new operations or additional results under the local `⊑⁺` notation.

   For the refinement, conservative-extension or equivalence claim, apply its own `A.6.1 §4.8` test, preserving the applicable operation, application and binding meanings. CC‑A19SelectorMechanism‑10 retains the predicate, endpoint facts and A.6.RCD gap branch.

5. **Planned use and actual binding.** On a P2W path, an A.15.2 baseline selects TaskSignature, CG-Spec and evidence-policy editions. A.15.3 supplies planned filling only for an independently declared receiving position. Select arguments and returns are established under this declaration; the planned values remain available for a separately governed comparison with what occurred.

---

