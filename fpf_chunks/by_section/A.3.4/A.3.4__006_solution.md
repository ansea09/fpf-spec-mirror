---
chunk_kind: "child"
pattern_id: "A.3.4"
pattern_title: "U.Transformation: Actual Bounded Change Under Conditions"
section_id: "A.3.4:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.4/A.3.4__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.3.4 — U.Transformation: Actual Bounded Change Under Conditions"
  - "A.3.4:4 — Solution"
line_start: 15359
line_end: 15549
dependencies:
  - "A.1"
  - "A.10"
  - "A.11"
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.15.PROD"
  - "A.22"
  - "A.3"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.6.1"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.7"
  - "B.2"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "C.32.P2S"
  - "E.18"
  - "E.18.1"
  - "E.24"
  - "E.24.UK"
  - "F.18"
  - "G.11"
keywords:
  - "actual bounded change"
  - "actual subject facts"
  - "changed referent"
  - "continuity and reidentification"
  - "occurrence boundary"
  - "transformation composition"
---

### A.3.4:4 - Solution

#### A.3.4:4.1 - Identify the actual bounded change

An instance of `U.Transformation` is one actual bounded change. To decide whether two reports concern the same change, apply the five checks below to what happened to the subject. Keep the facts needed to distinguish this occurrence.

1. **Changed subject.** Name the continuing entity, selected structure, presentation carrier, constituent organization, characteristic-bearing referent, or formal object and apply its identity rule. If an episteme's claim content differs across the boundary, identify two C.2.1 epistemes and test their `EpistemeEditionRelation` when historical continuation is claimed; do not call either one the continuing changed subject. Use A.3.4 only for another continuing subject, or use `A.15.PROD` when revision `U.Work` first constitutes the later episteme.
2. **Extent and boundary.** State the temporal extent of the change, including only gaps admitted by its continuity rule, or state the ordering boundary in a declared formal substrate.
3. **Boundary conditions.** Identify the facts that would mark the start, end or recurrence of the change under the rule used in this practice. Check the observations or formal steps for those facts. Distinguish the change from a state that persists, from the work and from adjacent changes. If an unobserved interval could contain a new occurrence, keep that possibility open.
4. **Actual change facts.** Write the characteristic-state facts and relations that hold before, during, and after the boundary.
5. **Continuity or reidentification.** If the subject varies internally, the change pauses, or several intervals are proposed, state the rule that says the subject and this occurrence continue across that variation.

Here, **one** means one occurrence at the resolution, subject, extent, and boundary needed for this use. It does not mean elementary, atomic, indivisible, or partless. Finer changes and their possible constructive relations require their own identification; sampling or subdividing time establishes neither.

For example, two teams report a fall in pressure in the same vessel. The operating procedure counts a new fall only after pressure has returned to the operating range. If a continuous record shows the pressure falling across both observations without recovering in between, count one fall. If it shows recovery and a second drop, count two. A gap that could hide a recovery leaves the count open. The reports can concern the same vessel and still leave this question undecided.

The rule for separating occurrences settles what to count. To attribute a particular change to work, establish how that work brought it about (§4.2.4).

Treat a possible, desired, planned, predicted, modeled, asserted, or published change as claim content until the occurrence facts above hold. A formal transformation can be actual within an admitted formal substrate, but its formula or proof term remains a `C.29` representation of that independently identified formal change.

##### A.3.4:4.1.1 - What changed when the reading changed?

**Which earlier fact do you need?** A later inspection can show the present condition perfectly and leave the earlier change in doubt. Start with the distinction that matters under §4.1. For example, to count the pressure drops above, you need to know whether the pressure recovered between the two observations. Two histories can end at the same pressure and give different counts.

**Reconstruct the possibilities together.** Which combinations of subject state and instrument condition could account for each report? Include gaps the recording process permits. Apply the constraints on combinations (A.3.3.CC §4.3.1) and the rules for change between observations (A.3.3.TR §4.3.2). Either the subject or the instrument can change, and both can change together.

1. Work forward to the time in question. Retain each possible combination consistent with the record so far. Carry along the facts about earlier events that the question requires, even when their effects have disappeared.
2. Work back from the later evidence. Which of those combinations could have led to it? Keep a combination only if the two parts of the history can belong to the same run. If you join them by matching states, include everything that restricts how the run can continue, such as a limit on how many readings can still go missing.
3. If no combination survives, revisit the observations and assumptions. Otherwise, each survivor belongs to at least one complete history that fits the record. If the account covers what could have happened and the evidence warrants its application here, the facts common to all surviving histories can support the identification in §4.1. Establish only the extent and number of changes those facts distinguish.

**Can you still find out?** Take two surviving histories with different answers. What difference between them could you still observe? You may be able to reveal it by changing the system. Choose a test you can perform in every remaining case. Could two histories with different answers still look the same to the investigator at the deadline? Include the test report or silence and any other evidence then available. If so, the test with that evidence might settle this case, but it cannot guarantee an answer. Otherwise the information available at the deadline identifies the answer. For a sequence of tests, see A.3.1.WT §4.1.1.

In general, ask which part of the arrangement still carries evidence of the past. It may be possible to alter one part to read another. If you also need to establish who issued a command and how it brought about a change, use §4.2.4 and A.3.4.P §4.4.1.

**Example of testing the instrument after a change.** A technician has reconnected the position indicator of a sorting gate. The two leads may be reversed, so the indicator would show A for B and B for A. Assume it works correctly in all other respects. The gate starts in position A. During one cycle it can stay there or move once to B. The indicator reports B at the end of the cycle. With the correct connections the gate moved. With reversed connections it stayed at A.

Leave the leads as they were. For the test, put the same gate at a stop independently known to be A. A reading of A now establishes that the indicator was wired correctly, so the gate moved to B during the earlier cycle. A reading of B establishes that the leads were reversed, so the gate stayed at A during that cycle. The test works even though it can undo the movement under investigation.

Now suppose the technician reconnects the leads correctly before testing, without recording their earlier positions. Both histories give A. To find out whether the gate moved, look for evidence that survived the reconnection. For future cycles, arrange the check before anyone can erase the difference.

#### A.3.4:4.2 - First-use transformation basis

Use these questions to identify the occurrence and any additional claim the use needs:

| Question | What to write | Stop condition |
| --- | --- | --- |
| What changed? | one continuing subject under its identity rule | stop while that subject or its identity remains unresolved |
| Across which boundary? | temporal extent or formal ordering boundary | stop if before and after are merely two unrelated observations |
| What actual facts differ? | the relations and characteristic-state facts that hold before, during, and after the boundary | stop while the actual facts needed by 4.1 remain unestablished; a record or representation can supply support for those facts |
| What delimits one occurrence? | boundary conditions and continuity or reidentification rule | split or leave identity unresolved when the rule does not cover the gap |
| Which later claim or use, if any, relies on this change? | name that claim and apply its pattern: for example dated `U.Work`, a safety evaluation, a publication assertion, or no neighboring use | write only the relation needed by that branch; if no later use is being claimed, add nothing |

**Worked first use.** Suppose the same reactor cooling loop is tracked throughout under stated operating conditions. Count one response from a thermal-power step until the temperature profile first meets the stated stability criterion again, provided no further step intervenes. Suppose the record establishes the initial stable profile, its change and that first return to stability with no intervening step. Call that response `CoolingLoopTransformation-7 : U.Transformation`. The revised operating method, control-law episteme, measurements, safety evaluation, and release decision remain separate objects. This short case identifies no dated adjustment `U.Work` occurrence.

For each further claim, identify what it says about this occurrence, the participants it needs and what would establish the connection (§§4.3–4.4). For example, the cooling-loop case can lead to any of the following questions.

- **Work.** Establish the A.13 basis and independently admit the dated `U.Work` occurrence under `A.15.1`; use F.6 afterward only for precise attribution to that same assignment. If both work and transformation participants are identified, apply the routes and stops in `4.2.4`. The short reactor case has not identified that work occurrence, so it makes no work-to-change claim.
- **Safety evaluation.** Use case-local `evaluatesTransformation@PlantSafety-v4(SafetyEvaluation-7, CoolingLoopTransformation-7, CoolingLoopSafetyCriterion-v4)` only when all three participants are identified and the predicate's obtaining conditions hold. Identify a decision separately when one is claimed.
- **Publication.** Use a C.2.1 assertion whose EntityOfConcern is `CoolingLoopTransformation-7` and identify its E.24.PUB publication occurrence.

If you need only to identify the transformation, stop there.

If the result is one identified transformation and the use needs no positive composition or transformation-holon claim, continue at 4.3. Open 4.2.1 and 4.2.3 only for those additional claims.

##### A.3.4:4.2.1 - Keep proposed component and whole-configuration changes separate

Use *component change* and *whole-configuration change* for the respective proposed uses of actual `U.Transformation` occurrences already identified through A.3.4:4.1. Those descriptions alone establish no parthood relation.

Identify every proposed component change and the proposed whole-configuration change independently. Temporal inclusion, shared subject, neighboring flow positions or parts of a representation establish neither composition nor absence of finer parts.

The neighboring general patterns do not by themselves settle the composition question. To investigate a change of connections, first find the System or collection of parts you can follow across it. Which parts were connected, how and when? Compare the connections that actually held at each stage. A change in the selected relation occurrences can give you two different structures under [A.22 §4.1](https://fpf.tools/A.22:4.1) even while the same System continues. Conversely, selecting different connections to examine can change the structure under study while the actual connections stay as they were. `C.27.TA` can identify temporal aspects. `A.14` and `C.13` define structural mereology and a `Γ_m` construction trace. None of those results by itself says that several actual changes compose one actual change. A materialized `Γ_m.sum` trace is a C.2.1 episteme about identified entity-part relations, assembly, and direct identity or reidentification conditions.

A change of a selected configuration can be identified in its own right. If that answers the question, continue at §4.3. For a claim about composition, apply the governing construction to the proposed component changes and the identified change of the whole. Report the composition it establishes, the condition its facts fail or the facts still needed for its test. If the construction rule is missing, keep the independently identified changes and return **missing transformation-composition governor**. A proposed local compound claim also requires an admitted derivation substrate. Return **missing derivation substrate** when that basis is absent. Either gap leaves the composition question open.

##### A.3.4:4.2.3 - Apply A.1 only after composition is independently established

Membership in `U.Transformation` supplies no holonhood. To apply A.1 to one change as a whole, independently identify the candidate, constituents, constructive part relations and assembly under a governing construction rule. Recognition of an individual occurrence supplies none of those missing construction facts. This pattern defines no transformation-composition rule; where that needed governor or derivation substrate is absent, positive A.1 classification on that basis stops. The stop does not disprove the existence of a whole or its parts.

When an independently admitted construction supplies one whole transformation, apply A.1 without changing its test. A.1 requires the candidate, constituents, constructive part relations and assembly, reidentification rule, composition-grounded characteristic of the whole, and possible participation in a larger constructive assembly. Recover those facts from their governing patterns.

A.1 distinguishes satisfaction of its criterion from recognition, assertion, assurance and receiving-work disposition; use its account when those separate claims matter.

Apply that boundary to the proposed case:

- a pressure increase may be identified as one `U.Transformation` at the resolution needed by the use; sampling or subdivision establishes neither constructive parts nor absence of such parts;
- a switch transition may be treated as effectively instantaneous at the selected temporal resolution and identified as one `U.Transformation`; that resolution claim establishes neither indivisibility nor parts;
- subintervals of continuous biological growth may each be independently identified as transformations, but this pattern does not decide whether they compose one change;
- a formal transformation can be actual under a selected formal substrate, while its formula, morphism, or proof term remains a C.29 representation and supplies no holonhood;
- mounting, wiring, connection, and whole-configuration changes may each be identified independently; a positive A.1 claim based on their composition requires the additional construction facts above.

##### A.3.4:4.2.4 - Keep work and production claims outside transformation identity

If the question is what difference the intervention made, recover the alternative from the practice it replaced or the other course under consideration, including doing nothing where relevant. Compare the outcomes for the cases and period in question, allowing for what would have changed under that alternative (C.28.CM §4.1). Check whether the evidence distinguishes the effect from changes in observation or other influences. A question about which action took effect may require only the direct connection (A.3.4.P §4.4.1).

Do not infer a work-to-change connection from shared timing, a common affected subject, or the word *successful*. Once the `U.Work` and `U.Transformation` participants are identified, apply a matching current subject predicate or, when `A.6.RCD` disposition 2 permits it, state the local compound claim over named base facts and an admitted substrate. Preserve the applicable `A.6.RCD` result: `missing-governor` for an absent needed governing rule; `missing-information` for an unavailable fact needed by an existing test; `factually unsupported` when sufficient facts fail its positive test; that rule's inapplicable result when applicability fails; or `missing-substrate` when the proposed derivation lacks admitted constructor semantics.

Production is a separate question. For a production claim, test production-work participation, first existence of an entity, and production completion separately. Apply `A.15.PROD` to the work, work part, subject-identity facts, completion criterion, and direct effect facts. A.3.4 contributes only the independently identified transformations.

**Which action took effect?** Trace the change back to the operation that could produce it. Follow the operation in the claimed Work forward to what actually changed. Could a different performer have produced that change while leaving the same recorded result (A.3.4.P §4.4.1)?

For example, to establish which write populated a store, use the direct `BuildWorkPopulatedStore@BuildOps-v12(work, transformation)` predicate of `BuildOpsWorkChangeRelations-v12` (A.15.1 §6.7.1, A.6.RCD §4.3 disposition 1). `BuildApplication_12` binds `storeTarget -> ArtifactStorePartition_12` and `builtBinary -> ReleaseBinary_12`. The partition history identifies `ArtifactStorePopulationTransformation_12`. The write record establishes that this `storeWrite` in `ReleaseBinary12_BuildWork_2026-07-21T0900_0912` effected that change. Together these facts support `BuildWorkPopulatedStore-12`. The result binding alone leaves open another writer.

**Pump 14 — current result and earlier no-governor stage:** A.3.4 identifies `T-P14-PRESSURE-RISE : U.Transformation` as the bounded change of continuing `HydraulicLoop_P14`; the loop's discharge-pressure characteristic is `belowBand` at the opening boundary and `inBand` at the closing boundary. The current case record contains relation-declaration episteme `P14-REL-2026`, owned by `Pump14OperationsRelations`, which declares `AdjustmentWorkCausesPressureRise` for participants `W-P14-ADJUST-1010-1020 : U.Work` and `T-P14-PRESSURE-RISE`; a separately stated case fact satisfies its actual-causation predicate. Therefore write: `W-P14-ADJUST-1010-1020 caused T-P14-PRESSURE-RISE`.

If `P14-REL-2026` is missing from an earlier record, look for an applicable rule or admitted derivation. Suppose neither was available in the earlier case. Retain the two occurrences, return `missing-governor` for the proposed causal connection and refer the question to `Pump14OperationsRelations`.

#### A.3.4:4.3 - Distinguish the change from claims and representations

When the use needs the following contributions, keep their different objects and criteria recoverable:

| Claim or use | Object to keep distinct | Where to check it |
| --- | --- | --- |
| actual bounded change | one `U.Transformation` | A.3.4 identifies the continuing subject, extent, boundary conditions, before/during/after facts, and continuity rule |
| facts about the changed subject | relation occurrences and characteristic-state facts that hold | each subject pattern defines the participants, obtaining rule, and identity |
| reusable change semantics | one predicate-definition episteme when repeated use needs the same rule | A.3.4 or the subject pattern states how the listed base facts satisfy that predicate |
| transformation assertion | one C.2.1 episteme asserting that the transformation or base facts obtain | C.2.1 identifies claim content, EntityOfConcern, and effective reference scheme; scope and viewpoint remain neighboring relations |
| representation | a representation of the identified change or subject, such as a formula, diagram, or trace | Use C.29 for mathematical correspondence and the relevant subject rule for other representations |
| evidence or evaluation result | an episteme used to support or evaluate the assertion | the measurement, evaluation, evidence, provenance, or assurance pattern defines or constrains that use |

A verbal predicate does not turn every obtaining relation occurrence into a transformation. Assignment, availability, installation, and temporal order can obtain without change. Conversely, one actual transformation may require several relation facts without being identical to any one of them.

Use an existing relation that states the needed fact. Otherwise apply `A.6.RCD`: a local compound claim is available only when its base facts and admitted substrate are present; preserve the applicable stop when a required basis is missing. Introduce reusable predicate-definition content when repeated uses need the same rule. A new durable relation kind needs its own obtaining and occurrence-identity law. A task, morphism, operation family and relation occurrence have different meanings and cannot occupy one generic `transformationRelation` field.

#### A.3.4:4.4 - Add neighboring objects only for the claim being made

For each neighboring claim, identify the object it needs and state that object's relation to the transformation, changed subject, work, or later use.

| Claim being made | Pattern and boundary |
| --- | --- |
| reusable semantic way of doing | `A.3.1` governs `U.Method` |
| claim-bearing account of that way | `A.3.2` and C.2.1 govern `U.MethodDescription` |
| typed operation arguments or results | A.6.1 governs the operation declaration and application binding; these are not generic transformation inputs or outputs |
| intended work | `A.15.2` governs `U.WorkPlan` |
| performed work | `A.15.1` governs dated `U.Work` occurrences; for the named work/transformation pair, apply the routes and stops in `4.2.4` |
| contribution to the functioning of a system | What did the recipient need the system to do or keep in effect? Follow the changed quantity, material or signal to the operation that uses it. Under the conditions of that use, could the change occur and the contribution still fail? Work back from what the recipient needs to the required inputs and connections (A.6.F §4.1). To identify what supplied them on this occasion, trace which system acted and how its action reached the subject (A.12 §4.1, A.3.4.P §4.4). For an allocation still under design, compare candidate bearers under C.30.ASV §4.6. |
| position or connection in a transformation flow | Use E.18 for one selected `TransformationFlowStructure` or a portion of it. For relations among independently identified flows use E.18.NET. For a claim that several changes compose one change, §4.2.1 identifies the additional grounds needed and what remains open without them. |
| mathematical expression | Use `C.29` for mathematical representation and `E.18.2` for a transformation-flow structure or network of such structures. |
| dynamics model | `A.3.3` governs the episteme |
| evidence, measurement, evaluation, or assurance | apply the measurement, evaluation, evidence, provenance, or assurance pattern that states the support or judgment relation |
| description, view, publication, form, or carrier | C.2.1, `E.17`, and `E.24.PUB` keep the episteme, view membership, publication occurrence, publication form, and carrier distinct |
| `input`, `output`, `result`, `outcome`, `deliverable`, or `handoff` | name the participant and state the relation claimed, using its governing pattern. The source word by itself identifies neither a kind nor a universal transformation slot. |

A declared post-state is part of a transformation description. An actual post-boundary state or changed entity is a fact about the subject. When wording such as *result* carries a separate claim, make its participants and relation recoverable from that use. Acceptance, delivery, publication, and downstream effect remain separate. `U.Transformation` has no generic `ResultRef` or `OutputConditionOrPortRefs` slot.

When the use needs an episteme about the transformation, identify it through C.2.1: claim content, the transformation or another subject as EntityOfConcern, and the effective reference scheme. Add scope, viewpoint, empirical grounding, edition, publication, or representation only when the use separately requires that relation.

#### A.3.4:4.5 - Temporal and problem-to-work questions

| Claim being made | Pattern to use |
| --- | --- |
| positive temporal aspect or temporal-claim adequacy | `C.27.TA` or `C.27` |
| problem-to-work carry-through | `E.18.1`; it carries the identified objects |

#### A.3.4:4.6 - Description And Publication Boundary

A description or representation can convey a transformation or provide evidence for a use. Examples include a dynamics model, diagram, trace and proof.

Use the pattern for the represented claim or publication: for example `A.3.2` for a MethodDescription, `A.3.3` for a dynamics episteme, or `E.24.PUB` for a publication occurrence. Identify the transformation independently of that descriptive or publication relation.

#### A.3.4:4.7 - Formal Transformation And Project-World Realization

A morphism, constructive proof, or formal state transition can correspond to an actual transformation of a formal object within the selected formal substrate. Identify what the substrate allows and which step was taken (§4.1). The formula, expression for a morphism or proof term can represent that step (C.29).

For a physical, clinical, organizational, architectural, documentary, or epistemic change, a formal expression may specify, predict, constrain, or compare the change. Use the definitions to find what a variable represents. It may describe a whole, a relation between parts or a requested setting. For a command to move a part, check what the part did and how that response was recorded. For an actual change, identify the continuing subject and boundary and establish what held before, during and after it (§4.1). If a later claim says that dated `U.Work` caused, realized, or participated in that transformation, apply the routes and stops in `4.2.4` to the named pair.

#### A.3.4:4.8 - Multi-reading source phrase

Try each reading as a claim in its own right (A.3.4.P §4). Follow each action or result named in the phrase to its subject. Which claim would still hold if the proposed change never occurred? Check the evidence for each claim under §§4.1–4.4. For example, consider this sentence.

> "The workflow algorithm transforms the emergency-stop specification, and the proof shows the new plant boundary is safe."

Keep these objects separate:

- the workflow or algorithm may designate a `U.Method` or `U.MethodDescription`;
- the proof is a claim-bearing episteme using a declared formal substrate;
- when claim content changes, the earlier specification episteme and the later specification episteme are distinct C.2.1 identities; `EpistemeEditionRelation` relates them only when its historical-continuation predicate obtains;
- dated editing or review is a `U.Work` occurrence admitted under `A.15.1`;
- edition succession alone establishes no transformation of one continuing episteme. Open A.3.4 only for a separately continuing subject—such as a physical or digital carrier independently identified under its domain identity rule (with expression bearing governed by `E.24.PUB`) or a claim-bearing constituent organization—after naming its boundary, before/during/after facts, and continuity rule; otherwise stop without a transformation claim;
- if revision `U.Work` first constitutes the later episteme, open a separate `A.15.PROD` first-existence question: name the `productIdentitySpecification` episteme, the named applicability predicate or filled local claim that applies it to the candidate basis, subject context, and boundary, the contributing Work occurrence or occurrences, and the work-to-change and change-to-identity predicates or local compound claims. Establish a composite `identityClosingWork` when that particular attribution is made.

  If the product-identity specification is claimed to continue an earlier identity-rule specification, test their separate C.2.1 `EpistemeEditionRelation`. When that relation is unestablished, leave continuity unresolved and evaluate the later identity-rule specification's applicability independently; call it non-continuing only when the applicable continuity rule supports that conclusion.

  Return the applicable `A.6.RCD` stop for either named connection that lacks its required basis;
- a plant change, safety evaluation, assurance claim, gate decision, and publication are separate objects and relations.

If only the proposed wording and proof are available, do not assert a project-world plant transformation. Different claim content gives two epistemes; test their `EpistemeEditionRelation` when historical continuation is claimed. Assert an A.3.4 specification-side transformation only for a separately continuing carrier or constituent organization with its boundary, before/during/after facts, and continuity rule.

If the question instead concerns the later episteme's first existence, use `A.15.PROD` and stop when either direct connection lacks a basis.

The proof can support an assertion only through its evidence or derivation use.

