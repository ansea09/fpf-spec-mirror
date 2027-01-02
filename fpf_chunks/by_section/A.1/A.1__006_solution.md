---
chunk_kind: "child"
pattern_id: "A.1"
pattern_title: "Recognize a Whole with Parts (U.Holon and Admitted Holon Kinds)"
section_id: "A.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1/A.1__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.1 — Recognize a Whole with Parts (U.Holon and Admitted Holon Kinds)"
  - "A.1:4 — Solution"
line_start: 3521
line_end: 3671
dependencies:
  - "A.1.1"
  - "A.1.STM"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.22"
  - "A.3.4"
  - "A.6.1"
  - "B.2"
  - "B.3"
  - "B.3.5"
  - "C.13"
  - "C.2.1"
  - "C.20"
  - "C.30"
  - "E.10.ARCH"
  - "E.24.UK"
  - "G.11"
keywords:
  - "U.Discipline"
  - "U.Episteme"
  - "U.Method"
  - "U.System"
  - "U.Work"
  - "boundary crossing"
  - "delimitation"
  - "identity"
---

### A.1:4 - Solution

Use A.1 to distinguish a referenceable entity from a candidate that satisfies the constructive holon criterion under an already admitted public holon kind.

```text
U.Entity
  U.Holon
    U.System
    U.Episteme
    U.Method           only under A.3.1 and direct method-composition patterns
    U.Work             only under A.15.1
    U.Discipline       only under C.20
named C.3 U.Kind   only when the admission predicate defined in the subject pattern is satisfied
```

This is not a classical taxonomic ladder. `E.24.UK` is the pattern for public U-kind admission; A.1 is the pattern for recognition of candidates under the admitted holon kinds and the kind-specific patterns shown above. A selected `U.Structure`, including `BoundedModelUseStructure`, remains dependent relation organization rather than a holon kind.

#### A.1:4.1 - U.Entity

`U.Entity` is anything that can be individuated and referenced. It carries no part-whole, acting, claim-bearing, model-use, or architecture assumption by itself.

When observations may concern the same continuing entity and the next use depends on that identification, use A.1.RI. It constructs and compares connections under the entity's continuation criterion and the applicable subject and observation rules. An adequate available identification can be used directly.

Use `U.Entity` when the current move only needs to point to something. What, if anything, must you establish about its constitution for the next move ([§5.5](https://fpf.tools/A.1:5.5))?

Do not apply holon aggregation, part-whole grounding, acting-system roles, or architecture claims to a bare `U.Entity` unless its actual construction satisfies the A.1 criterion for `U.Holon` or a kind-specific criterion for another already admitted public holon kind.

#### A.1:4.2 - U.Holon And Context-Independent Recognition

`U.Holon` is the broad part-whole EntityOfConcern: a `U.Entity` whose actual construction supports treatment as a whole with parts and as a possible part of a larger whole.

Keep ontology admission and candidate recognition separate. Use `E.24.UK` for the one-time FPF decision that admits `U.Holon` and every other public holon kind. A.1 is the pattern for the constructive criterion by which a candidate is recognized under an already admitted kind. `C.3.2` supplies three-valued discipline only for project-local kind membership; it does not own recognition under an admitted public holon kind. Candidate classification is a judgment about that entity; it is not a direct relation to a pattern edition, criterion episteme, evaluator, evidence set, or status value.

To establish positive recognition, recover the following six constructive components for the same candidate.

1. **Candidate.** Identify one `U.Entity` under its direct identity rule.
2. **Constituents.** Identify the entities claimed to constitute this candidate. Nearby entities, members of a set, sampled points, and arbitrary slices are not constituents by inclusion or wording.
3. **Constructive part relations and assembly.** Recover the obtaining part-relation occurrences under their direct patterns and the assembly by which those constituents compose this candidate. A list, diagram, or shared boundary does not establish those relations.
4. **Reidentification rule.** State the rule that distinguishes this whole and says which constituent, relation, boundary, or phase changes preserve or end its identity. Try two constructions that give the same result. Which differences in origin, connections or subsequent history would count under that rule? Follow the candidate through the changes. If the rule gives only a sufficient test for continuity, failure of that test leaves identity open ([A.1.RI §4](https://fpf.tools/A.1.RI:4)).
5. **Composition-grounded characteristic of the whole.** Trace how the parts fit together under the construction rule for this kind of whole (§§4.2.1–4.3). What can the system do, the combined claims explain or the method achieve by bringing these contributions together? Where possible, keep the parts and vary how they fit. Alternatively, work out what each part could supply alone. Recover at least one characteristic whose value or state is produced or sustained by the composition and is not attributable to one constituent alone.
6. **Possible participation in a larger constructive assembly.** Establish what belongs to the candidate, which characteristics and connections the proposed larger assembly requires, and what preserves the candidate’s identity. Check any interface the construction rule requires. Those facts must satisfy the applicability and compatibility conditions of at least one governed larger-assembly construction method or rule under which an admissible construction would include this candidate as a constituent while preserving its identity. An episteme may describe that method or state that rule and its conditions.

Name the already admitted holon kind and its direct kind-specific pattern separately from those six components. The candidate satisfies the A.1 criterion when all six world-side components hold and any kind-specific condition is satisfied; it fails when a required component or condition does not hold. Satisfaction or failure does not vary with current evidence availability or evaluator access. Replacing a constituent or part-relation occurrence preserves the same holon only when the reidentification rule admits that change. An unassembled collection fails even when a project card calls it a holon.

Dated classification work belongs to `A.15.1`. When a reusable typed recognition-evaluation operation is current, `A.6.1` governs its declared arguments and result plus the actual application bindings. The evaluation returns `true` when its governed inputs determine satisfaction, `false` when they determine failure, and `unknown` when missing evidence or an unavailable dependency prevents either determination. `unknown` is an evaluation result, not a third candidate state: the same candidate can satisfy or fail the criterion while the current evaluation remains unable to determine which.

Check first that the observations and background constraints admit at least one account of the candidate. If they conflict, resolve or report the conflict before drawing a conclusion from them. On each remaining account test **all** the conditions together. Can you establish the classification on every account, rule it out on every account or still get both answers? You can sometimes rule it out without identifying a single condition that fails throughout.

When another use must inspect or cite the judgment, identify a C.2.1 classification assertion or evaluation result about the candidate. State the kind, criterion, evaluation frame, judgment and grounds. For `unknown`, give the unresolved difference and its effect on the decision.

The agent responsible for the next decision can rely on the judgment, decline to rely on it, defer the decision or reopen the question. Evidence and assurance relations support or warrant assertion claim content. Use G.11 to test whether the selected assertion edition is current. `B.2` addresses the different question whether the existing whole is no longer the right EntityOfConcern for a receiving use. A.1 recognition alone does not establish a B.2 whole-reidentification claim or select B.2.

Return the judgment to the original decision. If the project relies on this entity being a system, the recipient can withhold reliance while membership remains open. [A.1.STM §4.1](https://fpf.tools/A.1.STM:4.1) takes up the project question.

**Historical read path.** Older FPF writing may use `super-holon`. Under `F.13`, recover what the writer meant by it, retaining the alternatives the passage leaves open. If they meant a larger system containing `S`, test that part-whole claim separately. Interaction, change, control, teaching, measurement or repair alone does not establish it. Current FPF does not use that historical expression as a head. `Environment` means the external referents and crossing relations made relevant by a stated system delimitation and use; a medium is named as such only when that medium is the subject. Neither denotes a generic `Context` or identifies a containing whole. A containing-system claim names the larger system and the obtaining part-whole relation.

##### A.1:4.2.1 - How do I find the whole?

*Where does the result come from? → What has to work together? → Which contributors belong to this whole? → What could change while it remains the same whole? → Where could the whole itself serve as a part?*

**From a result to its possible sources.** Where would a change affect what the recipient can do or explain? Work back from there to the interaction, operation or inference that supplies the result. What could prevent it? Look for what overcomes that difficulty and for other ways to do so. Keep together the contributions each way needs ([B.1 §4.4](https://fpf.tools/B.1:4.4)).

**What if you have yet to choose what to create?** At the same step in the recipient’s work, try supplying grounds for a conclusion, a way of acting or something they could use directly. Which changes would suffice together? [Develop a concept for the whole in use](https://fpf.tools/A.1.USE:4). To establish what already belongs to a whole, follow the rule for its kind below.

**Does the source belong?** Try supplying the same contribution from outside the proposed whole. What connection or event would distinguish that exchange from incorporating the source itself? Apply the construction rule for this kind of whole. Look for a connection or event the rule requires for inclusion and find out whether it occurred or holds. Compare the arrangements that fit the result and the other facts. If none fits, revisit the premises. Once you have established that at least one fits, check what they have in common. If the rule puts the source inside in every one, it belongs. If it puts the source outside in every one, it does not. To show that the facts leave the question open, find two arrangements that fit them, one with the source as a part and one without. For a Method, its construction can admit an alternative submethod no one has used yet. To count work as part of a particular performance, establish how the actions combined to make up that performance ([§4.3](https://fpf.tools/A.1:4.3), [B.1.5 §4.1](https://fpf.tools/B.1.5:4.1), [B.1.5.EW §4.2](https://fpf.tools/B.1.5.EW:4.2)). Even an indispensable input can come from separate work.

**From this whole to a larger one.** Look at the candidate’s construction or at how it is used. What could it supply to other parts or require of them? For an existing connection, follow it to the other contributors. What could they form together? To propose a larger whole, look for a design or rule of composition that calls for a part with those properties. [Searching for a use](https://fpf.tools/C.40.NU:4.2) can suggest where to look. A source can also supply its contribution from outside. Under what rule would the larger whole incorporate the candidate itself? Work back from that rule to what the candidate and the other parts must allow. Follow the proposed assembly forward. Do those conditions hold together, and does this very candidate survive as a part? If the construction calls for a substitute, ask which condition forced the substitution and look for another way to meet it.

One admissible construction establishes possibility for condition 6. When an attempt fails, rule out just the constructions that fail for that reason. To exclude participation, account for every admissible way of assembling the larger whole, including other possible wholes. One missing condition can settle this if every construction requires it. If several cases still fit the facts, each may admit its own construction. That can settle condition 6 even when the choice of construction is open. To commit in advance, find one that works across those cases or a way to learn enough and adapt in time. To claim actual inclusion, establish which part relation holds ([§5.1](https://fpf.tools/A.1:5.1)).

#### A.1:4.3 - Admitted Holon Kinds

**Which relation must you establish?** Start with the whole whose composition matters. To go up one scale, take that whole as the proposed part and apply the construction rule of the *receiving* whole. Which conditions would incorporate this very part? Check its continued identity under its own rule ([§4.2.1](https://fpf.tools/A.1:4.2.1)). When you repeat the step, trace the part in the larger assembly back to the whole you just identified. Could a different item of the same kind have taken its place? Match the features, connections or history that identify it under its own rule. If a part of the first whole must itself count as a part of the larger one, check whether the rules let you combine the two relations to reach that conclusion. The admitted kinds give different places to look.

- `U.System` is a physically embodied acting holon. Establish which connections integrate the candidate component into the system’s organization. For a system entering a larger one, can it make the required connections and continue as the same operating unit under the changes its rule allows ([§5.1](https://fpf.tools/A.1:5.1), [C.13 §4.1](https://fpf.tools/C.13:4.1))?
- `U.Episteme` is a non-agentive claim-bearing holon. Recover the semantic parts and how their combination sustains what the whole asserts or explains. For inclusion in a wider argument, establish how the argument incorporates that content. Does it preserve the claims, EntityOfConcern and effective ReferenceScheme that identify this episteme under C.2.1? Establish constitution, empirical grounding and edition separately ([§5.2](https://fpf.tools/A.1:5.2)).
- `U.Work` is a dated 4D occurrence holon under A.15.1. For an operational part, identify both performances. What governed the choice, execution and correction of the proposed contribution? Did the participants carry out a step of this very job or supply it with a result of separate work? Timing and use of the result alone leave both open ([§5.1](https://fpf.tools/A.1:5.1), [A.15.1 §4.1a](https://fpf.tools/A.15.1:4.1a)).
- `U.Discipline` is a field-level practice-and-knowledge holon. Follow knowledge into the practices it guides and findings from practice back into the evaluation of that knowledge. If a wider field draws on the result, does its own assembly incorporate the continuing discipline with that coupling? Test the contribution and the interval over which the connection holds ([C.20 §4.2](https://fpf.tools/C.20:4.2), [§5.1 there](https://fpf.tools/C.20:5.1)).
- `U.Method` is defined in A.3.1. Which operation does the encompassing Method require or admit as an alternative for a required contribution? Establish how its result or effect enters the reusable action under that rule ([B.1.5 §4.1](https://fpf.tools/B.1.5:4.1)). The rule can establish inclusion before any performance ([§5.1](https://fpf.tools/A.1:5.1)).

A project-local holon classification names its concrete C.3 `U.Kind`, the A.1 criterion, any kind-specific criterion, and the direct patterns for the construction facts it uses. A proposed public `U.*` holon kind first passes `E.24.UK` and gains one subject pattern. Before relying on a claim that depends on the candidate being a holon, recover its candidate-side criterion.

To recognize a candidate as a holon, establish the six components in A.1:4.2 and any conditions for the kind you claim. A name, evidence of action or a B.2 finding alone cannot establish holonhood. Identify the participating entities and their boundaries. Establish which are constituents, how they form this whole and what preserves its identity. Test the resulting characteristic of the whole and compatibility with a larger assembly. What you can establish depends on the evidence available to you. What constitutes the whole can remain the same as that evidence changes. Relations may arrange, constrain, assign, qualify, or describe constituents; those relations do not become constituents by that fact.

`U.Method` and a local system-role kind are not decided by whether they act. `U.Episteme` already shows that a non-agentive object can be a holon. `U.Method` is a non-agentive holon kind: submethods can compose into whole methods with their own preconditions, effects, invariants, interfaces, constraints, and assurance hooks, and a whole method can participate in a larger method. A step label or step description is not a method part by label: first recover a `U.Method` submethod rather than a method-description node, order relation, work-plan item, or work occurrence.

A local system-role kind is instead a local `U.Kind` whose candidates are `U.System` values; it is neither a public root U-kind nor a holon kind by kind identity. C.3 recovers it through the candidate domain, operative condition for a stable, assignable, work-facing contribution, intended member/non-member boundary, and continuity rule. A practice or source reference only locates or prompts comparison of the definition; the current `KindSignature` states the candidate-side condition against direct features of the system. Assignment may be one criterion only when that signature says so; assignment alone does not confer family-wide membership.

The assignment occurrence, assignment state, capability, responsibility, permission, commitment, obligation, method participation, and `SystemRoleKindRelationStructure` remain neighboring objects or relations rather than parts of the kind.

#### A.1:4.4 - U.System

`U.System` is a physically embodied acting holon kind. It can participate in system-role assignments, capability relations, method enactment, mechanism realization, work occurrences, transformations, functioning relations, and responsibility-bearing claims when their direct patterns make those claims current.

Its kind-specific condition is acting eligibility: the recognized whole is physically embodied and has an organization of constituents and interactions through which it can causally participate in work or transformation while preserving its identity. Physical embodiment can be distributed across agents, devices and connections; a running software System has an execution substrate. The whole's reidentification rule determines which changes of its constituents preserve it. Capability evidence or actual participation can support a classification assertion; a `U.SystemRoleAssignment`, work occurrence, or capability relation does not create the system by participation alone.

Keep those relations separate:

- Use `A.2.1` to state the `U.SystemRoleAssignment` occurrence whose `HolderSystemSlot` is filled by the system.
- `A.2.2` governs capability claims about that system.
- `A.3.1`, `A.3.2`, and the mechanism family govern method, method description, and mechanism realization.
- `A.15.1` governs independently admitted performed Work; recover its actual performer's agency basis through A.13, and use F.6 only when precise assignment-bound attribution is needed.
- `A.3.4` governs the bounded transformation; the direct subject-relation pattern defines or constrains the system's participation in it.
- Functioning, evidence, assurance, temporal, and dynamics claims remain with their direct patterns.

A.1 introduces no omnibus participation relation over references to all those occurrences. Listing them together in a worked case creates no additional world-side relation. If the selected organization among several direct relations changes an engineering decision, select that organization as `U.Structure` under A.22 and keep every constituent occurrence under its direct identity. Claim scope, effective reference scheme, and optional model-use structure qualify each dependent assertion only where its direct pattern makes them current.

#### A.1:4.5 - U.Episteme

`U.Episteme` is a claim-bearing, non-agentive holon kind. Acting systems can use, cite, publish, represent, structure, compare, interpret, or rely on it through separately governed relations. Work may yield another edition, but changed claim content identifies another episteme under C.2.1 rather than an in-place transformation of the same one.

Use `C.2.1` for episteme identity, `EpistemeConstitutionRelation`, and the direct empirical-grounding and edition relations declared there. Use the neighboring direct patterns for viewpoint, view, claim scope, bounded model use, evidence, publication, source use, carrier, and representation. A.1 only says that an episteme can be treated as a holon when part-whole treatment of the claim-bearing object is current.

A system may decide, approve, perform work, promise, revise, authorize, or bear responsibility through separately governed relations and Work. Classification by a local system-role kind or an assignment to it supplies none of those acts, permissions, commitments, or responsibilities by itself.

#### A.1:4.6 - Recover Holon Delimitation And Boundary Crossing

Start with the whole and the contribution in question. Under the construction rule for that kind of whole, what would make the contributor a part of it (§§4.2.1–4.3)? Look for the connection that rule requires. If you start from a line on a drawing, check the key or drawing convention. Does it mark which items belong together, a passage between them or simply the extent of the view? For a proposal, trace the connections the design provides for. For an existing whole, check how the contributions actually fit together. For installed equipment, the assembly itself or its installation history can help distinguish a constituent from an outside supply or an item shown alongside. Leave unresolved any distinction the evidence cannot settle. When a claim concerns where a holon is delimited, recover the delimitation relation, criterion, or selected structure supplied by the direct holon, mereology, architecture, or domain pattern. Do not force an identity rule, collection-belonging relation, environment relation, selected structure, and boundary condition into one universal relation signature. Those objects have different kinds and predicates.

When one direct relation crosses that delimitation, keep the direct relation occurrence under its own pattern. State the delimited holon, the direct crossing relation, direction, fit, loss, scope, and qualification window that are current for that use. When the claim also needs a semantic correspondence or difference between two F.17 local senses from different semantic contexts, use F.9 for that Bridge question. A crossing classification does not replace the signal, control, measurement, transformation, source-use, publication-use, evidence-use, coupling, or other direct relation occurrence.

Do not call every boundary an interface. Use interface language only when a governing signature, module, architecture, port, or interface pattern makes interface meaning current.

External holon vocabularies do not admit FPF kinds or establish candidate holonhood by label. Recover the current FPF claim first. Acting-agent and organization claims test the `U.System` criterion; data, document, and projected-content claims usually use `U.Episteme`, publication, source-use, evidence, or description rules; process-holon wording uses work, method, work-plan, or transformation rules; portal or traversal wording uses an access, crossing, policy, or evidence relation. A candidate-side holon or system claim passes only when the A.1 criterion is satisfied.

A Markov blanket is not a holon boundary by name. First recover whether the source names accepted local Markov dynamics, a mathematical or probabilistic lens, a holon-delimitation claim, a physical interface module or component, a functional element, a boundary description, or an agency-threshold claim. For a statistical separation, identify the variables and the joint distribution under consideration. Check conditional independence under that model (A.6 §4.2, C.29 §4.2b). For an application, establish what each variable represents and how its values were or could be obtained. To test a proposed physical boundary, check the actual connections separately (§4.2.1). Apply the rule that defines or tests the recovered claim. The candidate is a holon under A.1 only when its constructive criterion is satisfied; the neighboring delimitation claim does not establish holonhood.

#### A.1:4.7 - Collections, Collection-As-Whole, And Acting Collectives

A collection becomes a recognized `U.System` only when it satisfies the constructive and acting-eligibility conditions below.

Start with the claim needed by the task. Use the collection's own rule and A.14 for membership; the complete six-part A.1 test for a possible holon; and the additional acting-eligibility condition for a collective System. Use C.13 for a construction account of already established belonging, C.16 for a characteristic of the whole, and B.3.5 only for a named assurance use. B.2 addresses the separate whole-reidentification question.

An acting collective must satisfy all six A.1 components, be physically embodied, and have an organization of constituents and interactions through which it can causally participate in work or transformation while preserving its identity. Assignment, capability, method and performed-Work claims require their own bases under the direct patterns in section 4.4. If only collection membership is established, state that collection claim; if missing evidence prevents a requested System classification, the evaluation result is `unknown` under section 4.2.

#### A.1:4.8 - Constructional Grounding

A.1 governs constructive holon recognition. Part-relation patterns govern part relations; C.13 governs constructional grounding; E.24.UK governs public-kind admission.

Use A.14 and the direct relation patterns to identify collection belonging and any independently obtaining component, portion, aspect, phase, constituent, or other constructive part relation. Use C.13 to report how already grounded facts form a collection, assemble the candidate, or distinguish an aspect. If a C.13 trace is materialized, it is a C.2.1 episteme about that construction. Use B.3.5 only when a named assurance use elects its profile.

Systems, epistemes, methods, dated work occurrences, and disciplines are admitted holon kinds under their direct patterns. C.13 may describe their construction only after those patterns identify the parts and whole-forming relations for the candidate. A selected `U.Structure`, including `BoundedModelUseStructure`, organizes already identified relations for a use; selecting or drawing that structure does not establish constructive part-whole relations or that its constituents form a holon; it supplies neither acting eligibility nor a B.2 whole-reidentification result.

The criterion excludes unrestricted composition. A set of nearby objects, graph, diagram, system-role-kind or assignment bundle, method algebra, work breakdown, or source table does not become a holon merely because it can be listed or represented as a whole. Several independently identified transformations likewise do not become parts of one composite transformation from shared timing, a changed referent, a method or work decomposition, or a C.13 trace. When the work requires positive transformation composition or transformation holonhood and no direct composition pattern supplies the candidate whole, constituents, contribution, compatibility, and reidentification rule, retain the blocker and stop before A.1 classification.

#### A.1:4.9 - Slot Filling Does Not Create A Kind

A system that fills `HolderSystemSlot` of a `U.SystemRoleAssignment` occurrence remains a system. An episteme that participates as the EntityOfConcern in an `EpistemeConstitutionRelation` remains an episteme. A system can participate in a transformation through a governed direct relation without thereby becoming a part of the changed holon or the larger whole containing it. A holon that participates as the EntityOfConcern of a structure-description episteme remains that holon rather than becoming the description.

The SlotSpec belongs to the direct relation declaration. Its SlotKind names the local participant slot; its ValueKind constrains admissible fillers. Filling that slot establishes neither a new intrinsic kind for the filler nor a new relation occurrence unless the direct obtaining predicate and identity rule are also satisfied. Use the subject pattern before introducing any durable kind name.

