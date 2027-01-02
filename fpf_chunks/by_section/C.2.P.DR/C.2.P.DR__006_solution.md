---
chunk_kind: "child"
pattern_id: "C.2.P.DR"
pattern_title: "Repair Claims Based on Declarative Form Alone (Declarative Representation Precision Restoration)"
section_id: "C.2.P.DR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.P.DR/C.2.P.DR__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.2.P.DR — Repair Claims Based on Declarative Form Alone (Declarative Representation Precision Restoration)"
  - "C.2.P.DR:4 — Solution"
line_start: 62816
line_end: 62950
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.19"
  - "A.19.SPR"
  - "A.2.4"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.7"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.20"
  - "E.8"
  - "F.19"
keywords:
---

### C.2.P.DR:4 - Solution

**What are you looking at? What does it say? What, if anything, does it represent? What conclusion is being drawn?** For example, reading a query plan and establishing what ran are different jobs (§5.3).

1. Read the marks under the conventions that give them meaning. Recover relevant column definitions, bindings, units or interpretations. If two readings could change the conclusion, its grounds or the action, find the deciding convention or keep the question open.
2. Identify the object or relation at issue, such as a graph path, an evidence relation or a reported value. Where that object itself answers the question, use it directly. For a separate representation claim, identify the relation and its target. Recover any source or publication relation and its participants when they matter.
3. Work back from the proposed conclusion. Which relations would have to hold, between whom or what, and when? Apply the rule for that claim (§4.2). Hold fixed what the expression and its sources establish. Where production matters, recover what you can of how the expression was produced. Otherwise use the applicable conventions directly. Trace the conclusion to a fact it needs. Try changing that fact without contradicting the evidence. Where two accounts still fit, check the conclusion under each. For example, a report might be accurate even if a planned operation never took place. Compare what the alternatives imply for the work and seek evidence at the first difference. Check separately whether the same action is justified either way. An applicable prohibition settles a different question from lack of evidence.
4. Stop when the repaired statement suffices or you have located the remaining question in its subject pattern. Reopen an inference if the source, correspondence or intended use changes in a way that can invalidate it.

**What did issuing the statement do?** Identify the act, its author, the recipients and the rule or practice in force at the time. Under what conditions does issuing or accepting it create an undertaking, confer permission or start work? Establish which conditions held. Separately trace what anyone had already done in reliance on the message. A proposal can be withdrawn while a commitment made in response still binds. To revise the plan, return those consequences to whoever can still change it ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)).

**When another developer wants to change the method**, locate the operation that made the disputed choice. Who specified the alternatives, selected one, executed it and used the result? Hold the task and input fixed when comparing ways of doing the same work. Find the earliest choice the developer must be able to vary. Can they still generate an alternative, select it and check what follows? A decision to exclude alternatives can depend both on a limit on what they could achieve and on the continued availability of something at least as good. Recheck both grounds under the proposed change. To find any one optimum, a retained option matching the bound can let you skip that branch. To keep all optima, check for ties ([C.18 §4.4.4](https://fpf.tools/C.18:4.4.4), §5.6).

#### C.2.P.DR:4.1 - DeclarativeRepresentationRepair note

Use this compact note only when the receiving use needs an inspectable repair of FPF-governed wording:

```text
DeclarativeRepresentationRepair:
  VisibleExpressionOrArtifact:
  CurrentDirectObjectOrRelation:
  RepresentationOrCorrespondenceUse: <exact relation and represented target> | none
  SourceOrPublicationRelation:
  DisputedInference:
  RecoveredGoverningPattern:
  RetainedUse:
  ConclusionAndGrounds:
  StopOrReopenCondition:
```

Normally return the repaired statement and any remaining condition that changes its use. In the optional note, mark an absent representation use as `none`. For an open classification name the missing criterion or fact. For a prohibition identify the rule and its triggering condition. Reuse an adequate subject record.

| Visible expression or artifact | Direct object or relation at issue | Representation or correspondence use | What the interpreted content establishes and what else the inference requires |
| --- | --- | --- | --- |
| highlighted graph path | exact E.18 graph path or `PathSlice`, with any flow valuation kept separate | the graphic rendering corresponds to that path when the relation is current; otherwise `none` when the `PathSlice` itself is under inspection | no prescribed route, valve work, or release by the highlight |
| dashboard tile | exact status or state value with its bearer and value frame, plus any current source or publication relation | the tile represents that value only through an exact current relation; otherwise `none` when the publication face itself is the direct object | no gate passage or release permission from green appearance |
| evidence-path expression | descriptive A.10 evidence-provenance path for the named claim or bounded use, citing independently established direct relations | a diagram may represent that descriptive path through an exact current correspondence; otherwise `none` when the path itself is under inspection | no approval, permission, assurance, or release from path shape |
| solver file | the particular constraint under its variable bindings and units, e.g. `queueLength ≤ 4` | the binding identifies the queue whose length the variable represents, when that correspondence is part of the claim | The constraint alone cannot establish that the solver ran or that an observed queue stayed within the limit. |
| publication table | the filled row read with its headings, units and key | a row reporting a failure count refers to the equipment and interval identified in the table | Apply the reliability criterion for this equipment and interval. If the rule classifies equipment as unreliable after the third recorded failure, three confirmed records of distinct failures suffice. A rate criterion may also require time in service. |

For a question about format, inspect the formation rules used for the constraint or row. For a question about access, identify the file or other carrier bearing that particular expression.

#### C.2.P.DR:4.2 - Subject pattern selection

| If recovery shows... | Use this subject pattern | Keep this boundary |
| --- | --- | --- |
| a transformation-flow structure, its graph, path, `PathSlice`, crossing, valuation or constituent relation, or a graph expression over that structure | Use `E.18` for the structure or path and `E.18.2` for its mathematical description. Use `E.18.1` when an accepted claim about the problem affects how a linked record is used. | To infer a work sequence, method, evidence result or choice of pattern, identify the additional grounds for that claim. |
| evidence use or provenance for a claim, effect, or reliance use | `A.2.4` for an episteme's evidence use; the direct pattern for the claim or relation; `A.10` when the source-to-use account must remain replayable | Evidence path is not approval, permission, gate passage, release, safety, work occurrence, or assurance by itself. |
| state, status value, readiness, validity, or predicate-like value whose bearer and value frame is hidden | `A.19.SPR` or the direct status-value or state-value pattern | A predicate or state-like value is not a workflow, gate, or proof unless the subject pattern says so. |
| publication face, source expression, generated explanation, dashboard face, publication unit, or source-chain relation | `E.17`, `E.17.EFP`, `C.2.P`, `A.15.4`, or source-use pattern named by value | Establish what the publication reports and what issuing it does under the applicable rule (§4). Visibility alone settles neither performance nor permission. |
| mathematical representation, formal object, formal substrate, invariant, or mathematical-lens output | `A.6.0` or the direct mathematical pattern; `C.29` when a separate representation choice, transfer or reliance question remains | Mathematical representation is not method, mechanism, proof of project result, or work execution until that claim is separately recovered. |
| context-local semantic way of doing | `A.3.1 U.Method` | Recover the way of doing and its identity and applicability under A.3.1 from the substantive claims, which may be conveyed in code or another expression. Form alone does not settle Method identity. Use `E.10.ARCH:3.1` only while a linked object or claim remains unclear; otherwise use its subject pattern directly. |
| a question about whether one independently identified `U.Episteme` is a `U.MethodDescription`, or about using its method claims | `A.3.2 U.MethodDescription` | Test the exact `EntityOfConcern` and substantive way-of-doing content. Positive membership requires the admitted Method and content specified by A.3.2; retain negative or unresolved outcomes when those conditions fail or remain unknown. Representation form alone does not settle membership. |
| reusable operation declaration, or a neighboring realization, transport, audit or evaluation claim | `A.6.1` for declaration content; the direct pattern for a neighboring relation; `E.20` when an FPF introduction or revision triggers its protocol | Recover and test the declaration and its required content; an algorithm or method label supplies neither that qualification nor a neighboring relation. |
| planned work, intended window, resource budget, acceptance criterion, or source “role requirement” | `A.15.2 U.WorkPlan` for the plan. Resolve a “role requirement” separately to its exact local system-role kind, separate System-classification judgment, future assignment condition, capability, participant relation, or other direct condition; if unresolved, use `E.10.ROLE`. | The same episteme may also qualify as `U.MethodDescription` under A.3.2, and its use as evidence depends on the claim and applicable grounds. Planning content alone establishes no gate passage, performed Work or obtaining assignment; recover any claimed Method identity under A.3.1. A required kind or condition does not create the future assignment. |
| exact dated Work occurrence | Apply A.13, then `A.15.1 U.Work`; the explanation below gives the representation and F.6 attribution conditions. | The Work occurrence is not its trace, record, binding, resource use, result, diagram, plan, MethodDescription, source cue, or evidence path. |
| run trace or performed-work record | `C.2.1` for the exact trace or record episteme, plus its direct description, publication, source-use, or evidence-use pattern only when that claim is current | The episteme may designate exact `W`, `RA`, holder `S`, and `performedUnderAssignment(W, RA)` when it makes that attribution; it neither is the Work occurrence nor makes the relation obtain. |
| concrete parameter or participant binding | the direct subject-relation pattern, or `A.6.1` for one independently identified operation application and its actual argument or result binding | A declaration, call position, trace field, or type-compatible token establishes no actual binding. |
| performed resource use | the exact direct resource-use relation involving the already identified Work occurrence; use `B.1.6` only when aggregation is current | Resource use is a separately obtaining relation, not a Work field, record field, or result. |
| result or output | identify the exact result entity or episteme first; use `A.15.PROD` when production, entity inception, or production completion is current, and `A.6.RCD` only when the needed direct result relation has no current governor | A binding, record field, Work occurrence, or nearby output label does not identify the result or establish production. |
| FPF pattern application, pattern relation, neighboring-pattern relation, or placement cue | `E.8`, `F.19`, `E.10.ARCH`, or the direct pattern relation named by value | Pattern relations are declarative references or applications. Exit, receiver, route, call, owner, home, or dispatch wording must express a clear ordinary or technical relation; wording alone supplies no action or control semantics. |
| quoted source wording or ordinary navigation | quote-only or ordinary prose | Do not repair ordinary words into FPF terms when no FPF-governed claim is being made. |

**Dated Work: admission, representation and attribution.**

For every System credited at the scale of the performance claim, establish its contribution and the applicable A.2.1 system-role assignment through A.13, then let `A.15.1 U.Work` independently identify the dated occurrence, enacted Method, time, and containing System.

A representation claiming the exact Work keeps each performer at that scale named or recoverable (A.15.1 §4.0). Keep the underlying assignment facts recoverable; include an assignment identifier in the representation only when the receiving use needs it.

Add an F.6 relation through that same obtaining assignment only when the representation or receiving use expressly represents precise assignment-bound attribution. Missing or failed F.6 attribution alone leaves the Work intact while its independent A.13/A.15.1 grounds still hold and blocks only that attribution.

#### C.2.P.DR:4.3 - Legitimate path and route settlement

`A.10 evidence path for <claim, effect, or use>` is legitimate when a descriptive source-to-use account is current under A.10. `E.18` graph path and `PathSlice` are legitimate when the graph object, path, slice, crossing, or flow valuation is current. Carrier file paths, URLs, mathematical paths, and quoted source paths are legitimate when their notation, source-use function, or use relation is current.

Repair path wording when it carries an unsupported claim about what happens or what may be done. A clear ordinary reference or navigation instruction can remain unchanged.

For a route or unfolding expression, identify the object before selecting its rule:

| Current object | Subject pattern |
| --- | --- |
| constraint-governed `U.Structure` across several constrained loci | `A.22.CGUS` |
| transformation-flow structure, path, path slice, crossing, guard, or valuation | `E.18` and `E.18.3` when unfolding use is current |
| description, diagram, table, graph, route card, slide, README line, or narrative that renders the structure | `A.22.CGUS:4.4` for descriptions of a qualified CGUS and post-qualification demonstrative slices, including the wording `ConstraintGovernedUnfoldingStructureDescription@Context` or `DemonstrativeUnfoldingSlice@Context`; `A.6.3.NAR` for narrative rendering; `E.17` for publication; or the direct description subject pattern |
| reusable semantic way of doing, or a MethodDescription membership or use question about one identified episteme | `A.3.1` for the way of doing; `A.3.2` for the MethodDescription question |
| work plan, work readiness, or performed work | A.15 family |
| evidence, assurance, gate, decision, architecture, publication, or currentness-refresh claim | the subject pattern for that claim |

Recover the relation the route expression conveys. Direct inspection of a graph object needs no separate represented target or lens account. If the team relies on a path to plan work, recover what supplied each link. Check the construction rule for generated links and the source information or authorship where reliance depends on it. Does it show a reference between records, a supply the next job needs or an order someone prescribed? Compare it with the instructions in force and what each performer can actually obtain in time. For a proposed sequence, start with the possible initial conditions. Carry forward the results the first job can leave, with the resources still available, and use those same results and resources to try the next job. Continue from what remains possible. Two links may use the same name for intermediate states that cannot follow one another. A feasible sequence answers whether the work could go that way. For a promised result, also [find rules the performers can use with what each knows at the time and that work together through every outcome the plan allows](https://fpf.tools/C.47:4.3). More generally trace each link you rely on to its intended subject. Use the subject pattern to check what the representation conveys and what it leaves open. Use C.29 for a separate mathematical representation or transfer issue; adequate local mathematics or an unambiguous rendering can suffice without a C.29 record.

#### C.2.P.DR:4.4 - Method, algorithm, mechanism, plan, and work settlement

For method-like wording, recover the repeatable way of doing and distinguish it from the plan for a particular job and the Work that occurred. A rule for ordering jobs can be applied to many queues. Tomorrow’s selected order can form part of a plan, and the execution record can show a different order. When two expressions serve as models, compare them for the same inquiry under B.5.MR. A change of notation can preserve every admissible answer. A newly chosen method can change the way work is done without establishing refinement between any two models.

**Method-description membership.** First identify the claim-bearing episteme under C.2.1. Use A.3.2 to determine whether that same individual is a `U.MethodDescription`. Positive membership requires one admitted `U.Method` as its exact `EntityOfConcern` and at least one substantive claim about that Method as a way of doing. Such a claim can state its transformation or enactment concern, applicability, precondition, intended effect, bound, generic participant meaning or internal composition. It can also specify a service or property to maintain when following the Method under stated conditions. A statement that a particular service continues or that a specific relation still holds when the Method is used under stated conditions also counts. A rule for accepting a result may leave the way of obtaining it open.

When either condition is false, membership fails; when the available basis does not settle them, leave membership unresolved. Representation form, execution or approval alone does not supply these conditions. Keep any independently established representation, publication, plan, Work, result, formal declaration or evidence use under its own pattern.

A representation or publication change does not decide membership. If claim content, exact subject or effective reference scheme changes, identify the resulting episteme under C.2.1 and apply the test to that individual.

Recover what the source is about and what it asserts:

| Current claim | Subject pattern |
| --- | --- |
| context-local semantic way of doing a transformation or enactment | `A.3.1 U.Method` |
| transformation or enactment kind stated inside a current method claim | keep it as one method-identity field or claim content under A.3.1; it is not a peer `U.Method` |
| independently grounded actual bounded change | `A.3.4 U.Transformation` |
| possible, required, desired, intended, planned, predicted, modeled, or asserted change | recover what is sought in use, proposed, prescribed or asserted (E.10 §0.2b.1). Keep that claim under the pattern for the actual subject, such as architecture, a capability gap, a functional view, a Method, a work plan, a dynamics model or a publication; wording alone admits no `U.Transformation` |
| a question about whether one identified episteme substantively describes an admitted Method, or about using those method claims | `A.3.2 U.MethodDescription` |
| formal substrate, signature, postulates, laws, or mathematical declaration | `A.6.0`; use `C.29` when a separate mathematical-representation choice, transfer or reliance question remains |
| reusable operation declaration, or a neighboring realization, transport, audit or governing-definition-assignment question | `A.6.1` for declaration content; the direct pattern for the neighboring relation; `E.20` when an FPF introduction or revision triggers its protocol |
| planned work | `A.15.2 U.WorkPlan` |
| dated performed work | `A.15.1 U.Work` |
| evidence-use or provenance question for a claim | `A.2.4` for an episteme's evidence use; the direct pattern for a provenance relation; `A.10` when source-to-use recovery or reliance must remain replayable |
| wording quoted from source with no FPF-governed use | quote-only source wording |

What does the statement say about how to bring about the desired change? Look for instructions or examples showing what someone does to what and under which conditions. Use A.3.1 to identify the way of doing, the kind of transformation or enactment, its preconditions and intended effects. If only the desired effect is given, recover a possible method from observed attempts (A.3.1.MR) or develop a proposal (C.39) when that is the assignment. Neither establishes what the author intended. To establish a particular transformation, identify what changed, its boundary, the conditions and facts of the change and the grounds for tracing or reidentifying the subject through it (A.3.4). One can specify the desired effect while the way of obtaining it is still open.

When the source label hides method, mechanism, formal-substrate, work, evidence, gate, result, or temporal claims, use `E.10.ARCH:3.1` to state the project concern in ordinary words, then identify each exact object and claim separately. Use this pattern to repair only the representation overread and name the subject pattern for the current claim; linked values remain under their own subject patterns rather than becoming one representation-repair claim.

#### C.2.P.DR:4.5 - Programming-paradigm and process-model settlement

A paradigm label helps locate the relevant source semantics. Those semantics, together with the claim, determine which FPF question to ask.

The source distinctions below help identify what an expression is being used to claim:

- constructor and process theories distinguish an abstract task from the physical processes proposed to implement it; recover whether the account specifies a transformation or asserts its performance;
- scoped-effect calculi distinguish an operation, its handler and the rules governing scope and effects; recover which object and semantic relation the current claim concerns;
- Declare constraints restrict admissible traces, while object-centric logs record events and object relations; data-ingestion and transformation pipelines are another subject, so identify which of these the account describes;
- e-graphs and monoidal rewriting represent equivalence and composition; inspect that relation before treating an edge or rewrite as execution order.

Use the distinction relevant to the case to recover the object or claim, then apply its subject pattern.

Does the expression show a change of *paradigm of thinking*? Hold the task, available facts and criteria fixed. Try expressing the same claims differently. Then compare what two models allow in the same notation. With the same notation and model, what would change in how you generate or justify a method? Compare the choices the two approaches let you make. Where the changes depend on one another, compare the combinations (C.39 §4.3.4.10). To establish how an agent actually proceeded, recover the choices open to that agent before the answer was known. Check the inputs the agent then had, intermediate attempts, rejected variants and reasons given at the time. What did the agent try to construct? What led them to accept it or try a different approach? A new derivation of the same answer can leave the original choice unknown. The semantics of the language can establish what the expression means. A claim about how the agent came to choose the method calls for evidence of the work. Use C.39:4.3.4 to compare ways of generating and justifying methods and A.6.3.RT.OE:4.1 to find which cases share a choice in an expression.

