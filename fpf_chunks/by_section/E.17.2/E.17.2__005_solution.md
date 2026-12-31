---
chunk_kind: "child"
pattern_id: "E.17.2"
pattern_title: "TEVB - Project-local Typical Engineering Viewpoint Bundle Template for Holons"
section_id: "E.17.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.2/E.17.2__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "E.17.2 — TEVB - Project-local Typical Engineering Viewpoint Bundle Template for Holons"
  - "E.17.2:4 — Solution"
line_start: 133856
line_end: 134040
dependencies:
  - "A.22"
  - "A.6.3"
  - "A.6.6"
  - "C.13"
  - "C.2.1"
  - "E.17"
  - "E.17.0"
  - "E.17.1"
  - "E.18"
  - "E.24.PUB"
  - "U.View"
  - "U.Viewpoint"
  - "U.ViewpointRef"
keywords:
---

### E.17.2:4 - Solution

**Local mantra.** To materialize a local instance, use the recurring questions to select or develop four viewpoints (§§4.2–4.3). Obtain the four admitted P targets and their collection, then constitute L with `f_eng` and the four references. To use an admitted instance, resolve L, its declaration, and the references needed to answer the question. Then identify the holon-centered candidate E and test its conformance under E.17.0. For any additional engineering or publication claim, keep its objects and relations distinct and use the applicable pattern.

Use the mantra to recall the procedure. The rules below specify the positions, how to materialize a local family, how to use the conformance test and when to stop. Their variables do not denote repository-shipped values.

#### E.17.2:4.1 - Bind one project-local declaration without embedding viewpoint values

One project instantiates the template only by supplying these bindings:

```text
L_local = catalogue episteme identified by <G_L, K_L, R_L>
f_eng   = ordinary family designator interpreted under R_L

local declaration claim block in G_L:
  familyDesignator = f_eng
  targetKindCompatibility = U.Holon target-kind criterion
  viewpointRefs = {
    r_functional,
    r_procedural,
    r_allocation,
    r_module
  }

resolve_R_L(r_functional) = P_functional
resolve_R_L(r_procedural) = P_procedural
resolve_R_L(r_allocation) = P_allocation
resolve_R_L(r_module) = P_module
```

The four `r_*` variables must be bound to local `U.ViewpointRef` values. The four `P_*` variables must be bound to already admitted viewpoint episteme editions. `f_eng` and any reader-facing names are ordinary designators under `R_L`. Designator, reference, viewpoint episteme, any optional selected viewpoint-convention structure, declaration claim block, and catalogue L remain distinct.

The template does not admit P as `U.Viewpoint`, make another episteme a `U.View`, or establish publication. Use E.17.0 for both dependent-kind membership tests, E.17.1 for L and its declaration claim block, and E.24.PUB for publication.

The four positions are fixed for a project declaration that claims conformance to this template. For other viewpoints use E.17.0 directly. When reusable import is needed use another local E.17.1 declaration or a revised declaration in a later catalogue edition. A recurring label alone neither binds nor extends `f_eng`.

#### E.17.2:4.2 - Materialize each local viewpoint before binding its reference

Each `P_*` variable must be bound to one C.2.1 episteme that independently gains `U.Viewpoint` membership under E.17.0.

Reuse an adequate viewpoint. For new ones, take a recurring engineering question. Try answering it from the design, the actual installation or the available records, as the question requires. Use the distinctions you relied on to draft the coverage rules. Try again with just what those rules require and the reader’s stated preparation (§4.3). Where would a reader still have to guess? Use the missing distinctions to set the rules (E.17.0 §§4.8 and 4.6.1). Start with E.17.0's self-contained branch and give P its admitted target kind as EntityOfConcern and put the complete fixed target-kind, concern, admissibility, semantic-form, coverage, consistency, completeness, omission, and describing-use test in its ClaimGraph.

Use the structured branch only when the test in E.17.0:4.6.2 calls for it.

To establish any of the four positions for a new P:

1. identify the target kind and the complete fixed claims required by E.17.0;
2. in the ordinary self-contained branch, constitute P with that target kind as EntityOfConcern;
3. in the independently triggered structured branch, identify convention epistemes under their least-powerful admitted kinds, construct collection C under C.13, recover every selected obtaining direct relation, state ordinary constraint episteme `Q_org`, let a system perform the A.22 selection work, and identify selected structure S. Constitute P with S as EntityOfConcern;
4. apply the five E.17.0 viewpoint-membership conditions to the resulting P, then bind its project-local reader designator and `U.ViewpointRef`; and
5. record the resolution under `R_L` in the local declaration claim block.

No constituent, `Q_org`, or P becomes a `U.Signature` merely to fit this template. A constituent is a `U.MethodDescription` only when it describes one independently admitted method under A.3.2.

Selection work and its result remain separate from C, S, P, and selected relation occurrences. The table below gives optional recipes with template variables. A project supplies the values.

The four template positions use these concern objects and patterns when one project authors its P editions:

| Template position | Concern subjects and applicable claim-specific patterns |
|---|---|
| functional | `U.Transformation` under A.3.4; the independently identified holder System, with its qualified ability stated in the concern episteme under A.2.2; transformation-flow `U.Structure` under E.18 and A.22 |
| procedural | `U.Method` under A.3.1; transformation-flow `U.Structure` under E.18 and A.22; operational-state `U.Structure` under A.19.SPR and A.22 |
| allocation-responsibility | local system-role kind under A.2; when the view claims that one System counts under that kind, the separate C.3.2 judgment over candidate, kind, `KindSignature` edition, and context slice; an optional `KindExtension` representation only for a named set-consuming use; obtaining assignment occurrence under a directly declared `U.SystemRoleAssignment` species when an assignment claim is current; `SystemRoleKindRelationStructure` under A.2.7 and A.22; the independently identified holder System, with its qualified ability stated in the concern episteme under A.2.2; `U.Transformation` under A.3.4; an independently governed responsibility relation or selected structure when responsibility is current |
| module-interface | dependency `U.Structure` under B.1.1 and A.22; every module, interface, boundary, substitutability, or change-policy relation separately names its predicate, participants, obtaining test, and applicable pattern |

Keep these claim boundaries explicit:

- **Functional:** functioning status, input/output boundary, and functional-port coverage remain claims in `E_rule.functionalCoverage` unless the claim identifies a separate EntityOfConcern and states its predicate, participants, and obtaining test. A concern episteme about a Transformation, a holder's ability or a transformation-flow Structure has respectively that Transformation, holder System or Structure as EntityOfConcern. State the ability in its claim content. Select an ability-assertion episteme itself as subject only for a question about that assertion. When several of these concerns are needed, keep their subject accounts distinct. There is no universal function entity or one multi-subject concern episteme.
- **Procedural:** every method, order, state, concurrency, failure, and recovery claim designates its operational subject and the admitted method, state-transition, or transformation-flow relation that gives the claim meaning. A bounded coverage rule may remain in P, but a candidate E cannot satisfy it through vocabulary alone. For a MethodDescription claim, check that E describes how its own admitted Method subject is carried out (A.3.2). For a View claim, check conformance to the selected P. State wording alone establishes no Structure, and procedural content alone establishes no performed work. Add safety evidence only for a safety-bearing claim or named reliance.
- **Allocation-responsibility:** holder System, local system-role kind, four-input C.3.2 classification judgment, optional extension representation, assignment, transformer relation, allocation, segregation, capability, and responsibility remain separate typed claims or concern objects. A local system-role kind is not a classification judgment or assignment. Classification or assignment establishes neither responsibility nor Work.
- **Module-interface:** A.6.M `ModuleInterfaceClaim` remains claim content. Whole-holon, candidate-module, boundary, independently identified `InterfaceSpecification` episteme and its resolving reference, substitutability, and change-policy content stays in the coverage-rule episteme until a module-relation declaration supplies participant kinds, predicate, obtaining rule, and occurrence identity and current facts satisfy it. The claim record is not that relation and a module topic is not an EntityOfConcern.

Split any phrase spanning several subjects into separate concern epistemes, or retain it as one constraint claim over candidate content.

Give each stakeholder constituent exactly one referent—System, local system-role kind, claim-bearing C.3.2 classification-assertion episteme when that judgment is current, obtaining system-role assignment, C.13 collection-as-whole, or other independently governed subject.

A `KindExtension` remains an optional representation for a named set-consuming use, not the kind or judgment. Cite any responsibility concern through its separately governed direct predicate. Do not coerce heterogeneous constituents into Signatures merely to make the rows uniform.



The following four rows are structured-branch recipes. Every symbol is a template variable until a project binds values. A project using the ordinary self-contained P branch does not instantiate the structured recipe for that position.

| Project substrate after binding | Applied constraints, selected structure, and viewpoint episteme | Selected direct dependencies | Method and work boundary |
|---|---|---|---|
| `C_functional = {E_target.tevbHolon, E_admitted.tevbEpisteme, E_concern.functionalTransformation, E_concern.capability, E_concern.transformationFlowStructure, E_rule.functionalCoverage, E_rule.functionalModuleSeparation, E_rule.functionalRetargeting}` | `Q_org.functional` is an ordinary constraint episteme about C. A.22 selects `S_functional`; project `P_functional` has `EntityOfConcern=S_functional`, is assigned local reader designator `d_functional`, and passes E.17.0 viewpoint membership before `r_functional` is bound to it. | Each concern episteme depends on `E_target.tevbHolon`; `E_rule.functionalCoverage` depends on all three concern epistemes and `E_admitted.tevbEpisteme`; separation depends on functional-transformation concern; retargeting depends on the target. | No method constituent is required. A method convention enters only as `U.MethodDescription` after its method passes A.3.1. |
| `C_procedural = {E_target.tevbHolon, E_admitted.tevbEpisteme, E_concern.method, E_concern.transformationFlowStructure, E_concern.operationalStateStructure, E_rule.proceduralCoverage, E_rule.proceduralMethodBoundary, E_rule.proceduralNoWorkInference}` | `Q_org.procedural` is about C. A.22 selects `S_procedural`; project `P_procedural` has `EntityOfConcern=S_procedural`, is assigned local reader designator `d_procedural`, and passes E.17.0 membership before `r_procedural` is bound. | Each concern episteme depends on the target; coverage depends on all concerns and admitted-episteme kind; method boundary depends on method concern; no-work-inference depends on method and transformation-flow concerns. | When the holon is itself an admitted Method, the same conforming view can satisfy A.3.2 by describing how that Method is carried out. Concern selection, view construction, evaluation, and use do not form one method or workflow by mention. |
| `C_allocation = {E_target.tevbHolon, E_admitted.tevbEpisteme, E_concern.systemRoleKind, E_concern.systemRoleKindRelationStructure, E_concern.capability, E_concern.transformation, E_concern.responsibility, E_rule.allocationCoverage, E_rule.allocationNoWorkInference, E_rule.allocationRetargeting}`; add `E_concern.systemRoleClassification` only for an independently current four-input C.3.2 judgment, and add `E_concern.systemRoleAssignment` only for an independently current assignment claim | `Q_org.allocation` is about C. Use A.22 to select `S_allocation`; project `P_allocation` has `EntityOfConcern=S_allocation`, is assigned local reader designator `d_allocation`, and passes E.17.0 membership before `r_allocation` is bound. | Each current concern episteme depends on the target; coverage depends on all current concerns and the admitted-episteme kind; no-work-inference depends on whichever kind, classification, assignment, transformation, and responsibility concerns are current; retargeting depends on the target. | A bare *role* label, raw kind or relation reference, and raw Method are not collection members. Only current concern epistemes enter C. An allocation or analysis Method enters only through a MethodDescription episteme. |
| `C_module = {E_target.tevbHolon, E_admitted.tevbEpisteme, E_concern.dependencyStructure, E_rule.moduleCoverage, E_rule.interfaceTyping, E_rule.functionalModuleSeparation, E_rule.substitutabilityChange, E_rule.moduleRetargeting}` | `Q_org.module` is about C. A.22 selects `S_module`; project `P_module` has `EntityOfConcern=S_module`, is assigned local reader designator `d_module`, and passes E.17.0 membership before `r_module` is bound. | Dependency-structure concern depends on the target; coverage depends on target, dependency structure, and admitted-episteme kind; typing, functional separation, and substitutability/change depend on dependency structure; retargeting depends on target and dependency structure. | No method, work, or module relation enters by mention. A direct module or interface relation joins only after its own pattern supplies participants, obtaining law, and occurrence identity. |

Each project-bound structured witness remains independently recoverable. Constituent editions identify C. Every selected dependency occurrence passes the E.17.0 predicate. Optional `D_dependencyUse` states obtaining and named-use admissibility as separate claims. A.22 selects S from C, selected occurrences, applied Q constraints, and the use frame. P is then identified by its ClaimGraph, S EntityOfConcern, and effective scheme.

Changing only the Q edition leaves S unchanged when those selection inputs remain semantically unchanged. No topic list, citation, displayed edge, hidden O, D, template variable, or neighboring witness establishes that another structured witness meets these requirements.

The dependency relation in this table is `ViewpointConventionDependencyRelation` from E.17.0. It obtains only when interpreting or replaying the fixed claims of the dependent episteme relies on a criterion, law, public name, or method claim of the base episteme, and replacing the base edition or losing access to the required content can change that interpretation or replay. Co-membership, citation, or a visible arrow is insufficient.



When an A.22 selection judgment needs an explicit claim that one obtaining dependency occurrence is admissible for that use, identify the separate decision-use episteme described by E.17.0. Do not insert that decision, its evidence, or its evaluation result into the dependency relation or S identity.

#### E.17.2:4.3 - Keep the four concern conventions distinct

Start with the engineering question. What contribution of the holon or its use must the description explain or help design? Identify the holon. Where the result depends on its parts, trace how they contribute (A.1 §4.2). For an episteme, trace which claims together support the needed conclusion under its interpretation. For a Method, trace which operations and alternatives supply the required result under its applicability conditions. Attribute capabilities and actions to the Systems concerned. A view of the holon can describe its contribution without making it the performer. Use §4.4 when the question changes subject.

Try answering from the claims required by a candidate viewpoint. Vary what these claims leave open. If the answer or its grounds change, trace the difference to the effect, order of operations, allocation or connection that the description must also cover (§4.6). A single view may suffice. If no combination covers the question, identify the missing grounds (§7).

For a guarantee, establish where and when each condition must hold. With the same result for the whole, what could differ for an individual part or recipient? Check the combinations still possible together. For an additive total with each contribution counted once, subtract upper bounds on the other contributions from a lower bound on the total to bound one contribution below. Use bounds in the same units that hold together at the required times. A bound that falls short leaves open whether a violation is attainable. If success depends on control, group the possible situations by what each performer can distinguish in time. Seek a choice for each such group that the performer can enforce and that works with the others’ choices throughout the group. Check all outcomes still possible under that rule (C.43 §§4.1.1, 4.3). See E.17.2 §5.1 for the plant application.

**Functional.** A conforming candidate episteme foregrounds transformations, capabilities, effects, functional elements, or transformation-flow relations of its holon. It does not identify a module structure by functional vocabulary and does not mint `U.Function`. Any neighboring responsibility claim keeps the admitted System, local system-role kind, current C.3.2 classification judgment, assignment, kind-relation structure, capability, transformation, and direct responsibility relation separate. Use A.2, C.3.2, A.2.1, A.2.7, or the direct responsibility pattern for the claim made.

**Procedural.** A conforming candidate episteme foregrounds methods, order, state, concurrency, failure, and recovery related to its holon and designates the admitted method, state-transition, or transformation-flow relations on which each claim depends. A view about a factory may cover its restart Method while keeping the factory as its subject. If the holon described is the admitted restart Method itself, the same episteme also qualifies as a `U.MethodDescription` when it meets A.3.2. Ordinary operational recovery needs no safety package unless the claim is safety-bearing or a named receiving decision relies on one.

**Allocation-responsibility.** A conforming candidate episteme foregrounds Systems, local system-role kinds, current C.3.2 classification judgments, obtaining assignments, relations among those kinds, capabilities, transformations, and separately governed responsibility relations or selected structures related to its holon.

A label creates no kind, classification, or assignment. A classification judgment needs its candidate, kind, `KindSignature` edition, and context slice but no assignment. The view may state that judgment, but it does not make the criterion true or create an assignment or responsibility relation.

**Module-interface.** A conforming candidate episteme foregrounds constituent holons, dependency structures, boundaries, interfaces, compatibility, substitutability, and change policy. It remains distinct from the functional viewpoint. Many modules may support one transformation, one module may support several transformations, and either description may be incomplete without becoming the other.

The following are practitioner recognition and claim-shape cues, not embedded `StakeholderFamilies` or `AllowedEpistemeKinds` fields. A reader label creates neither a system-role classification nor an assignment and enters neither viewpoint nor view identity. When illustrating view recognition, identify the subject of E and show which rules of P its claims satisfy. For another question, show the participants and grounds of the relation on which its answer depends.

| Template position | Typical readers or concern holders | Distinctive claim-shape and conformance cues |
|---|---|---|
| functional | System-engineering and architecture readers, product or capability owners, and reliability or performance readers inspecting capability envelopes | Look for service-capability and promise content, delivery or access and API descriptions, input/output signatures, and functional-port boundaries as separate claims about the holon. Ground bounded behavior in transformations, capabilities, or a selected transformation-flow structure. Keep service delivery Work, access relations, publications, and module interfaces separate, and do not mint `U.Function`. |
| procedural | Operations and run-time owners, control and automation engineers, and safety readers | Look for operational subjects and admitted method, state-transition, and transformation-flow relations behind order, state, concurrency, failure, and recovery claims. Where step boundaries are current, make preconditions and postconditions explicit and type-checked. Open a safety-analysis basis or A.10 evidence path only when the current claim is safety-bearing or a named receiving decision relies on it. Otherwise stop at the operational relations and ordinary failure/recovery boundary. Within that triggered branch, use B.3 only when a named assurance claim for that use is current. Keep method, method description, work plan, dated Work, calendars, and selected state or flow structures distinct. |
| allocation-responsibility | Organization and operations designers, safety or compliance readers concerned with segregation of duties, and device or system engineers | Look for the admitted System and local system-role kind. When the claim says that System counts under the kind, recover the separate four-input C.3.2 judgment. Look separately for any assignment occurrence, segregation and escalation constraints, capability and transformation claims, and responsibility relation or structure. A kind locator is neither a classification result nor an assignment. For current responsibility, identify the duty and its holder under the applicable rule or decision. An assignment that satisfies a rule attaching that duty to its holder can establish it. An allocation label alone leaves this question open. |
| module-interface | Hardware or software architects, integration and test engineers, and lifecycle or maintenance readers concerned with replaceable units | Look for module decomposition, protocols, schemas, physical connectors, APIs, interface and conformance expectations, version and change policies, dependency and allowed-coupling structures, replaceability and variation points, and explicit functional-to-module correspondence or allocation without identity by default. Ports or connector diagrams do not establish module/interface relations; state and test each direct relation separately, and use A.6.4 for any functional-to-module retargeting. |

#### E.17.2:4.4 - Recognize holon-centered TEVB views by conformance

TEVB keeps two subjects explicit:

| Episteme | EntityOfConcern | Job |
|---|---|---|
| viewpoint episteme P | admitted target kind in the self-contained branch, or selected viewpoint-convention structure S only in a triggered structured branch | states the target-kind criterion, concerns, admitted episteme kinds, semantic-form, coverage, consistency, completeness, omission, and describing-use rules |
| candidate or view episteme E | one holon H admitted by P's target criterion | states claims about H. Whenever it relates H to another engineering object, it names the predicate, participants, and obtaining test |

`EpistemeViewpointConformanceRelation(E,P)` must obtain under the fixed E.17.0 predicate. Only then does E qualify as a `U.View` under this P. It may independently conform to a different viewpoint (§5.2). Direct authoring, query execution, A.6.3 construction, a reader-facing label, declaration membership, or publication does not establish that membership. A reader-facing system-role label also establishes neither the local kind nor a C.3.2 classification judgment or assignment.

For each selection in a describing use, including each of several used together, carry one `viewpointRef : U.ViewpointRef` resolving P under the effective reference scheme. Any reader-facing viewpoint name is only P's ordinary designator. The use qualification, designator, reference, and P remain distinct. An account can satisfy two viewpoints even when only one was selected for use. Selection identifies neither E nor H, establishes no conformance, and adds no conformance participant or episteme-identity field.

Recover H only as `EntityOfConcern(E)` from E's C.2.1 constitution. Do not import a legacy context tuple, generic bounded-context object, or model-use identity field into E, P, S, conformance, or selection. Another use may select another P while E remains unchanged. For a combined reading, resolve each viewpoint separately and establish how the descriptions relate to the same H. Use C.13 when the question concerns the collection or its membership.

If the required EntityOfConcern changes from H to one of its Methods, a local system-role kind, a system-role assignment, a transformation, a responsibility relation, or a structure, identify a candidate episteme about that subject. To use it as a view, choose a viewpoint that admits the subject and establish conformance. If H already is the required Method, the existing candidate can serve under either or both classifications established in §4.3.

#### E.17.2:4.5 - Import, subset, and extend one materialized local instance

An E.17.0 multi-view use can import TEVB only after it resolves one admitted project catalogue edition L, retrieves the declaration claim block designated by local `f_eng`, and resolves the imported `r_*` members or subset.

Open `<G_L, K_L, R_L>` under E.17.1:4.2 only when L or the declaration is new, missing, or disputed, or a named later use consumes the catalogue constitution as premises.

`f_eng` is only an ordinary designator inside L: it identifies neither L nor any viewpoint by itself and is not a member reference. Each imported reference resolves to P under `R_L`; any reader-facing viewpoint name is only P's designator.

A local subset names retained references, preserves `<editionDesignator(L), f_eng>` provenance, and records whether each omission is unused coverage or an intentional exclusion.

If local work changes only reader-facing aliases or adds examples, keep those as naming or annex content.

If it changes a viewpoint's target criterion, concerns, admitted episteme kinds, or conformance rules, identify another viewpoint episteme edition and bind another reference as needed.

If it changes declared family membership, identify another catalogue episteme carrying the revised declaration claim block. Do not keep an old designator while changing the P it resolves under the same effective scheme.

Several local families may be used together, but each member retains its catalogue provenance and resolved viewpoint edition. Similar labels do not merge members. Two projects can claim use of the same reusable family only when they resolve the same L, declaration, and member references. Independent instances of this template remain different local families even when all four labels match.

A project may bind its local four positions to reader names such as `Functional`, `Procedural`, `Allocation-Responsibility`, and `Module-Interface`. Those names do not perform the binding. A different reference-to-position mapping is another local declaration and must not silently reuse the earlier `f_eng` under `R_L`.

#### E.17.2:4.6 - Keep cross-view relations and publication separate

A materialized local TEVB instance provides four project references. The template alone provides none. Neither instance nor template asserts correspondence among resulting views. When a later engineering use depends on a relation between a functional claim and a module claim, or between a procedural claim and a system-role-assignment claim:

1. start from the effect, procedure, module or assignment named in the claim. Trace the effect to an operation that could produce it or the named operation to what it acts on and what it changes. For a proposed allocation, follow what each module would supply across its interfaces. Compare what the operation uses with what the participating systems could supply together under the stated conditions. For an assignment, check the assigned system’s ability to do its part. Where authorisation matters, identify who may act and on what terms. Use the design for a proposed arrangement and inspect the configuration or work for claims about what actually happened (E.17.0 §5.6). Identify the participating entities or epistemes;
2. state the realization, allocation, dependency, consistency, trace, or other direct relation claimed;
3. use the pattern that defines and tests that relation, including its obtaining law;
4. use A.6.RCD when no existing direct or derived relation is sufficient;
5. recover any representation's correspondence to that relation; use A.6.3.RT/A.6.3.RT.OE for expression construction or representation transition, adding C.29 when a mathematical inference or transfer question requires it.

If a receiving claim concerns dated `U.Work`, use A.15.1 for each Work, its Method, time and containing System. Identify actual performers under A.13 at the scale claimed. Several Systems may contribute to one Work, or results of separate Works may support the same cross-view conclusion. A claim that one of them performed a particular contribution under its assignment needs F.6 for that performer, Work, interval and obtaining assignment. The cross-view relation may be established independently of these performance claims.

A publisher authorized for the audience and use may make a selected TEVB view edition available. Establish the actual E.24.PUB publication through `PublicationExpressionRelation(selectedEdition,publicationExpression,boundedUseDeclaration)`, `PublicationExpressionBearingRelation(presentationCarrier,publicationExpression)`, and the five-participant `EpistemePublicationRelation(selectedEdition,audienceDeclaration,boundedUseDeclaration,publicationExpression,presentationCarrier)`. Identify the expression and carrier independently under their own domains.

When a reusable publication form is selected, establish `PublicationFormConformanceRelation(publicationExpression,publicationForm)`. The same expression witnesses the corresponding form-mediated expression and bearing relations.

Each exact relation retains its own participant set and maximal continuous obtaining interval; changing a participant or restoring its predicate after a gap yields another occurrence without reidentifying unchanged E or P. Broader availability through permitted expressions or carriers can continue when an exact publication changes. For a team using different publications, check that the permitted routes together reach each required reader when needed under E.24.PUB:4.2.1.

An existing expression and carrier may suffice. A claim that rendering, printing, upload or carrier manipulation took place requires grounds for that `U.Work`. A representation retains its correspondence to independently recovered objects or relations. C.29 adds the conditions for a mathematical inference or transfer.

A publication-side viewpoint, when current, is another viewpoint episteme selected by reference—not a TEVB position label reused as a form or file name. View episteme, viewpoint episteme, construction, conformance, form, carrier, publication, rendering, and representation remain distinct. Publication and representation make no represented world-side relation obtain.

