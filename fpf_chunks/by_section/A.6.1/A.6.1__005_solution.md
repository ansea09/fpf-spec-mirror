---
chunk_kind: "child"
pattern_id: "A.6.1"
pattern_title: "U.Mechanism - Reusable Law-Governed Operation Declaration"
section_id: "A.6.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.1/A.6.1__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.1 — U.Mechanism - Reusable Law-Governed Operation Declaration"
  - "A.6.1:4 — Solution"
line_start: 20716
line_end: 21039
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "A.6.0"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "C.3"
  - "E.10"
  - "E.10.ARCH"
  - "E.20"
  - "E.24.PUB"
  - "F.18"
  - "F.9"
  - "G.11"
keywords:
  - "AdmissibilityConditions"
  - "LawSet"
  - "OperationAlgebra"
  - "U.Mechanism"
  - "application binding"
  - "operation application"
  - "operation declaration"
  - "realization"
---

### A.6.1:4 - Solution

Use `U.Mechanism` as the dependent durable U-kind for a reusable law-governed operation declaration episteme. Identify it through C.2.1. Put operation vocabulary, typed argument and result declarations, application rules, laws, admission conditions, and applicability in its content.

Keep each actual application and binding, realizing entity and realization occurrence, method, Work, evaluation, evidence, description, representation, and publication as its own object or relation. Section 4.7 handles each question under the pattern that can identify it.

**Local mechanism mantra.** *Name the operation family and subject. Declare arguments, results, application rules, laws, admission conditions, and applicability. Bind actual values only in one independently identified application. State a realization relation only when a named realizer provides the operations, enforces admission and preserves the laws in scope. Keep method, work, evidence, description, and publication separate.*

This mantra is Plain recall wording. Its imperatives summarize the distinctions; any prescribed order of performed work belongs to the direct method-description or work-plan pattern.

When a receiving question concerns available continuations and their conditions, use A.22.CGUS's ordinary branch. Continue to formal qualification only when a named later use needs structure identity or replayable results; then identify the A.22 structure, its local loci and at least two potential continuations under the selected relations and constraints. A post-qualification presentation may show one traversal as a separate `DemonstrativeUnfoldingSlice@Context`.

#### A.6.1:4.1 - Admit and identify U.Mechanism

`U.Mechanism` is a dependent durable U-kind governed through `U.Signature` and therefore through `U.Episteme`. To compare identities, resolve `EntityOfConcernRef` and compare the subjects it designates. Two differently written references can identify the same operation family. The three terms below stand for the interpreted content, that subject and the effective interpretation rules.

```text
<content, EntityOfConcernRef, effectiveReferenceScheme>
```

The dependence reuses the `U.Signature` identity settlement and subject pattern. It is not parthood and does not make `U.Mechanism` a root beside `U.Episteme`.

Use this early object-and-relation guide:

| Current object | Reading |
|---|---|
| `U.Mechanism` | The reusable declaration episteme governed here. |
| declared operation family | The subject identified by `EntityOfConcernRef`; its direct kind is preserved. |
| realizing entity | The entity claimed to realize the declaration; it keeps its own direct kind. |
| mechanism-realization relation | The direct relation between the mechanism episteme and a realizing entity under stated scope and time. |
| mechanism description | A C.2.1 episteme about the `U.Mechanism` episteme when such meta-description is needed. |
| mechanism publication | An E.24.PUB use that presents the episteme without changing its identity. |

A part that performs an operation retains its own kind. [Which description could several evaluations reuse?](https://fpf.tools/A.6.1:5.7)

#### A.6.1:4.2 - State mechanism content

The following is a conceptual content outline, not a mandatory record or publication layout.

```text
U.Mechanism content:
  EntityOfConcernRef
  effectiveReferenceScheme
  SubjectKind
  RangedValueKind
  ResultKind?
  SliceSet?
  ExtentRule?
  OperationAlgebra:
    OperationDeclaration*:
      operationDesignator
      ArgumentDeclaration*:
        argumentDesignator
        argumentMeaning
        ValueKind
        bindingDesignationRule
        bindingPredicate
        cardinality?
      ResultDeclaration*:
        resultDesignator
        resultMeaning
        ValueKind
        bindingDesignationRule
        bindingPredicate
        cardinality?
      ApplicationPredicate
      ApplicationIdentityRule
      ApplicationExtentRule
  LawSet
  AdmissibilityConditions
  Applicability
  SignatureManifest?
```

The content components have distinct jobs:

| Content component | Meaning and use |
|---|---|
| `EntityOfConcernRef` | Identifies the declared operation family. |
| effective `ReferenceScheme` | The operative rule collection, a C.2.1:4.1.2 `EpistemeInterpretationScheme` value, interprets this declaration's content. Its rules, domains and semantic dependencies must cover that content; a changed collection changes episteme identity. |
| `SubjectKind`, `RangedValueKind`, and optional `ResultKind` | Name the declared subject and value range, plus a distinct result kind when current. |
| optional `SliceSet` and `ExtentRule` | Use only when membership of the same `SubjectKind` can differ across selected `U.ContextSlice` values. `SliceSet` names those slices; `ExtentRule` determines `Extension(SubjectKind, slice)` by stating the membership rule. Time intervals, measurement series, application extents, value/result ranges and changing datasets retain their own meanings. A mathematical set representation uses its representation pattern; C.29 applies only for a mathematical-lens use. |
| `OperationAlgebra` | Contains one `OperationDeclaration` for every reused operation. Each argument and result declaration gives a declaration-local designator, semantic meaning, ValueKind, binding designation rule, binding predicate, and any semantic cardinality. The application predicate says what applying that operation means; the extent and identity rules distinguish its applications. |
| `LawSet` | States equations, invariants, closure conditions, and other reusable regularities of the declared operations. |
| `AdmissibilityConditions` | States predicates that decide whether one proposed operation application is admitted under current values and conditions. |
| Applicability | Delimits declaration use by `U.ClaimScope`, selected time value, selected `CHR:ReferencePlane` when current, and mechanism-specific conditions. Cite `GammaTimePolicy` only when the temporal selection rule matters. When the selected `CHR:ReferencePlane` value is `world`, `WorldRegime in {prep, live}` may distinguish preparation from live use. |
| `SignatureManifest` | Names imported and provided declaration content when interpretation or law replay depends on it, under A.6.0. It is distinct from a publication manifest. |

Choose the three headline fields before listing operation positions. In plain terms: name the common kind of thing this operation family is about in `SubjectKind`, and name the common value domain over which the family ranges in `RangedValueKind`. Add `ResultKind` only when one distinct family-level result kind is current.

For every operation, point to the argument or result meaning that realizes each current family-level declaration; extra arguments and results keep their own ValueKinds. A collection or reference wrapper likewise keeps its own ValueKind and must state how it refers to or contains the family-level kind.

If the operations do not share one truthful subject-and-range pair, do not hide that fact in a union, `Any`, or an input or output list: split the declaration or stop. If several result kinds are only operation-local, omit the singular family-level `ResultKind` and keep them in their `ResultDeclaration`s.

`OperationDeclaration`, `ArgumentDeclaration`, and `ResultDeclaration` name parts of the declaration content. A `bindingDesignationRule` says whether a binding carries the value itself or one governed reference that resolves to it; a stored token or compatible reference does not establish a binding. An operation index may be derived from the operation designators for retrieval, but it is not another semantic content group.

A.6.5 SlotSpecs declare participant meanings only inside a `RelationSignature` for an already governed direct relation kind. A.6.1 argument and result declarations govern the named values of an operation application. Mathematical operand order remains representation-local. Use A.6.3.RT for a same-EntityOfConcern representation transition and C.29 only for a mathematical-lens use; state a correspondence when the representation must preserve the independently declared operation meanings.

Keep neighboring facts outside mechanism identity-bearing content. Cite an F.9 Bridge only when two `SchemeSenseCell` values are being related across semantic contexts and its predicate obtains. Cite an actual application binding only when the downstream claim asserts which value the application used or returned. Evaluation, subject participation, evidence use, and realization each require their own obtaining predicate.

**What does each call determine?** When laws constrain several values together, fix what is supplied, impose all the laws and find which assignments of values remain. For finite ranges, try the combinations allowed by the supplied values and discard each that breaks a law. In equations, substitute known values and try expressing one unknown in terms of the others and substituting that expression. Keep every admissible branch, including cases in which the step would be invalid. If a factor could be zero, treat that case before dividing by it. Check that some assignment exists. To claim that the laws determine a particular result, the result must be defined and the same in every such assignment. Other values may still vary. A rule that chooses among possible results needs its own grounds. The order of equations alone supplies no such rule. [What does a connection determine?](https://fpf.tools/A.6.1:5.1)

When a bound depends on argument values, retain each bound with its conditions. For several operations check which values can arise together, including dependencies on earlier results. For additive costs sum the applicable bounds along each possible execution. A common allowance covering all those sums suffices for those costs. For a completion deadline, follow the work through to completion, including any waiting and other work that could delay it. To prove that less cannot suffice, establish attainable costs or costs approaching the limit. [How much comparison time should we allow?](https://fpf.tools/A.6.1:5.3)

A new neighboring occurrence or binding does not change `U.Mechanism` identity unless it reveals changed semantic content.

A stable designator can refer to a mechanism episteme; file path, publication state, release label, and layout do not enter episteme identity merely because a tool stores them beside the content.

#### A.6.1:4.3 - State meaning and applicability without a generic context slot

Meaning and applicability answer different questions:

- the effective `ReferenceScheme` determines how the declaration content is interpreted;
- `U.ClaimScope` specifies the conditions under which the use claim applies. Identify the entities and relations the claim concerns separately. To use the claim in one case, test its `U.ContextSlice` for membership in that scope.
- the applicability interval states when that use is claimed;
- the selected `CHR:ReferencePlane` states the world, conceptual, or epistemic referent mode when that distinction is current;
- mechanism-specific conditions state assumptions that affect operation admission;
- optional `modelUseStructureRef : SelectedStructureReference` cites one selected `BoundedModelUseStructure` only when its relations delimit or change mechanism use.

Do not replace these values with one generic context field. Do not add `modelUseStructureRef` merely to preserve an old context column.

When one proposed receiving use spans different local senses, take these steps.

First, use F.9 only to test the `SchemeSenseCell` correspondence and identify an obtaining Bridge.

Second, state a separate current C.2.1 claim about whether that Bridge suits this use, in this direction, under this correspondence rule, and within this loss tolerance; give the claim affirmative or negative polarity.

Third, choose the reliance branch from the consequence of the proposed use:

- for ordinary reliance with no actual assurance claim, use A.10. Name the evidence-provenance relation, bounded use, window and reopen or stop condition; proceed only with `RelianceDisposition=pass`. State an unsupported stronger use only when F.19's independent-ground, plausible-reader and contribution tests require that guard;
- when an actual named assurance claim about this use is current, use B.3 and require its result for that same bounded assurance use. Whether a direct domain rule requires the assurance claim or it is otherwise current, identify it independently under B.3.

A.6.1 `AdmissibilityConditions` decide whether the proposed operation application is admitted. Its actual application and bindings remain under A.6.1, while dated Work remains under A.15.1; the Bridge, bounded-use claim, and reliance result retain only their own predicates and results.

Stop before reliance when the correspondence fails for the intended use or direction, or when the loss exceeds the tolerance. [Can the Bridge hold while this use fails?](https://fpf.tools/A.6.1:5.2)

Stop also when the bounded-use claim is absent or negative, when A.10 does not return `RelianceDisposition=pass` for an ordinary bounded use, or, when an actual named assurance claim is current, when B.3 has no `AssuranceResult` for the same use with `disposition=supported-for-use`.

None of those outcomes makes the Bridge cease to obtain or makes an operation application admitted or actual.

A changed effective `ReferenceScheme` identifies another mechanism episteme through C.2.1. A changed selected `CHR:ReferencePlane` reopens the CHR assertion; a changed `BoundedModelUseStructure` requires A.1.1/A.22 assertions.

If the project also claims that a plane transition or model-use change relation occurred, name its admitted predicate and participants or stop that claim.

For any comparison or change relation claimed, name its source and target objects, the comparison or relation asserted, and which inputs, operations, conditions or conclusions have counterparts there. Identify the participants and relations on which the conclusion depends. Trace their counterparts and check which differences the other account can still express. Where inputs are available, follow one to the possible results in each account. Establish which conclusions carry over, in which direction and over what range. Any reliability claim, including its Formality and Guarantee, remains under its direct reliability relation.

Use A.19 and the applicable measurement and scale patterns for numeric comparison or aggregation. Identify the permitted operations and any order they require before use, make units compatible where the operation requires it, and identify the governing scalarization relation for a reduction to one score.

#### A.6.1:4.4 - Separate laws, admission, evaluation, and evidence

`LawSet` states regularities of the declared operations. `AdmissibilityConditions` decide whether one proposed application may proceed under current values and declared conditions. If a mechanism uses `admit`, `degrade`, or `abstain`, those are declared application dispositions with declared effects; they are not automatically the operation's result algebra.

**Does admission depend on what happened earlier?** Hold the proposed arguments fixed. Vary the preceding operations and their outcomes within the claimed scope. If the next call is admissible in one history and barred in another, put the decisive prior condition in the admission rule and state how the realizer can establish it in time. If a condition restricts the joint behavior of calls already admitted, state the law over those calls. When the participant who must act cannot tell which choice to make, [check the exchange among participants](https://fpf.tools/A.6.S:4.1).

A recognition-evaluation operation declares the finite result-value domain `true | false | unknown`. It returns `true` when its governed bound argument values determine that the candidate satisfies the selected world-side criterion, `false` when they determine that the candidate fails it, and `unknown` when missing evidence or an unavailable dependency prevents either determination. When deciding this by possible cases (§4.2), first establish that at least one fits. If none does, check the inputs and the declared treatment of inconsistent evidence. Agreement across an empty list establishes neither verdict. With cases left on both sides, the governed values determine neither satisfaction nor failure. The application may still be admitted and return `unknown`. Candidate status and any receiving-work disposition remain separately governed.

World-side satisfaction or failure follows the direct criterion and candidate facts whether or not the project can currently determine them. Measurements, evidence, and assurance may support or warrant claims about those facts or about the returned judgment.

If an evidence or interpretation-basis episteme is also a declared operation argument, its actual binding relates the application to that episteme as used under the declared argument meaning. Criterion satisfaction, evidence support or warrant, and candidate identity remain independently governed.

A separately materialized evaluation-result or classification-assertion episteme remains under C.2.1. Its claim content may state the returned value, while evidence and assurance relations govern support or warrant and G.11 governs edition currentness. For this three-valued operation, neither the separately materialized episteme nor its currentness is the returned value itself.

Thus a mechanism realization may obtain while current evidence is insufficient to rely on it, and an evaluation may return a value without changing mechanism identity.

#### A.6.1:4.5 - Bind one actual operation application

Use the readable direct forms first:

```text
During application P of declared operation O, value V is bound under argument declaration a.
Application P returns value R under result declaration r.
```

An application is an occurrence of the `ApplicationPredicate` declared for operation O. Use the declared identity and extent rules and the domain facts that delimit the application. Identify where it occurs, what starts it, what counts as its end if it terminates and how to distinguish another application, including one that overlaps it. [When does the evaluation end?](https://fpf.tools/A.6.1:5.7)

The phrase *operation application* admits no universal application relation kind or work record. A trace identifier may designate the occurrence, but storage convention alone supplies no identity rule.

If the declaration lacks the predicate, extent rule or identity rule needed at the receiving claim's granularity, leave that application claim unestablished and name the missing rule; a method name, plan row, log or nearby result cannot supply it by proximity.

An *operation-application binding* is an occurrence of one declaration-local binding predicate under that application. Its direct participants are the application occurrence and the bound entity or value. The mechanism episteme and the named argument or result declaration govern the predicate; they are not substituted for the actual value.

To investigate a binding, trace the value from the caller to the point where the operation could use it. Check for replacement, defaulting or reuse of a prior result. For a return, establish what left this application. If receipt matters or a display is your evidence, trace what reached the recipient and what could have intervened (§4.5.1). An argument binding obtains only when the value participates in P under the declared argument meaning, resolves under the binding designation rule, satisfies the declared ValueKind and cardinality, and lies within P's governed extent.

A result binding obtains only when P returns that value under the declared result meaning; type compatibility, a planned filling, a method-description field, a stored reference, or a matching token establishes neither binding.

One binding occurrence is identified by `<exactApplicationOccurrence, exactMechanismEpisteme, operationDesignator, argumentOrResultDesignator, exactBoundValue, maximalContinuousBindingExtent>`. The extent lies within the application extent; a result-binding extent cannot begin before that result is returned. Repeated applications remain distinct through their independently governed application identities, and the same value bound under two declaration-local meanings yields two distinct bindings. A declaration may state a different cardinality or binding-continuity rule only when that semantics is part of the operation declaration.

The controlled phrase *operation-application binding* names only this family of declaration-local binding occurrences. Public work-participant, input, output, result, evidence, and production relations remain with their direct patterns. A result binding relates the application to the value it returned. Production or entity-identity inception, a result episteme, and later reliance each require their own governing claims.

Treat a claim about dated Work separately from the application and its bindings. When that Work claim is current, recover each performer under A.13 and establish Work admission under A.15.1. Use F.6 through the same obtaining A.13 assignment only when this account or its receiving use needs precise assignment-bound attribution. Missing or failed F.6 alone leaves independently admitted Work intact; recheck an admission premise only when the same finding questions it.

Any additional enactment, participation, resource-use, continuity or Work-mereology claim needs its own obtaining predicate. For the claimed participation at the required granularity, distinguish a missing subject-relation or declaration-local binding rule, a known predicate failure and missing case facts.

##### A.6.1:4.5.1 - Did the selector consider the missing candidate?

Which candidates did the team need to consider? Find what was being compared and for what use. Establish which candidates belonged in that comparison from the task, any request and the rules in force at the time. For a question about submissions, recover the original proposals. Look for grounds independent of the shortlist. If the comparison covers every feasible candidate, try to construct one that the way candidates are found or generated could miss (C.40 §4.2). For a claim about submitted proposals, match the submissions to the candidates used for comparison. Trace a missing candidate through the admission tests to the inputs of the operation. Work back from the reported result as well. What did the operation return? Which part did the recipient get in time to choose? At which step did the candidate first disappear?

If the candidate reached the comparison, check whether the results justify its exclusion under the rule applied there. To explain a past rejection, establish what led to it at the time. A valid reason discovered later can justify a new decision. If the candidate never reached the comparison, check how the proposals were generated, filtered and passed on.

To find out whether an omission mattered, reconstruct the answer with and without the candidate under the original conditions, where the evidence allows. Compare what each calculation determines or leaves open for the decision. If the rule gives the same unique answer either way, that answer is independent of this omission under those conditions. Could both calculations give the reported answer? Then the answer alone cannot show whether the candidate was considered. For that question seek evidence of the inputs actually used (§5.3). Check the actual return before attributing the reported set to this invocation. Trace the origin of a reused result as well as the current application.

**Who made each choice?** The designer may have fixed the rule, a service may have applied it and another participant may have chosen among the returned options. At each choice, identify what the participant could still vary. If a service had already narrowed the list, who set that filter? Look for the instruction or setting in force and what that participant actually did with the result while the choice was open. When attributing a revision, recover the developer’s first proposal and what the developer had already received. Helping a developer locate the omission can change which discovery you can credit to that developer (C.39.QR §4.6).

#### A.6.1:4.6 - State realization as a direct relation

Use the readable direct form first:

```text
Entity E realizes U.Mechanism M for ClaimScope S during interval T.
```

The relation has these positions when typed reuse needs them:

| Relation position | Value kind | Meaning |
|---|---|---|
| declared mechanism | `U.Mechanism` | The declaration whose operations and laws are current. |
| realizing entity | `U.Entity` or a narrower direct kind | The entity claimed to realize the declaration; its direct kind remains unchanged. |
| realization scope | `U.ClaimScope` | Set of context slices for which the claim that this entity realizes this mechanism is made. |
| derived realization extent | temporal interval | The maximal continuous interval over which the realization predicate obtains; this is an identity contribution, not a writable participant. |

Within the stated scope and interval the realizing entity must provide the declared operations, enforce the admission rule on proposed uses and preserve the laws on admitted uses. Together these conditions establish realization. Check also the proposals the rule excludes. A correct result on every admissible input can conceal an invalid admission.

**What can a test distinguish?** Start from [the behavior expected in use](https://fpf.tools/SYSE.2:4.0). Take the admission rule and the declared effects in turn. Trace what each depends on, including earlier calls (§4.4). Vary arguments or histories within scope, together if necessary. Look for a pair of cases the declaration treats differently. Also try a change that should leave the effect unchanged. Use whichever comparisons the declaration admits. Compare what the proposed realizer permits and produces with what the declaration allows. Where the realizer’s rules and operating conditions determine the answer, derive it. For a question about actual behavior, use adequate records first. Test a remaining difference when observing it could change the finding. One counterexample within scope can refute realization. Passing the selected tests warrants a general conclusion only with grounds covering the remaining uses.

If an operation temporarily changes which actions are possible, follow what happens within its scope and what resumes outside it. Which actions or resources must cease to be available on exit? Which earlier choices must survive? Check early exits and work passed on for later execution. When a returned value can cause further work, establish which conditions apply when that work actually runs. [What could a deferred comparison change?](https://fpf.tools/A.6.1:5.3)

A refined mechanism declaration may narrow Applicability or strengthen laws or admission conditions only with the preserved and changed semantic content stated explicitly. The realizing entity realizes the mechanism episteme named in the relation. Any refinement or edition relation is a separate claim under its direct predicate.

If a claimed realization relaxes a declared law, bypasses an admission condition, or relies on undeclared operation meanings, return to the realization predicate. State that the relation does not obtain when that predicate is known false; leave the claim unresolved when required meanings or case facts are unavailable.

The non-derived participants are the declared mechanism, realizing entity, and realization scope. When a later use needs one occurrence distinguished from another, its direct identity is `<declaredMechanism, realizingEntity, realizationScope, maximalContinuousRealizationInterval>`. The interval is derived as the maximal continuous interval over which the realization predicate obtains. When realization ceases and later resumes, there are two occurrences. A new evaluation window leaves their boundaries unchanged. A gap in the evidence can leave the number of occurrences open.

Ordinary use stops at the readable sentence. If another claim must refer to or compare one realization occurrence, the direct relation pattern and A.6.REL govern explicit occurrence identity. Evidence, evaluation, application, and binding occurrences remain supporting or use-side neighbors rather than realization participants.

#### A.6.1:4.7 - Keep mechanism, application, method, work, and description questions separate

One project concern can need several linked values. Recover each by its working question:

| Working question | Governing object and pattern |
|---|---|
| What reusable operation declaration is current? | `U.Mechanism` under A.6.1. |
| What operation application and actual argument or result values are current? | The declaration-local application and operation-application binding occurrences under A.6.1. |
| What semantic way of doing is selected? | `U.Method` under A.3.1. |
| What episteme describes that method? | `U.MethodDescription` under A.3.2. |
| What work is intended? | `U.WorkPlan` under A.15.2. |
| What dated work occurred? | One Work occurrence admitted under `U.Work` by A.15.1. |
| What entity realizes the mechanism? | The entity's direct kind plus the mechanism-realization relation in A.6.1. |
| What supports a claim about admission, application, result, or realization? | Domain-local evaluation, measurement, evidence, assurance, and currentness relations under their direct patterns. |
| How is the mechanism represented or published? | A.6.3, A.6.3.RT, and E.24.PUB. |

A MethodDescription may cite a mechanism without selecting a Method. For a selection, check the actual result binding under the declared rule. An operation taking or returning a `U.Method` must respect its declared argument or result meaning. In A.19.SelectorMechanism §4.1 a completed `Select` returns a **set** in `SelectionSlot`. On abstention there is no such binding. Check for a single member before reporting a sole choice. To tell which Method anyone used, follow the choice into the work. A direct constraint relation can separately constrain the Method.

**Who narrowed the choice?** Work back from the options the performer could see and use in time. Compare them with what the operation returned, what it received and what the job required it to consider. At each difference, recover who applied which rule or what prevented delivery. Under a fixed strict partial order, removing a dominated option leaves the Pareto front of a finite list unchanged. Anything it dominated is also dominated by an option that dominates it. Would that exclusion still hold if the alternative that displaced it became unavailable? [Recover the grounds for the earlier exclusions](https://fpf.tools/C.18:4.4.1) before recalculating the front. Check which options actually entered each comparison. The performer may have reused a previous result.

Planned assignment and actual `enactsMethod` remain separate claims. For a dated Work that uses the application, apply the A.13/A.15.1 conditions and conditional same-assignment F.6 in §4.5. Add resource use, affected referents, continuity and consequences only when asserted and independently established.

#### A.6.1:4.8 - State comparison claims among mechanism declarations

State a mechanism-declaration comparison only when its predicate is defined and the case facts satisfy it. To propose a correspondence, take the same job to both declarations. Match what the callers supply and what they need back, following wrappers and references to what they designate. Try a call close to an admission limit and a repetition of that call. Where do the permitted inputs, the possible returns or the number of applications differ? Test the proposed mapping over the scope of the claim. A relation label alone admits neither a relation kind nor an occurrence.

| Current comparison claim | Preservation test |
|---|---|
| refinement | Preserves the inherited operation, argument, result, application, and binding meanings selected by the claim; states every narrowed Applicability or strengthened law or admission condition; and makes no substitution claim outside the retained applicability. |
| conservative extension | Adds operation declarations or declared optional arguments or results while preserving the meanings, application predicates, identity and extent rules, laws, and admitted uses of inherited operations. |
| equivalence | Supplies an explicit mapping that preserves and reflects the selected operation declarations, argument and result meanings, binding meanings, application predicates, identity and extent rules, and law and admission structure. |

These rows test declaration content; they do not admit a relation kind or occurrence.

If the declarations serve as models of possible applications, a strengthened condition can leave no admissible application at all. For model refinement, establish a feasible application of the later declaration and why each application it admits satisfies the earlier assertions under the selected interpretation. Which answer to the practitioner's question does the changed condition exclude? It may exclude a binding while leaving all answers to that question available. The distinction matters when deciding what the declared mechanism can still be used for. See B.5.MR:4.2.

**Can a client still get the required result?** Start from the jobs the replacement must serve. Which inputs can the client still choose and supply in time? For each, apply the revised admission conditions and follow the possible returns through the receiving work. Include abstention or no reply by the deadline where possible. Another input might recover a lost result, yet require a fact the client will learn only after making the request.

When the job requires an admitted request followed by one choice, group situations by what the client can tell before the request. Try one input per group, available and admitted throughout it. At the next decision, group the histories possible under that assignment again by what the client can tell then, including any reply. The client may have lost earlier information. [Find one way to continue successfully in each new group](https://fpf.tools/C.43:4.3). If any group has none, reconsider the initial inputs together. A different request can change both the reply and what the client can do next. For finite lists, try the possible assignments of inputs to groups. This covers every rule using only the information available at the first choice. A successful assignment and its continuations give the client a rule for both choices. If the job allows a request to be refused and a refusal can help the client, include the requests allowed to elicit it and test what the client could do with each possible reply or silence. [What could the machinist still ask for?](https://fpf.tools/A.6.1:5.3)

A separate promise to honour every earlier call requires checking each call as made ([A.6 §4.7](https://fpf.tools/A.6:4.7)). Finding another way to get the result can support a change of service even when an earlier call would fail.

If the corpus already admits the comparison relation, use its direct pattern. If one case-specific comparison claim is enough, use A.6.RCD disposition 2 only after its claim subject, constructor, endpoint facts, and preservation facts are recoverable; otherwise preserve the applicable A.6.RCD result, distinguishing missing case information from a missing governor or derivation substrate and from a factually unsupported claim.

When the same predicate must be reused across cases, apply A.6.RCD's reusable predicate-definition branch.

If a downstream use instead needs comparison occurrences with their own identity and no relation kind has been admitted, return `missing-governor[mechanism-comparison-occurrence]`; a label such as *refinement* or the adjective *direct* does not fill that gap.

In every branch, identify the endpoint mechanism epistemes, their effective `ReferenceScheme` values, claim scope, comparison predicate, and preserved and changed semantic content. Changed C.2.1 identity discriminators identify another episteme. If historical continuation matters to the comparison or receiving use, test the separate `EpistemeEditionRelation(earlierMechanismEpisteme, laterMechanismEpisteme)` under C.2.1. The two endpoint epistemes remain distinct participants; refinement, extension, equivalence, a shared name, or a later date establishes neither that relation nor one continuing episteme.

A change to the declaration raises two independent questions. What can the new declaration still provide under the comparison above? Does it continue the earlier declaration under [§4.11](https://fpf.tools/A.6.1:4.11)?

Check each new application or realization against the declaration actually claimed. Earlier evaluations help where their conditions and tested predicates still hold.

A replacement may serve the intended use even when historical continuity fails. [Compare both decisions](https://fpf.tools/A.6.1:5.3).

`transport` is not a generic A.6.1 mechanism relation. If the current question is cross-context `SchemeSenseCell` correspondence, identify the two F.17 cells, test the direct F.9 predicate, and cite a Bridge only when it obtains; infer neither mechanism identity nor equivalence from it. A changed effective reference scheme identifies another episteme; changed `CHR:ReferencePlane` or model-use organization requires its subject pattern. Compare mechanism content only after those endpoints and relations have been recovered.

When a quotient, product, categorical morphism or similar construction serves as a mathematical lens, use C.29. Trace a change in the input through the construction. For a quotient, take inputs represented by the same class. To assign one output class to an input class where the operation must always work, establish that every input admits the operation, that a result is assured and that all possible results lie in that output class. If rejection or silence is allowed, account for it too (§4.8). Check separately whether the caller needs the particular result returned. A formal construction or notation in its own subject domain retains that domain's rules; its mere presence does not establish a lens use, application, binding, realization occurrence or mechanism kind.

#### A.6.1:4.9 - Keep description, representation, and publication separate

`U.Mechanism` is already an episteme. A second episteme that explains, summarizes, or compares it is a C.2.1 meta-description whose `EntityOfConcernRef` identifies the mechanism episteme. A diagram, equation set, program, or table is a representation governed by A.6.3 and A.6.3.RT when representation transition matters.

An E.24.PUB publication occurrence makes one selected episteme edition available for its declared audience and use. An independently identified physical or digital carrier bears the expression under `PublicationExpressionBearingRelation`. When that expression conforms to a selected reusable publication form, it also witnesses `PublicationFormBearingRelation`; the same expression must witness any form-mediated expression claim used with it to establish availability.

A grouping of several mechanism epistemes and realizations may be selected as a `U.Structure` or shown through a `U.View` when that structure or view is current.

#### A.6.1:4.10 - Use progressive explicitness

Choose the explicitness needed by the current question:

- A direct sentence names one operation and its condition clearly enough for present work.
- A `U.Signature` is identified when reusable vocabulary, laws, or applicability matter.
- A `U.Mechanism` is identified when reusable operation and admission semantics matter.
- One application and its argument or result bindings are identified only when a downstream claim asserts that the application occurred or that one value participated or was returned.
- A mechanism-realization relation occurrence is explicitly individuated only when another claim relies on that occurrence identity.

These conditions govern different objects. If the receiving question concerns available continuations and their conditions, use the ordinary branch of A.22.CGUS. Continue to formal qualification only when the receiving use needs structure identity or replayable results.

#### A.6.1:4.11 - Change the object that changed

When content, the `EntityOfConcern` designated by `EntityOfConcernRef` or the effective `ReferenceScheme` changes, C.2.1 identifies the resulting episteme. Judge its `U.Signature` and `U.Mechanism` membership from its own declaration content. A changed operation, argument or result declaration, application predicate, identity or extent rule, law, admission predicate, applicability claim or dependency changes episteme identity when its semantic content changes.

Call that later episteme an edition of an earlier mechanism only when the C.2.1 `EpistemeEditionRelation` obtains. G.11 may then follow the lineage, while a use of the later declaration must satisfy its own conditions. Without an established edition relation, assess the later declaration independently; leave historical continuation unresolved when the needed facts are missing. A shared label, refinement claim, later publication or changed filename alone supplies no continuity.

Treat a new application or binding, new realizer, failed evaluation, new evidence item, changed Work occurrence, returned value, or new publication as a change to that neighboring object and its affected relation. Reconsider the mechanism declaration only when the change overturns relied-on mechanism-content semantics.

Use E.20 when introducing a new mechanism declaration or changing the governing assignment of mechanism semantics. Use G.11 when the question is currentness, freshness, selection of a continuing later episteme, or decay of a relied-on declaration or cited source episteme.

