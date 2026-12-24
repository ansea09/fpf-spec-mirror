---
chunk_kind: "child"
pattern_id: "E.24"
pattern_title: "U.Ontic and Ontic Introduction Discipline"
section_id: "E.24:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.24/E.24__006_solution.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "E.24 — U.Ontic and Ontic Introduction Discipline"
  - "E.24:4 — Solution"
line_start: 130586
line_end: 131111
dependencies:
  - "A.19.ECS"
  - "A.6.0"
  - "A.6.3"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3.5"
  - "C.13"
  - "C.2.1"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.14"
  - "E.17.0"
  - "E.21"
  - "E.24"
  - "E.24.CD"
  - "E.24.PUB"
  - "E.24.UK"
  - "E.8"
  - "E.9"
  - "E.9.DA"
  - "F.18"
  - "U.View"
keywords:
---

### E.24:4 - Solution

The `ClaimGraph` at E.24 defines `U.Ontic` as the FPF kind for a connected action-facing ontology unit.

For a dependent use requiring an adopted unit, establish the decision or applicable rule that made its introduction effective. The introduction decision states its primary subject kind, exact identity, constitution, or recognition rule, a minimal exact relation set needed by dependent use, any identity-bearing direct relation selected by an exact identity assertion, any reusable RelationSignature declarations, rule-content locators, named dependent-use reliance, and non-use boundary.

**Which relations belong?** Start with a set that lets the named users perform their work together. For each relation, what inference, identification or operation would they lose without it? Remove dispensable relations and check what still works. A minimal set has no sufficient proper subset. Tests of single removals establish this when enlargement within the set preserves sufficiency (E.11.DSG). Otherwise joint removal may work where a single removal fails. Least cost requires grounds against alternatives under the stated cost measure. If only sufficiency is established, keep minimality open.

`Connected` is an admission condition. State why each independently defined relation belongs. Identify an identity-bearing relation only when an exact identity assertion selects it.

`Action-facing` means that the connection among rules matters to what a practitioner can understand or do. To choose the relation set, work back from that use. Which wholes and constituents enter the question for each relevant kind of holon? What must the model distinguish at those scales? Consider what the individual rules already establish. If they allow situations with different answers, identify the dependency or condition that accounts for the difference. Show how the proposed rules together, with the facts of a particular use, warrant the needed inference. One existing rule can supply it in full. A question about organizing several practices may require only one new distinction, or may be solvable entirely with existing ones.

A kind’s membership rule alone supplies no further ontology unit. Where direct rules suffice, use them or constitute the bounded account needed (§4.5). Adding an unused relation cannot establish connected coordination.

**When two rules lead to different decisions**, recover the question each was designed to answer. Apply both to the same proposed action with the information available to the practitioner. Which cases would one rule group together that the other would distinguish? Work out whether the proposed action would still achieve its purpose in those cases. Preserve a distinction where losing it would change what the practitioner could safely do or infer. If the two rules serve different purposes, show when to use each. If they make conflicting claims for the same use, compare their grounds with how the subject works (B.5.TC). Correct an unsound rule where it is defined and reconsider the conclusions that used it. While the dispute is open, keep the conclusions that hold on either account and state what would settle the rest.

Keep two layers explicit:

1. **Instance layer.** For each included direct relation kind, state how its actual participants are identified under their subject rules, how they contribute to the obtaining predicate, and which kind conditions that predicate requires. The defining `ClaimGraph` supplies those conditions and the occurrence-identity rule. An obtaining occurrence relates the actual participants satisfying that predicate. Kinds or declaration epistemes can themselves participate when the direct rule admits them; citing them in the decision establishes no such occurrence.
2. **Ontology and declaration layer.** The ontic-introduction decision episteme states which subject kind, identity rule, relation kinds, declaration epistemes, rule-content locators, and dependent-use reliance claims belong in this ontology unit. These are typed claims in the decision episteme. A corresponding world-side declaration-dependency, inclusion, or reliance relation obtains only when its participants satisfy an independently defined predicate. Coordinating the objects in the ontology unit does not establish that occurrence.

The ontology unit is connected when every included relation kind has its instance-layer participants, exact predicate, and defining `ClaimGraph`, every included declaration is tied to the relation use it declares, and every dependent use names the exact identity rule, direct relation rule, or declaration it relies on. The decision marks any identity-bearing edge explicitly. This account of identities, relations, and dependencies establishes ontology-level coordination; it fabricates no relation occurrence among kinds, declarations, pattern descriptions, or the ontic.

Precise coordination does not require a new public kind for every participant. It does require a rule that recovers which object participates, what counts as the same or a different participant, and how it contributes to the relation.

Apply an existing kind criterion wherever the predicate depends on that classification. When a receiver additionally needs typed membership or substitution, A.6.5 requires independently established ValueKinds and complete SlotSpecs; an exact-value example cannot establish the whole range.

A missing identity or obtaining basis blocks the affected relation claim. A missing required range blocks its typed use while leaving separately warranted exact-value uses available. An ontic supplies neither missing basis by being declared.

Named dependent-use reliance states each dependent use, its pattern-description locator when useful, and the identified ontic identity, direct relation rule, or `RelationSignature` declaration on which it relies. A pattern name without that reliance basis is insufficient.

Reidentify one `U.Ontic` by its primary subject kind, the exact identity, constitution, or recognition rule supplied by its defining `ClaimGraph`, and the minimal relation set selected for dependent use. Include an identity-bearing direct relation only when an exact identity assertion selects one.

Only a change to the subject kind, identity rule, or relation set used by a named dependent use can reopen ontic identity; a change in how the subject is described, published, viewed, represented, or named does not. Use the typed object map in `E.24:4.3a` for those neighboring objects.

Compare the included relation kinds by their participant meanings, obtaining predicates and occurrence-identity rules. Unchanged printed names do not preserve a relation whose governing meaning changed. Publishing an existing rule in another expression differs from changing that rule.

Keep the subject under decision separate from every means of stating, presenting, or inspecting it. Open a neighboring row in `E.24:4.3a` only when that object's identity or direct relation changes the current choice or receiving use. A decision or description remains a C.2.1 episteme; availability, viewpoint conformance, and mathematical correspondence do not alter the subject's identity.

Keep direct verbs with their exact subjects and predicates: a designator designates, a reference resolves, an episteme contains claim content, a publication occurrence makes one edition available, a particular expression conveys its required claims for that use, a reusable form constrains that expression, and a carrier bears the expression. The typed map supplies the exact assertion, defining or constraining `ClaimGraph`, pattern locator, and stop for each current object; visible co-occurrence on a card supplies none of them.

When a durable ontic is selected, its branch of the ontic-introduction decision states at least:

- the primary governed subject kind and the named receiving use—such as comparison, preservation, teaching, publication, reference, work, or decision use—for which coherent identity and relation rules matter;
- the exact identity, constitution, or recognition rule supplied by the defining `ClaimGraph`;
- a minimal set of independently defined direct relations, with the use each enables and what would fail without it;
- one identity-bearing direct relation only when an exact identity assertion selects it and its defining `ClaimGraph` states participants, predicate, and occurrence identity;
- any `RelationSignature` epistemes used to declare reusable SlotSpecs for relation-participant meanings reused;
- the current FPF patterns that define or constrain the subject kind, identity rule, and selected direct relations;
- the pattern that defines or constrains the durable ontic;
- the named dependent-pattern reliance: each dependent pattern and the identified ontic identity, direct relation rule, or `RelationSignature` declaration on which it relies without copying that rule or declaration.

A project entity does not fill an ontic. It keeps its own kind and may participate in the ontic's direct relation or in a neighboring direct relation. A SlotSpec belongs to a `RelationSignature` declaration. An assertion or description episteme may designate the world-side participants by value or reference and claim that the direct predicate obtains. The participant, SlotSpec, designation, assertion, and relation occurrence remain different objects.

FPF ontology is therefore not one flat class list and not a collection of filled records. A durable ontic is one connected ontology unit over a small group of direct kinds and relations, linked at the ontology layer by the typed claims in its decision episteme. At the instance layer, only actual participants enter obtaining direct-relation occurrences. The same project entity may participate in relations governed by several ontics without changing its kind or becoming part of a second ontology.

The cost is kernel growth and metamodel risk. Repetition, a reusable layout, or ontology-shaped wording does not make any object a `U.Ontic`. Admit one only when the decision supplies stable identity, the minimal relation set reused across dependent uses, existing-rule-content checks, and a non-use boundary.

Use `E.24.UK` for U-kind admission. Both patterns use the `E24FamilySettlementDecision` schema in `E.24:4.0a`:

- a durable ontic is a connected action-facing ontology unit;
- durable `U.*` kindhood is admitted only through an accepted `UKindAdmissionResult` under that shared schema;
- an ontic may coordinate already admitted kinds; a new kind may reuse an already accepted ontic settlement or be admitted without an additional durable ontic when direct rules suffice for its named uses;
- when the same case needs both a new ontic and a new public U-kind, one atomic co-decision returns a separate `OnticSettlementResult` and `UKindAdmissionResult`; neither is evidence for the other inside that decision;
- every non-ontic object keeps the kind, relation, exact subject assertion, and defining or constraining `ClaimGraph` selected by the typed object map.

Use `E.24.UK` only when a candidate claims durable U-kind force. E.24 consumes its exact accepted result when that result changes the ontic settlement; naming or placement alone supplies neither output.

#### E.24:4.0 - Constructive Foundation And Math-Lens Boundary

If a reader asks where an FPF ontic gets constructive grounding, follow its exact identity or grounding assertion and defining or constraining `ClaimGraph`. E.24 records a locator for that rule and only the relations needed by dependent use; it does not turn declarations, descriptions, publication objects, views, or representations into grounding participants. Their exact predicates, assertions, and rule-content locators remain in `E.24:4.3a`.

For structural identity, recover the subject’s direct identity rule and the construction or whole-forming facts it requires.

Use C.13 when the receiving use needs an inspectable construction account. When B.3.5 coverage is elected or a named requirement calls for that profile, apply the E.14/B.3.5 Working-Model requirements with the branch-specific `validationMode` and `tv:groundedBy` support, including the appropriate reconstructible `Γ_m.sum`, `Γ_m.set` or `Γ_m.slice` trace where that branch requires it.

Each constructor retains its own subject and conditions. A graph, tuple or other mathematical expression of that trace is a separate C.29 representation. The account, profile and representation do not replace the direct identity or construction facts.

For a non-structural ontic, use the exact identity, grounding, or recognition assertion and defining `ClaimGraph` located by its direct subject-pattern reference. Open `E.24.UK` only for U-kind admission, C.2.1 only for an episteme's identity, `E.24.PUB` only for current availability, and the other rows of `E.24:4.3a` only when their selection question is true.

`A.14`, `B.2`, and `A.15.1` carry BORO- and CCO-compatible identity and occurrence discipline. They support the constructive foundation; they do not create a separate durable-kind ontology.

Before a dependent pattern relies on the ontic, classify each current object with `E.24:4.3a`. The selection question—not a shared label or visual container—decides whether the object is a world-side participant, relation occurrence, reusable declaration, claim-bearing episteme, publication object, view or representation, source expression, or durable ontology unit.

An encountered card illustrates the rule. Its claims, reusable layout, diagram elements, and carrier are separately governed only when their own identity and direct relation are established; the word `card` identifies none of them and does not make the collection an ontic.

When several current pattern descriptions already contain rule content for the same project concern, select an ontic only if one exact identity rule and minimal relation set must be reused across their dependent uses. Keep every otherwise current object in its `E.24:4.3a` row; shared topic or proximity cannot fuse their kinds. At the ontology layer, state reliance on exact relation rules without inventing an occurrence whose participants are the kind, pattern, or ontic.

Gather the evidence in this order. Select the disposition after the first four steps:

1. **Current case and stable decision subject.** Start from what the recipient must understand, decide or do. Identify the working expression or source claim and the independently identifiable candidate entity, proposal episteme or source construct on which this decision bears. State its direct identity rule and keep it as the decision episteme's EntityOfConcern. Record source-use status and provenance when the decision relies on the source.
2. **Existing-governor reuse and non-duplication.** Name the current direct patterns checked by value. State which current claim they already close, or the exact coordination they fail to supply. Reject a new umbrella when it would merely rename those governed objects or copy their rules.
3. **Identity, constitution, or recognition.** State the exact rule supplied by the subject pattern and what would reidentify the subject across the receiving use. Do not replace several required facts with an invented universal relation.
4. **Identity, relations, and dependent use.** Use `E.24:4.3a` to classify only the objects that the dependent use consumes. Name each needed direct relation, its exact predicate and definition source, any relation that the subject’s identity rule selects as identity-bearing, the rule for identifying an occurrence of that relation, each declaration reused, and each dependent assertion's exact reliance basis. Omit every neighboring map row whose selection question is false.
5. **Disposition, branch result, and boundary—fill last.** Keep the decision EntityOfConcern from step 1. From steps 1–4, record exactly one branch payload: the closing assertions and direct patterns; the bounded episteme, its declared use, and stop; the selected ontology-unit individual and subject pattern; or the unresolved reason and missing evidence. Add an explanatory overread only when it passes F.19:4's full independent-ground, plausible-reader, contribution, and smallest-clear-correction test.

A relation-participant meaning belongs in one selected direct relation only when its predicate depends on an actual participant making that contribution. The defining `ClaimGraph` must state how the participant is identified independently of a declaration field and state any classification condition the predicate uses. When typed reuse is needed, a compatible `RelationSignature` additionally declares an independently governed participant kind as the SlotSpec's `ValueKind`. Another entity remains under its own direct relation when that relation already expresses the needed use. Reuse pressure can justify a `RelationSignature`; it cannot turn a neighboring relation, record field, or mathematical operand into a participant or SlotKind of another relation.

Optional-in-use status belongs to a declaration or description. It does not mean that a world-side relation occurrence has an unfilled participant. A missing designation leaves the assertion incomplete or the participant unknown to the current user. It does not show that the participant is absent, and it does not make the direct predicate obtain or cease.

Not every ontic needs every map row. Open one only when its selection question changes the named receiving use; otherwise omit it and keep the object under its subject pattern.

Keep annotation proportional. E.24 calls for recovery only where wording can change ontic identity, a direct relation, participant meaning, a reusable SlotSpec declaration, a description claim, admissible use, or the reliance basis of a dependent pattern. If readable domain prose already preserves those objects, do not replace it with declaration syntax merely to show that an ontic exists.

FPF patterns may define or constrain a kind or predicate, state an admission test, frame a judgement, or give practical guidance. That does not make every pattern episteme a `U.MethodDescription` or every subject a `U.Method`. An engineer-manager uses the applicable claims and guidance to decide what can be done, claimed, relied on, repaired, compared, or stopped.

If the current claim says that an E.24 episteme describes an ontic-introduction Method, apply A.3.1 and A.3.2 to identify that Method and show that the episteme substantively describes how it is done. The accepted ontic-introduction decision supplies the object discipline for those practical choices.

Precision restoration uses the same discipline without turning it into lexical style. First recover the source-side entities, direct relations, assertions, descriptions, and defining or constraining `ClaimGraph` sources compressed by the wording. Then repair toward a current FPF ontic only when one accepted ontic-introduction decision states how those objects are coordinated. If no such ontic exists, state the exact subject assertions, cite their pattern-description locators, keep only the needed claims in a bounded local episteme under C.2.1, or open an E.24 ontic-introduction decision.

When a source expression opens the ontic-introduction question, preserve its source-to-use path independently of the ontology disposition. Name the exact expression and its source episteme; name the source publication occurrence when availability through that occurrence matters; recover the entities, relations, and claims actually carried forward; and set the source-use status to quote-only, reduced use, or one selected stronger use with the smallest condition that licenses it.

Keep that trace beside a durable-ontic, bounded-episteme, or direct-use disposition whenever both are current. If no governed payload has been selected, mark the ontology disposition unresolved and retain source-only inquiry material rather than treating provenance as an ontology answer.

When a stronger-use condition occurs, reopen the source expression through `C.2.P` or the direct source-use pattern instead of treating the repaired noun as a substitute for the source relation.

When an `E.10.ARCH` wording-use restoration row opened the case, retain its four coordinates inside that source-to-use trace: `semanticAreaBaseConcept` is the source cue, `semanticArea` is the selected Part-F row or bounded row-set, `semanticAreaSenseFamily` prevents theme-level overgeneralization, and `ontologicalNeighborhood` is the applicability neighborhood used to recover the subject kind, relations, and subject patterns. These are coordinates of the wording repair under E.8 and E.10.ARCH. They are not components or identity criteria of `U.Ontic`; a subject discovered directly through engineering work does not need them.

The defining `ClaimGraph` located at E.24 states the admission conditions for `U.Ontic`, and E.24 gives practical guidance for the decision. The ontology unit, its identity rule, selected direct relations, declarations, claim-bearing epistemes, publication occurrences and forms, carriers, views, and representations remain distinct. Self-use does not establish a `U.MethodDescription`; apply A.3.1 and A.3.2 only when a separate Method and MethodDescription claim matters.

#### E.24:4.0a - Shared E.24-Family Settlement and Atomic Co-decision

E.24 and E.24.UK use one settlement schema without changing its requirements. `MinimalGovernedRelationSet` means an inclusion-minimal set of independently defined direct-relation rules sufficient for the named uses. It does not require one universal head relation. `IdentityBearingDirectRelationIfSelected` is filled only when an exact identity assertion under its defining `ClaimGraph` selects such a relation; otherwise it is explicitly `none`.

```text
E24FamilySettlementDecision:
  DecisionEpistemeIdentity:
    ClaimGraph:
    EntityOfConcern: one independently identified pre-judgment candidate entity, proposal episteme, or source-construct entity; unchanged by the disposition.
    EntityOfConcernIdentityGovernor:
    EffectiveReferenceScheme:
  CandidateInputs:
    ReceivingUseAndVisibleResult:
    PrimaryGovernedSubjectKind:
    SubjectIdentityConstitutionOrRecognitionRule:
    CandidatePublicSpellingIfAny?: naming pressure only; it establishes neither the governed object nor admission.
    ProposedDurableUKindIfAny:
      GovernedIndividuals:
      DurableMembershipRuleAndReferenceScheme:
      IntendedExtentAndNonMemberBoundary:
      RootInclusionImplicationIfSameIndividualDependent?:
      ExactDependenceRelationAndDiscriminatorsIfIdentityDependent?:
    ExistingGovernorAndNonDuplicationResult:
    MinimalGovernedRelationSet:
      DirectRelationKind:
      ParticipantMeaningsAndIdentificationRules:
      KindConditionsRequiredByPredicate:
      ObtainingAndOccurrenceIdentityRule:
      DirectGovernor:
      DependentUseEnabled:
    IdentityBearingDirectRelationIfSelected: exact direct relation entry | none.
    ReusableDeclarationsActuallyConsumed:
    NamedDependentPatternReliance:
    NonUseBoundary:
    ReopenCondition:
  Outputs:
    OntologyDispositionResult?:
      Disposition: subject-pattern-use | bounded-local-episteme | durable-ontic | unresolved-stop.
      DirectUseResult?:
        ExactClosingAssertionRefs:
        DirectPatternLocators:
      BoundedEpistemeResult?:
        BoundedEpistemeRef:
        DeclaredUseAndStop:
      DurableOnticResult?:
        OnticSettlementResultRef:
        SelectedOnticRef:
        OnticSubjectPatternLocator:
      UnresolvedResult?:
        UnresolvedReason:
        MissingEvidenceOrRuleRefs:
    OnticSettlementResult?: # only for a selected durable ontic, or the explicit bootstrap case
      OnticSettlementResultRef:
      SelectedOnticRefOrBootstrapSchemaRef:
      PrimaryGovernedSubjectKind:
      SubjectIdentityRule:
      MinimalGovernedRelationSet:
      NamedDependentPatternReliance:
      NonUseAndReopenBoundary:
    UKindAdmissionResult?:
      UKindAdmissionResultRef:
      AdmissionDisposition: root | same-individual-dependent | identity-dependent | reuse | local-kind | reject.
      SubjectPatternLocator:
      DurableMembershipAndExtentResultIfPositive?:
      BranchSpecificResultRef: exact membership/inclusion/dependence result required by the admission branch; an ontic result only when consumed.
      NonUseAndReopenBoundary:
  DecisionMode: ontic-only | U-kind-only | atomic ontic-plus-U-kind.
```

When the E.24 ontology-disposition question is current, fill exactly one branch field inside `OntologyDispositionResult`; the decision EntityOfConcern remains fixed and the selected payload stays in that field. A changed result changes the decision's ClaimGraph and therefore identifies another decision episteme under C.2.1; state any edition continuity explicitly.

In `ontic-only`, cite the already accepted U-kind result consumed by the ontology-disposition decision and omit a new `UKindAdmissionResult`. A direct-use or bounded-coordination conclusion returns no new `OnticSettlementResult`.

In `U-kind-only`, either cite an accepted ontic settlement needed by the use, or explicitly conclude that no additional durable ontic is needed and record the sufficient direct-use or bounded-local-episteme disposition. The positive admission still requires every E.24.UK membership, extent, witness, need, non-duplication and branch-specific condition. Its result does not require creating a sibling ontic.

Use `atomic ontic-plus-U-kind` only when both new outputs are independently needed. Evaluate them from common candidate inputs; neither is prior evidence for the other, and they remain provisional together while either required branch is unresolved.

If one branch fails, preserve independently valid existing objects and return the exact gap. If the tests instead establish that no additional ontic is needed, select the explicit `U-kind-only` branch with its direct-use or bounded-coordination grounds; do not call an empty ontology unit connected or drop a required dependency.

The bootstrap co-decision is `E24-CO-UONTIC-BOOT-01`. Its EntityOfConcern is the exact source-construct entity defined by E.24:4 for the kind `U.Ontic`; it does not presuppose an admitted `U.Ontic` or a pre-existing ontic instance.

From that common input it returns two distinct accepted outputs: `E24-OS-UONTIC-BOOT-01`, which accepts this shared settlement schema as the direct rule for identifying future ontology-unit individuals, and `E24UK-AR-UONTIC-BOOT-01`, which admits the root kind `U.Ontic`.

The schema, pattern, decision episteme, and kind are not thereby instances of `U.Ontic`; each concrete ontology-unit individual still needs an ordinary `OnticSettlementResult`. No relation-about-relation or relation from the kind to itself is invented for the bootstrap.

E.24 is compatible with modular ontology and ontology-design-pattern practice: modular ontology libraries and ontology design patterns show why reusable small ontology structures matter, and recent process-modeling work reports loss of reuse when process patterns remain implicit. E.24 is narrower and more FPF-specific: it governs the decision whether FPF should introduce a durable action-facing ontic, rather than importing an external microtheory or treating every reusable repair table as ontology.

If the three resolved ontology dispositions need reusable comparison, use `A.19.ECS` to construct the evaluation `CharacteristicSpace`: retain the current subject assertions and relations, add one bounded local episteme for a declared use, or add a durable ontic with its own rule content.

The `A.19.ECS` locator establishes neither a Method nor a MethodDescription; apply A.3.1 and A.3.2 only if those identities matter. E.24 supplies the candidate dispositions and their ontic constraints, while characteristic selection and evaluation remain separate A.19.ECS assertions.

Source-use status remains an independent provenance choice, not a fourth candidate, and a comparison result does not establish ontic identity.

Within this split, the rule content located at E.24 states the distinction among the ontic, the claim-bearing decision episteme, reusable declarations, and publication-side objects, plus the ontic-introduction decision needed before dependent uses rely on a durable ontic. Publication-section rules, adequacy scales, wording-use restoration rules, and evaluation of the resulting FPF pattern-set structures remain separate exact assertions whose `ClaimGraph` sources are located through the neighboring patterns named above.

Use the current split this way:

- use `E.24` for `U.Ontic` identity, the primary governed subject kind, exact identity or constitution rule, minimal governed relation set, subject patterns, named dependent-pattern reliance, and non-use boundary;
- use `E.24.CD` when the current problem is detecting and characterizing an apparent subject before deciding whether it should enter an E.24 ontic-introduction decision at all; `E.24.CD` supplies detection and characterization only and selects no E.24 disposition. `Local use frame` is not an E.24 disposition: recover whether the payload needs direct subject-assertion use, a bounded local episteme under C.2.1, a durable ontic, or an unresolved stop; record any source-use status separately.
- use `E.24.PUB` when the current problem requires distinguishing the ontic, an ontic-description episteme, exact E/A/U/X/C publication, reusable form conformance or independently identified carrier; use `E.17.0` for `U.View` membership, A.6.3 for source-to-receiving construction, A.6.3.RT/A.6.3.RT.OE for expression construction and C.29 for a mathematical lens;
- use `A.19.ECS` only when the contested question is how to construct an evaluation `CharacteristicSpace` for comparing the resulting FPF pattern-set structures after retaining the subject-pattern relations, adding one bounded local episteme whose claims cite them for a declared use, or adding a durable ontic and its subject pattern.

Questions about candidate detection, publication discipline, and contested evaluation remain separate exact subject assertions under their own defining or constraining `ClaimGraph` sources. E.24 governs the ontic-introduction decision.


Introduce or rely on a durable FPF ontic only after the ontic-introduction decision satisfies four checks.

#### E.24:4.1 - Check 1: Existing Rule-Content Check

Name the current claim under decision and ask whether an existing exact defining or constraining `ClaimGraph` already states its rule content.

Use existing rule content first. If the case is method semantics, resolve the defining `ClaimGraph` located at `A.3.1`; if it is method description, use `A.3.2`; if it is mechanism meaning, use `A.6.1` and `E.20`; if it is work planning or dated work, use `A.15.2` or `A.15.1`.

For evidence, gate, source, assurance, decision, release, publication, or another case, name the exact current subject assertion and its defining or constraining `ClaimGraph`, with the pattern id only as locator, before selecting direct rule-content use. If no current rule content can be recovered by value, that disposition is unavailable; use the other E.24 dispositions rather than treating the topic word as authority.

Do not introduce a durable ontic only because several patterns are near each other or because one source word appears often.

For a candidate relation kind, recover the exact participants and test the current direct relations against their exact predicates, assertions, and defining `ClaimGraph` sources. If one direct relation closes the named dependent-use claim, use that settlement and stop.

If none closes it, `A.6.RCD` may derive the needed claim and return a local-claim, predicate-definition, derived-kind-candidate, or primitive-kind-candidate disposition. A local compound claim or reusable predicate-definition episteme is not a relation kind.

A derived-kind candidate proceeds only with a proposed direct subject settlement of its base dependencies, obtaining, applicability, and occurrence identity; a primitive candidate proceeds only with a candidate standalone defining `ClaimGraph` that supplies its own obtaining and occurrence identity. E.24 uses the direct settlement or A.6.RCD result and does not repeat the derivation method.

#### E.24:4.2 - Check 2: Stable Identity Test

A candidate qualifies as a durable ontic only when it has stable identity beyond one local wording issue, source expression, or bounded local episteme used for first explanation.

Ask:

1. What exact candidate entity, proposal episteme, or source-construct entity is independently identifiable before judgment, and what direct rule identifies it as the fixed EntityOfConcern of the decision episteme?
2. Which exact result payload follows from each available disposition without replacing that fixed EntityOfConcern: closing assertions, a bounded episteme, a selected ontology-unit individual, or an unresolved reason?
3. What changes the identity of that ontic?
4. What does not change ontic identity, even if an ontic-description episteme, publication form, notation, view, or presentation carrier changes?
5. Which direct world-side relations and grounding conditions are required for identity?
6. Which dependent patterns may rely on that identity?

If durable identity is not established, use an existing assertion or a bounded local episteme under C.2.1 when it meets its threshold in §4.3. Otherwise return the unresolved question about the identified decision subject. If no decision subject can be identified, retain the inquiry material.

Test the invariant against the subject before filling a relation field:

| Governed subject | Identity, constitution, or recognition rule | Relation-set consequence |
| --- | --- | --- |
| Holon or System | A.1's exact candidate, constituents, constructive part relations and assembly, reidentification, characteristic of the whole, larger-assembly compatibility, and any kind-specific condition | keep those facts under their subject patterns; A.1 explicitly forbids compressing them into one universal relation signature |
| Method | A.3.1's semantic way-of-doing identity and any independently governed method-holarchy facts | name only the direct relations needed by dependent method use; no head relation is presumed |
| Work | A.15.1's dated occurrence identity and continuity rule | performer, enacted method, affected referent, resources, and results stay under their exact direct relations or A.6.1 bindings |
| Transformation | A.3.4's independently identified actual bounded change at the selected resolution | work, flow, production, representation, and receiving-use relations remain separate; no core relation is invented |
| Episteme | C.2.1's constitution rule | `EpistemeConstitutionRelation` is identity-bearing because C.2.1 explicitly selects it; empirical grounding, edition, conformance, and publication remain neighboring relations |
| Relation | A.6.REL plus each direct relation pattern's obtaining and occurrence-identity rule | the ontology unit coordinates common occurrence discipline with those direct rules; no relation-to-relation head occurrence is required |

#### E.24:4.3 - Check 3: Direct Relation and Declaration Test

An ontic-introduction decision identifies each direct relation needed by the selected use before it introduces reusable SlotSpecs in a separate `RelationSignature` episteme. It singles out one identity-bearing relation only when the subject pattern does.



Choose the branch with three observable thresholds before opening the ontology object map:

- **Direct use closes the case** when current assertions and their warranted connection give the recipient the answer. Point to the assertions and how they apply. They can concern different subjects.
- **A bounded local episteme is needed** when the recipient needs the claims as one identifiable account of one subject, for instance to revise or cite their joint conclusion. Reuse an adequate account or constitute it under C.2.1. Each claim retains its direct governor.
- **A durable ontic is needed** when multiple current patterns require the same independently identified ontology unit and would otherwise duplicate or disagree about its identity, constitution or necessary relations. Check existing settlements first. Repeated citations or shared words alone give no such reason.

A crew choosing a pump instruction may need the equipment identity, the revision in force and the crew’s permission together. Those claims can settle the crew’s decision. If a known consumer may require their package as a reusable ontology unit, identify the dependence and resolve the durable question to the extent the evidence permits. An unknown unrelated use leaves the crew’s established result intact. When a missing fact could change the disposition, state that fact and the scope left open. Source provenance has its own status under §4.0 on every branch.

Use this short card to keep the effort of first use low. State the recognizable situation, the use that must close, and the exact subject; run the three thresholds; then fill `ontologyDispositionResult` last. Work and decision are examples of receiving use, alongside comparison, preservation, teaching, publication, and reference use.

Treat a filled card as the decision episteme only when its claim content, fixed pre-judgment `decisionEntityOfConcern`, and effective ReferenceScheme are recoverable under C.2.1. The branch payload is a result about that candidate, not the candidate's replacement. If the result later changes, identify the changed ClaimGraph as another decision episteme and state any edition continuity separately.

A working phrase, topic cluster, draft heading, or list is not that subject. If no candidate entity, proposal episteme, or source construct is independently recoverable, the card remains an inquiry prompt.

```text
OnticIntroductionFirstUse:
  currentSituation: one recognizable sentence naming the current claim or source expression.
  receivingUse: the exact comparison, preservation, teaching, publication, reference, work, decision, or other use that must close.
  decisionEntityOfConcern: one independently identified pre-judgment candidate entity, proposal episteme, or source-construct entity; it stays fixed across the branch result.
  decisionEntityOfConcernGovernor: the direct rule that identifies that candidate before judgment.
  branchThresholdResult:
    directUseCloses: state yes, no or unresolved. Name the assertions, their governors and how they settle the use.
    boundedCoordinationNeeded: state yes, no or unresolved. Identify the claims to read together, the subject and receiving use they cover, and any known dependence that could change this disposition.
    durableReuseNeeded: state yes, no or unresolved. Identify the patterns requiring the same unit, the recurring disagreement or duplication its settlement would prevent, and any existing adequate settlement.
  ontologyDispositionResult:
    disposition: fill last from those thresholds: subject-pattern-use | bounded-local-episteme | durable-ontic | unresolved-stop.
    directUseResult?: exact closing assertions and direct pattern locators.
    boundedEpistemeResult?: exact bounded episteme, its declared use, and stop.
    durableOnticResult?: exact ontic-settlement result, selected ontic, and subject-pattern locator.
    unresolvedResult?: exact unresolved reason and the missing evidence or rule.
  sourceUseStatusIfCurrent?: quote-only | reduced use | selected stronger source use; omit when no source-use claim is current and keep exact provenance when it is.
  blockedLocalOverread?: only an independently grounded plausible overread whose correction changes the receiving use, under F.19:4.
```

Every candidate receives one truthful branch result. Ordinary direct, bounded, and unresolved cases stop at this card: direct use needs only the applicable claims and their connection, and bounded use adds only the C.2.1 coordination required by that use. Omit source, publication, view, representation, Work, U-kind, and other neighboring-object fields when no such claim is current; absence is enough and needs no blank or `not current` value.

##### E.24:4.3a - Authoritative Typed Object Map

Open only the rows whose selection question is true for the chosen branch. Later sections refer back to this map.

| Object class | Selection question | Record by value and subject pattern |
| --- | --- | --- |
| World-side participant | Does an obtaining predicate require this actual object in one participant meaning? | actual object and its independent identity rule, participant meaning, any kind condition required by the predicate, and the direct relation pattern; a SlotSpec or designation is not the participant |
| Relation occurrence | Is the current claim that one direct predicate obtains among actual participants? | relation kind, participants, obtaining condition, occurrence identity, and direct governor; use this row for each such assertion needed |
| Reusable declaration | Does another use need the same participant typing without asserting an occurrence? | `RelationSignature` episteme and only the reused `SlotSpec = <SlotKind, ValueKind, refMode>` declarations under A.6.5 |
| Claim-bearing episteme | Does the receiving use need an identifiable assertion, description, decision or joint account? | C.2.1 identity, exact EntityOfConcern, ClaimGraph, effective ReferenceScheme, declared use, and stop; a bounded episteme governs no new ontology |
| Durable ontology unit | Must multiple current patterns reuse one independently identified unit or otherwise duplicate or disagree about identity, constitution, or the minimal relation set? | ontology-unit individual, primary subject kind, identity or constitution rule, minimal relation set and governors, governing ontic pattern, E.24.UK result when current, and dependent reliance |
| Publication object | Is availability of one selected episteme to an audience current? | under E.24.PUB/E.17, distinguish E, audience and use declarations, exact expression X, carrier C and the obtaining publication occurrence; reusable form F and its conformance apply when selected; keep broader availability at its actual quantified granularity |
| View | Does one identified episteme conform to an exact viewpoint for the receiving use? | E.17.0 conformance for the same episteme as `U.View`; A.6.3 construction only when that history is current; viewpoint use does not change episteme identity |
| Representation | Does a modeling or reasoning use need a correspondence? | recover the representation, its elements, operative conventions and correspondence to the independently identified subject; A.6.3.RT and A.6.3.RT.OE govern expression construction, with C.29 additionally governing a mathematical lens and inference |
| Source expression | Does source wording or provenance change what use is authorized? | exact expression, source episteme, current source publication occurrence when relevant, carried content, source-use status, admissible use, and smallest stronger-use condition |
| Dependent-pattern reliance | Does another current pattern consume this accepted result? | that pattern and the exact ontic identity, direct relation rule, or reusable declaration it relies on; do not copy the rule |

Before opening the full `OnticIntroductionDecision` form, run two checks.

First, state the subject's identity, constitution, or recognition rule and a minimal relation set the named dependent use needs. For every included direct relation, write one readable sentence naming its participants and predicate; mark it identity-bearing only when its subject pattern does. Only then declare `SlotKind`, `ValueKind`, and `refMode` under A.6.5 for a relation whose typed reuse is current; when `refMode` is a `RefKind`, name that declared `RefKind`.

Second, treat bare *role* as an E.10.ROLE trigger and ask only whether the current ontic decision has confused a world-side participant, a local system-role kind and its A.2/C.3.2 classification, an exact A.2.1 assignment occurrence, or a declaration-local participant meaning in an A.6.5 reusable declaration. Keep the participant under its direct subject pattern and use F.6 only when Work attribution is current. E.24 does not reconstruct any assignment signature or occurrence rule, and bare *role* supplies no common head for these objects.

When an encountered card, table, schema, diagram, or record is current, apply the selection question in `E.24:4.3a` to each proposed use. Visible shape and field co-occurrence identify no episteme, publication object, representation, relation kind, or obtaining occurrence. Only an identified `U.System` performs description, rendering, or publication work.

Introducing an ontic organizes kinds, direct relation rules, declarations, and named dependent-pattern reliance in FPF. It does not create or individuate any project-side relation occurrence. For each such occurrence, apply the direct predicate and domain identity rule under A.6.REL. A designator may designate the already reidentified occurrence; a governed reference may resolve to it; an assertion or description episteme may carry a claim and designation about it. A publication occurrence makes one selected episteme edition available. Under terms that make authorized publication the act of putting a rule or appointment into effect, establish those terms and the qualifying act. For a report about a separately arising occurrence, establish that occurrence on its own grounds.

Worked durable-branch replay:

Use this replay only after the first-use thresholds select a durable ontic. Its pre-judgment subject is `EpistemeOnticProposal_v1`, identified under C.2.1 by `EpistemeOnticProposalClaims_v1` about source construct `E24-Episteme-Ontic-Candidate-v1` under `FPF-Ontic-Proposal-Scheme-2026`; it exists before and is not identical to the selected `EpistemeOntic`.

The replay applies the object map to a pump-maintenance specification. C.2.1 selects an identity-bearing constitution relation for the Episteme ontic; the named project triple is one witness. Other ontics use their own identity rule and need not imitate this relation shape.

```text
OnticIntroductionDecisionReplay:
  primaryGovernedSubjectKind: `U.Episteme`.
  receivingUse: FPF authors compare and maintain dependent episteme patterns against one shared identity and relation set; maintenance engineers then apply those rules to the PumpStation37 specification while its grounding, views, evidence, editions, and publications change.
  decisionEpistemeIdentity:
    claimGraph: `PumpMaintenanceOnticDecisionClaims_v1`.
    entityOfConcern: `EpistemeOnticProposal_v1`; this fixed proposal episteme is not the selected ontic.
    effectiveReferenceScheme: `FPF-Ontic-Decision-Scheme-2026`.
  ontologyDispositionResult:
    disposition: durable-ontic.
    durableOnticResult: `E24-OS-EPISTEME-ONTIC-02`, selecting `EpistemeOntic` under E.24.
  e24FamilySettlement:
    decisionMode: ontic-only.
    existingUKindAdmissionResultRef: `E24UK-AR-UEPISTEME-RG-01`.
    onticSettlementResultRef: `E24-OS-EPISTEME-ONTIC-02`.
    atomicCoDecisionRef: none; no new public U-kind is proposed in this replay.
  onticRootIfSelected: `EpistemeOntic`, one designated ontology-unit individual of kind `U.Ontic`. Its identity includes the primary subject kind `U.Episteme`, the exact C.2.1 constitution rule and the minimal relation set below, including each relation's participant meanings, obtaining predicate and occurrence-identity rule. `EpistemeConstitutionRelation` is the selected identity-bearing direct relation. The ontology unit, the kind and each PumpStation37 episteme have their respective identities.
  identityBearingDirectRelationIfSelected: `EpistemeConstitutionRelation`, governed by C.2.1. Its participants are the complete semantic claim content, one independently identified EntityOfConcern, and the effective designation and interpretation rules. C.2.1:4.1.1 recovers and compares the two epistemic constituents; the subject pattern identifies the entity. The relation obtains when the scheme makes that content interpretable and evaluable as claims about the entity and the three participants form one claim-bearing whole; their triple identifies the occurrence. The PumpStation37 witness uses the exact content `MaintenanceClaims_v7`, entity `PumpStation37`, and effective rules `StationMaintenanceReferenceScheme_2026`. Those labels require the corresponding content, entity identity, and rules; they are not a classification test for all claim contents or schemes. That project occurrence neither is nor identifies `EpistemeOntic`.
  reusableDeclarationsIfNeeded: C.2.1:4.2.1 supplies the constitution declaration for reusable EntityOfConcern designation with `EntityOfConcernSlot`, `U.Entity` and `U.EntityRef`; :4.3 and :4.5 supply grounding and edition declarations. For typed replacement of constituents, :4.1.2 supplies `NonemptyClaimContent` and `EpistemeInterpretationScheme`, with complete A.6.5 SlotSpecs supplied by the receiving declaration. Those bounded ranges establish neither general `U.ClaimGraph` nor `U.ReferenceScheme` admission. E.24.PUB supplies exact publication and supporting declarations when that typed interface is needed.
  minimalGovernedRelationSet:
    instanceLayer: `EpistemeConstitutionRelation` relates actual claim content G, EntityOfConcern T and effective interpretation R and is identity-bearing; `EpistemeEmpiricalGroundingRelation` connects designated empirical claims with mappings involving the grounding holon; `EpistemeEditionRelation` supplies source-based continuity between distinct epistemes; `EpistemeViewpointConformanceRelation` supplies exact E/P conformance; `EpistemePublicationRelation` supplies exact E/A/U/X/C availability through expression and bearing. C.2.1, E.17.0 and E.24.PUB govern those predicates and identities. E.24.PUB also supplies conditional form conformance, form-mediated claims and broader availability. A.6.3 construction and A.10 evidence use join under their own current governors.
    ontologyDeclarationLayer: this decision episteme says that `EpistemeOntic` coordinates the `U.Episteme` identity rule and those exact relation rules and declarations for the named dependent patterns. It asserts no world-side relation whose participants are `EpistemeOntic`, `U.Episteme`, a relation kind, a signature, or a pattern.
  claimBearingEpistemesIfNeeded: the independently identified `EpistemeOnticProposal_v1` remains the decision's EntityOfConcern. The PumpStation37 episteme and its constitution occurrence are separate consuming witnesses; a separate assertion about that occurrence is added only when that claim is current.
  viewIfNeeded: exact maintenance episteme E is the same individual as a `U.View` only when E.17.0 conformance to exact maintenance viewpoint P obtains; any source episteme and A.6.3 construction remain separate.
  representationIfNeeded: a wiring diagram has identified elements, interpretation and correspondence to independently recovered objects; use A.6.3.RT/A.6.3.RT.OE for expression construction and C.29 when mathematical inference or transfer is required.
  publicationOccurrenceIfNeeded: if the specification is available to the maintenance team for scheduled repair work, identify E, audience declaration A, bounded-use declaration U, particular expression X and carrier C under E.24.PUB. The five participants and maximal continuous interval identify the exact publication; a broader availability claim retains its permitted alternative expressions and carriers.
  publicationFormIfNeeded: name reusable form F and establish `PublicationFormConformanceRelation(X,F)` when the use depends on its rules. For form-mediated availability, the same X must express the required E content, conform to F and be recoverable from C.
  presentationCarrierIfNeeded: independently identify the actual physical or digital entity C as a `U.Entity`, state its file-object, snapshot-value or copy-token identity as appropriate, and establish `PublicationExpressionBearingRelation(C,X)` through its relevant state or realization.
  dependentPatterns: Which question about this same E would the remaining rules leave open? Constitution identifies E. Grounding connects its empirical claims to observations. Edition connects E to its source. Viewpoint conformance tests E against P. Publication establishes access to E for A and U through X and C. Even with the same expression on the same carrier, access can cease. Each connection needs its own grounds.
  blockedLocalOverread: grounding holon, viewpoint, view, evidence, edition work, publication occurrence, form, carrier, and representation are not extra participants of `EpistemeConstitutionRelation`.
```

Record a branch result for each candidate, but ordinary direct, bounded, and unresolved cases stop at the one-screen card. Open the full form only when dependent patterns will rely on a proposed durable ontic, the current claim changes admissible use, or a receiving use needs a replayable reason why bounded C.2.1 coordination was insufficient. The durable branch meets the first condition: multiple current patterns must rely on it.

You can use the following form to publish one claim-bearing ontic-introduction decision episteme. When a guard above opens it, include only rows activated by the selected branch and receiving use. Omit every inactive neighboring-object or assurance row; the labels are prompts, not fields that must be filled, and they are not world-side participants, SlotSpecs, or components of the selected ontic.

```text
OnticIntroductionDecision:
  OntologyDispositionResult:
    Disposition: fill last from the existing-governor, identity, connectivity-or-constitution, dependent-use, and non-duplication evidence; durable-ontic | bounded-local-episteme | subject-pattern-use | unresolved-stop.
    DirectUseResultIfSelected: exact closing assertions and direct pattern locators; detailed governed object below.
    BoundedEpistemeResultIfSelected: exact bounded-episteme reference, declared use, and stop; identity details below.
    DurableOnticResultIfSelected: exact OnticSettlementResult, selected ontic, and ontic subject-pattern locator; settlement details below.
    UnresolvedResultIfSelected: exact unresolved reason and missing evidence or rule.

  SourceUseStatusIfCurrent: quote-only | reduced use | selected stronger source use; omit when source use is not current.
  WorkingSubjectExpressionIfCurrent: wording that opened a source-driven inquiry; never used as an EntityOfConcern without independent identification.
  SourceExpressionUseIfCurrent:
    ExactSourceExpression:
    SourceEpistemeIfRecoverable:
    SourcePublicationOccurrenceIfCurrent:
    RecoveredEntitiesRelationsAndClaims:
    CurrentAdmissibleUse:
    StrongerUseCondition:
    WordingUseRestorationCoordinatesIfE10ARCHOpenedTheCase:
      SemanticAreaBaseConcept:
      SemanticArea:
      SemanticAreaSenseFamily:
      OntologicalNeighborhood:
  DecisionEpistemeIdentity:
    ClaimGraph:
    EntityOfConcern: one independently identified pre-judgment candidate entity, proposal episteme, or source-construct entity; never a result selected by the branch.
    EntityOfConcernIdentityGovernor:
    EffectiveReferenceScheme:
  DirectGovernedObjectIfSelected:
  BoundedLocalEpistemeIfSelected:
    EpistemeIdentity:
    EntityOfConcern:
    ClaimGraph:
    EffectiveReferenceScheme:
    DeclaredBoundedUseAndStop:
  SelectedOnticNameIfAny:
  PrimaryGovernedSubjectKind:
  ReceivingUse: exact comparison, preservation, teaching, publication, reference, work, decision, or other use and how absent coordination changes it.
  SelectedOnticIfDurableDisposition:
  StableIdentityCriterion:
  IdentityOrConstitutionRule:
    DirectGoverningPattern:
  E24FamilySettlement:
    DecisionMode: ontic-only | U-kind-only | atomic ontic-plus-U-kind.
    SharedCandidateInputsRef: exact CandidateInputs block governed by E.24:4.0a.
    ExistingAcceptedOnticOrUKindResultRefsIfReused:
    AtomicCoDecisionRefIfBothNew?:
    OnticSettlementResultRefIfAny?:
    UKindAdmissionResultRefIfAny?:
  UKindOutputIfCurrent:
    SharedDecisionRef: exact `E24FamilySettlementDecision` governed only by E.24:4.0a; do not fill another E.24.UK decision form.
    DecisionMode: U-kind-only | atomic ontic-plus-U-kind.
    ExistingAcceptedOnticSettlementRefIfReused?: cite only an accepted ontic settlement actually consumed by the shared decision. For U-kind-only with no additional durable ontic needed, retain the shared direct-use or bounded-local-episteme result in OntologyDispositionResult above and omit this reference; no new OnticSettlementResult is required.
    UKindAdmissionResultRef: exact `UKindAdmissionResult` output.
    AdmissionDisposition: exactly one value from E.24.UK's closed set: root | same-individual-dependent | identity-dependent | reuse | local-kind | reject.
    BranchSpecificResultRefIfRequired: the exact membership, dependence, reused-kind, local-declaration, or recovered-object result required by that disposition.
    LocalGainCostAndDuplicateOntologyRisk: the decision-changing rationale; not another disposition or decision form.
  MinimalGovernedRelationSet:
    InstanceLayer: for every included direct relation, its actual participants and independent identity rules, participant meanings, required kind conditions, predicate, occurrence identity, direct governor, and named receiving use.
    OntologyDeclarationLayer: the exact decision claims that include each kind, relation rule, declaration, or pattern and state each dependent reliance; an actual declaration-side relation is named only when independently governed.
  IdentityBearingDirectRelationIfSelected:
    DirectRelationKind:
    DirectGoverningPattern:
    ParticipantMeanings:
    ParticipantIdentificationRules:
    KindConditionsRequiredByPredicate:
    ObtainingCondition:
    OccurrenceIdentityRule:
    RelationSignatureIfNeeded:
      SlotSpecs:
  DependentKindsIfAny:
  NeighboringGovernedEntitiesOutsideSelectedRelationSet:
  ClaimBearingEpistemesIfNeeded:
  ViewsIfNeeded:
  RepresentationsIfNeeded:
  PublicationUsesIfNeeded:
    PublicationOccurrence:
    SelectedEpistemeEdition:
    DeclaredAudienceAndBoundedUse:
    PublicationForm:
    PresentationCarrier:
  GoverningPatterns:
    OnticGoverningPatternIfSelected:
    SubjectKindIdentityAndRelationPatterns:
    NeighboringDirectRelationPatterns:
    DirectUsePatternsBeforeNewOntic:
  ExistingGoverningPatternsReused:
  DependentPatternReliance: for each named dependent pattern, the exact ontic identity, direct relation rule, or RelationSignature declaration relied on.
  RelationLabelsThatAreNotNewKinds:
  NonUseBoundary:
```

An ontic-settlement result does not by itself admit a public `U.*` kind; that requires the shared decision's separate `UKindAdmissionResult`. Record a one-screen branch result for every candidate; complete the full form only when one of its three guards is true, and then only by the rows that guard, branch, and receiving use activate.

When typed reuse needs a declaration of one selected direct relation, its `RelationSignature` uses A.6.5 and the E.24 decision defines no second slot discipline; the direct relation retains its exact predicate and defining `ClaimGraph`. A SlotKind names one participant meaning only inside the selected `RelationSignature`, and its ValueKind constrains the admitted kind of the actual participant corresponding to that SlotSpec. Neither the SlotKind label nor its wording decides that kind; an exact participant-kind assertion does.

#### E.24:4.4 - Check 4: Exact Rule-Content and Dependent-Use Test

State:

- the pattern governing the selected durable ontic;
- the exact defining `ClaimGraph` for each relation in the minimal set, and which relation is identity-bearing when an exact subject assertion selects one;
- each dependent pattern and the identified ontic identity, direct relation rule, or `RelationSignature` declaration on which it relies;
- each draft ToC row, planned pattern label, or absent subject-pattern section that remains non-governing.

Naming, publication placement, and evaluation remain neighboring authoring work under `F.18`, `E.8`, `E.9.DA`, and `E.21`. The ontic-introduction decision may point to those next moves, but none establishes ontic identity or replaces the subject pattern.

If the decision selects a durable ontic, write the pattern that defines or constrains it before dependent patterns rely on it. If the decision selects only a bounded local episteme, identify that episteme under C.2.1 and state its non-governing bounded use and claims by value. If no pattern governing the proposed durable ontic is written, do not cite that candidate as governing current FPF use.

#### E.24:4.4a - Recover broad rule-content, provision, and support wording before admission

Do not admit a generic governance, provision, support, or rule-locus ontic merely because several patterns use those words.

First freeze the exact source occurrence and recover what it says by value: an exact subject assertion, defining or constraining ClaimGraph, direct relation, Work occurrence, Method or MethodDescription, promise or commitment content, source use, publication, evidence, assurance, authority, access, or ordinary-language claim.

The recovered C.2.1 assertion is the preservation object for that occurrence; a shared dispatch table, field name, or word family is not.

A broad candidate fails the durable-ontic test when its proposed members have no common identity or membership rule and no non-duplicative receiving use. In that case E.24 supplies no umbrella object. Keep each narrow recovered meaning under its existing pattern and use E.24.UK for the associated U-kind question with an occurrence-local `reject`. The rejection's `RejectedCandidateRecoveryRef` must resolve the exact preserved assertion. If the occurrence has not yet been recovered, leave its material wording unchanged rather than deleting content under a lexical rule.

This rule blocks generic `U.Provision`, `U.Support`, `SupportRelation`, governance relation kinds or occurrences, and rule-locus description kinds unless a later, independently accepted case supplies exact individuals, identity, membership, non-members, and a receiver that cannot use existing assertions and relations. It does not block genuine service-provision Work, operational support Work, evidence support, source use, publication support, human or institutional authority, or another exact relation whose own predicate obtains.

#### E.24:4.5 - Bounded Local Episteme Decision

Use a bounded local episteme when one application family needs a readable coordination of entities and direct relations that are already governed elsewhere, but no new durable ontology unit is justified.

A bounded local episteme is a `U.Episteme` identified under C.2.1, not a new U-kind.

Select one independently identified EntityOfConcern before writing claims. It may be a world-side entity or individuated occurrence under an exact subject assertion, an admitted collection-as-whole or selected `U.Structure`, or an identified source, expression, or pattern-set architecture object. The selection test is the same: every claim must concern that one object.

When claims concern separately identified subjects, keep the corresponding epistemes distinct unless one admitted whole or selected structure gives them a common subject. A recipient can still reason from several epistemes together. Establish how their claims refer to the relevant participants and conditions, and what follows for the original question. A list of subjects settles a request for that list. An account of their interaction needs the relation on which the conclusion depends.

For that bounded use:

- name the application concern, exact EntityOfConcern, and direct pattern that identifies it;
- state why every carried claim concerns that one object;
- identify each other governed entity and direct relation designated by those claims;
- cite the pattern governing each direct relation rather than restating its participant or identity rules;
- state an ontic overread only when its correction passes the F.19:4 test in E.24:4.0;
- reopen the durable test if a dependent pattern requires the identity, constitution or relations of the package itself.

**Positive example.** `Pump37MaintenanceCoordination_v1` has Pump #37 as its EntityOfConcern. Its ClaimGraph may designate the current maintenance plan, dated work, enacted method, and direct relations because every claim explains how this pump is maintained for the named scheduling decision. Pump #37's A.1 identity is independent of the coordinating episteme.

**Blocked example.** The expression `workflow` points variously to a method, work plan, dated work, and transformation-flow structure, but no one identified entity, admitted collection-as-whole, or selected structure yet unifies those claims. Do not make the word or the four-item list an EntityOfConcern. Keep the source inquiry material and split any already valid direct claims until one exact subject is recovered.

Where precision restoration requires a single account of the mapped claims about one subject, a bounded episteme can supply it. Each object and relation retains its governing pattern (`E.24:4.3a`).

