---
chunk_kind: "child"
pattern_id: "B.3.5"
pattern_title: "Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
section_id: "B.3.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.5/B.3.5__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.3.5 — Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
  - "B.3.5:4 — Solution"
line_start: 51907
line_end: 51983
dependencies:
  - "B.3"
  - "C.13"
  - "E.14"
keywords:
---

### B.3.5:4 - Solution

The Working-Model and Assurance layers name E.14's presentation order: the claim first, its needed support accessible underneath. When two models are being compared for abstraction or refinement, use B.5.MR's comparison of their admitted answers.

To propose a relation, take a fact the recipient would have to establish. Which participants or objects does that fact concern? What must hold between them, when and under which rule? State that much. What could leave this statement true while changing the answer or its grounds? An item can move from a warehouse into an assembly without a change of registration. Responsibility for maintaining an unchanged assembly can pass to another operator. Follow the part relations of the system, the constituent operations of a Method or the parts of performed Work as far as their arrangement affects the requested answer. Establish links between these accounts by the facts they assert, such as who performed the installation and which installed equipment the record describes. A direct fact about one relation can already settle a request confined to that relation.

Choose the distinctions to publish from the same question. Can the reader reach the required decision, with its grounds, in all the arrangements the model describes alike? Keep a missing distinction in the statement or in a grounding account accessible when it is needed. If the commissioned conclusion uses several assertions together, establish their compatibility for the items, times and uses it covers. Supply the grounds the recipient needs in any case. For each assertion, check whether the commission, an agreement or an applicable rule prescribes a profile. Where a choice remains, establish who may make it and what they have chosen. If you are to choose, start with the names, rules and sources available to the reader. Trace each assertion to the grounds the reader can reach and derive what these establish about that relation or rule. Repeat with the proposed link and declared mode. Which step can the reader now perform or check, and what would still be missing? Apply CT2R-LOG wherever prescribed or actually selected by those entitled to choose (§9.2).

**Which occurrence does the claim concern?** Start from the rule that makes the relation obtain. Recover the participants and what begins, changes or ends the relation. A later occurrence with the same participants may establish that the relation holds now while leaving continuity open. To reconstruct a complete collection from events, account for every entry and exit that could change its membership during the interval in question. For continuity of one membership, check that occurrence for possible endings. For a claim about one date, a source covering that date and participant may already suffice.

**Where did the contribution enter?** Follow the receiving inference or operation to the result it used. Does the receiving argument include the derivation, use its conclusion as a premise, or just cite the source? To establish a contribution, identify the step it supplies. To show that the answer depends on it, establish what the available alternatives would yield without it.

CT2R-LOG distinguishes an optional link between relation designations from the grounding link and validation flag required for each covered assertion:

1. **Alias link (lexical).**
   **`tv:AliasOf`** may link a local relation designation to the accepted Tech designation of the same relation in that use. The definition in :5 fixes both endpoints and the conditions for using this alternative label. Cite the relation pattern to recover the relation’s meaning.

2. **Grounding link (assurance).**
   Each relation assertion covered by this elected profile carries `tv:groundedBy` according to its relation kind:

   * **ComponentOf, PortionOf, or AspectOf** requires one current C.2.1 construction-trace episteme in the applicable `sum` or `slice` form and `validationMode=axiomatic`. PortionOf uses the measured-portion profile in `C.13:4.1.1`; AspectOf uses the facet profile. Select the trace by the asserted relation. For a measured portion of text, use the portion profile even when a reader could also identify a facet.
   * **Collection belonging under the collection's own rule** requires one current C.2.1 `C.13 set` trace and `validationMode=axiomatic`. The trace reports the collection, the entity, the already established relation, the rule for belonging, and the identity conditions. It does not make the entity a constructive part, make belonging obtain, or prove that separately grounded parthood is impossible.
   * **Other epistemic or constitutive edges** use the support appropriate to their claim: an admissible evidence object for `postulate`, a followable argument for `inferential`, or a qualifying C.13 construction account for `axiomatic`. Constructive grounding is optional in this branch; select the mode from the basis used for this assertion.

3. **Validation flag (author intent).**
   For a covered aggregation rule, establish the model and dependencies (B.3 §§4.4, 5.2). Link the applicability claim to its evidence or derivation (S‑3.a–b). A separate construction claim keeps its own branch. For each covered relation or rule declare `tv:validationMode` as one of:
   * **`postulate`** — pragmatic working claim backed by observations;
   * **`inferential`** — reasoned consequence with a followable argument; or
   * **`axiomatic`** — one inspectable construction account is the declared assurance basis.

The applicable branch above selects the allowed modes and grounding targets. The mode declares the author's justification posture; B.3.3 judges what that support establishes for the receiving use.

Section 6 shows how the assertion, its support and the declared mode differ. Assess expression properties under C.2.3 when needed. A level is published only through an applicable justified profile. Declaring a mode does not alter formality or establish empirical adequacy.

#### B.3.5:4.1 - Inspect correspondence to a target kind or logical representation

When a constructive trace, Working-Model relation and target kind or logical representation must be used together, state the question and the direction of the inference. Trace a designation in the target back through the rule that produced it. Locate the participants, the event or relation recorded and the source of the entry. Compare the arrangements the source permits with what the target can distinguish. If the rule omits a detail, try varying it within those arrangements. If the target describes two arrangements alike, see whether that difference could change the required answer. A dated entry certifying the installation of a pump of an approved class can establish that class for the installation. If it omits the unit identifier, several individual pumps may still fit the entry. For a claim about that unit, find its binding to the installation or give the narrower conclusion. A difference lost in the mapping can be immaterial to another question. An argument covering the relevant arrangements settles whether the inference holds.

**Can the next developer reuse a trial after changing one operation?** For an argument covering a family of methods, establish that the revised method and trial conditions still qualify. For a prediction from a particular run, recover the histories that fit the observation. What led to the returned answer in each? Where that path and its inputs are preserved, [derive the answer from the unchanged operations](https://fpf.tools/B.1.5.CM:4.1). From the first possible departure, derive what the revised method would do, including any new requests and possible replies. Specify what can be held fixed across the change. For each earlier history in scope, check that applying the revision under these conditions gives at least one possible course. If the assumptions conflict, repair that comparison first. Include loss of an input, a blocked start or failure to return an answer when possible. If at least one history fits, the argument covers all continuations of every such history under the revision and all warrant the same conclusion, the evidence suffices for that prediction. If two predictions disagree, look for a fact that distinguishes their paths or a way to test the changed operation.

For equal earlier answers reached by different paths see the fallback comparison in §6.

**Back to the relation claim.** Inclusion in a collection, `methodPartOf` in a reusable Method (B.1.5) and participation in performed Work (A.15.1) can each answer a different question. A Method can include a submethod that a performer skips on a particular input. Even an invocation may leave the answer unaffected. A register of candidates (G.5) establishes only what its rule for inclusion warrants. Under this profile the collection’s `set` trace serves that inclusion claim. Keep submethods and their performances out of structural component trees (A.14).

The optional block records the correspondence and its limits. Use `A.22.CGUS` for a remaining question about potential continuations and their conditions.

```text
StructuralCT2RTypingGroundingUnfoldingStructureBlock:
  unfoldingStructureRef: independently selected A.22 structure, when needed
  workingModelOrConstructiveRepresentationRef:
  targetKindOrLogicalRepresentationRef:
  bridgeRef?:
  constructiveTraceRef?:
  preservedStructure:
  lostOrCollapsedStructure:
  CL_or_CLk?:
  admissibleReuse:
  blockedSubstitution?:
  evidenceOrProofLinkageRef?:
```

When the receiving use needs a selected A.22 structure, `unfoldingStructureRef` names it. Recover its constituents, obtaining relations, applied constraints and named selection/use frame under A.22.

`StructuralCT2RTypingGroundingUnfoldingStructure` is a local designator for that selected structure used to inspect this construction-to-typed/logical projection.

Any A.22.CGUS qualification is tested separately under its potential-continuation rule; a local name or record does not establish it. C.13 supplies constructive-trace content and C.3 the kind intent, extent and subkind content used.

When an inadequate working account requires general diagnostic recovery of the subject construction, use `A.7.1`. That return may stop at a relation, system-role assignment, state or capability, Work occurrence, holon recognition, or the pattern for another subject without opening this structural CT2R specialization.

`workingModelOrConstructiveRepresentationRef` names the relation, trace, model, or representation being carried. `targetKindOrLogicalRepresentationRef` names the typed or logical target. `bridgeRef` is required when this use claims or consumes an obtaining semantic Bridge under F.9 or a kind correspondence under C.3.3.

`CL_or_CLk` is required when the consumed assurance/calibration account requires that value. Entity, scheme, plane or notation changes alone establish no crossing; a same-sense unit conversion requires neither invented endpoints nor a Bridge. CL does not by itself authorize use.

In `preservedStructure`, name the relations or distinctions the recipient can recover from the new account. In `lostOrCollapsedStructure`, show what the source distinguished that this account leaves open. For instance, a record may still identify the installed class but no longer tell the maintenance crew which pump to service. Use the installation and replacement history to identify the unit present at the time of service. Check that the service history concerns that unit. A serial number can help if it distinguishes the units in question.

Evidence linkage remains with B.3 evidence and assurance subject patterns; proof linkage remains with the proof or mathematical subject pattern. The unfolding block only makes the structure of the passage inspectable.

