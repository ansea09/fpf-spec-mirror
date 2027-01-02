---
chunk_kind: "child"
pattern_id: "C.32.CONWAY"
pattern_title: "Architecture-Influence and Transformed-Architecture Correspondence"
section_id: "C.32.CONWAY:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.CONWAY/C.32.CONWAY__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.CONWAY — Architecture-Influence and Transformed-Architecture Correspondence"
  - "C.32.CONWAY:4 — Solution"
line_start: 91326
line_end: 91461
dependencies:
  - "A.10"
  - "A.12"
  - "A.13"
  - "A.15.1"
  - "A.19.CPM"
  - "A.2.1"
  - "A.22"
  - "A.3.4"
  - "A.3.4.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.11"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.ACS"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.MWA.PP"
  - "C.32.PAD"
  - "E.18"
  - "E.18.NET"
  - "F.6"
  - "G.5"
  - "U.Structure"
keywords:
  - "Conway’s law"
  - "architecture influence"
  - "correspondence"
  - "design organization"
  - "mirroring"
  - "qualified pair"
---

### C.32.CONWAY:4 - Solution

*Start with what the design must achieve. Trace it to decisions about the parts that must agree. Who can reopen those decisions together while there is still a choice? Try another way to connect the parts. Follow the proposed change from the first question someone would have to raise to an agreement the designers could use. Where would they get stuck? Which designs could they explore if they changed how they divide the work or communicate? What might become harder to change?*

For design work begin with [§4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1). Use §4.1 to distinguish an explanation, a proposal and a claim about what actually happened.

Use the local frame when a record of the constraint and possible changes helps. When a new reusable relation kind is needed, admit it through the applicable E.24-family pattern and direct settlement. Use an adequate existing relation directly. Use the relation's predicate and applicability to test the current pair. If current facts or constituting history satisfy the predicate, one world-side occurrence obtains and the row may cite its exact identity. If the predicate is false, no exact pair row is asserted. If the current facts do not decide it, identify the missing facts and what the available information still permits you to conclude. Use `missing-governor` only when no direct relation kind and predicate govern the intended pair and use.

#### C.32.CONWAY:4.1 - Keep acting, influence, and correspondence facts separate

1. **What are you trying to explain?** To investigate which designs the organization could explore, follow [§4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1). An alternative can disappear before anyone changes the system. When reporting a change, name the domain action and identify `changedReferentRef` independently. Add `actualTransformationRef` only when A.3.4 independently admits one bounded change of that same continuing referent; keep actor-side and Work-to-change relations under their subject patterns. Architecture influence identifies none of those facts.
2. **Add acting and performance facts only when claimed.** Every precise performer is one exact `U.System` recovered through A.13. Claimed performance requires one exact dated `U.Work` independently admitted through A.15.1 and the exact actor-side or Work-to-change relation needed by the claim. When this frame or its receiving use consumes precise assignment-bound attribution, separately represent the same obtaining A.13 assignment and its declared A.2.1 species, and test F.6 `performedUnderAssignment(W, RA)`; then compare `S` with `RA.HolderSystemSlot`. F.6 identifies neither assignment nor performer, and missing or failed F.6 attribution alone leaves the Work intact while its independent A.13/A.15.1 grounds hold. Use A.15.1 `CC-A15.1-17` when several systems jointly perform one Work occurrence or when the use instead needs a Work occurrence with separately performed constituent occurrences.
3. **Name every influence source by kind.** Architecture, selected structure, Work, communication, constraint, and candidate-synthesis results retain their kinds and direct influence relations. Influence alone supplies no system identity, system-role kind or assignment, Work, performer status, changed-referent identity, or transformation participation.
4. **Are you relating two architectures?** For a constraint of another kind, use its own grounds. For an exact pair row, name one obtaining influence-source C.30 `ArchitectureRelation` and one obtaining transformed-side C.30 `ArchitectureRelation`, with each exact holon and selected-`U.Structure` participant. Their architecture-bearing holons may differ from every acting system. Record equality only when independent actor and architecture-bearer facts establish it. If either side is only candidate, required, desired, or expected, keep its exact `ArchitectureClaim`. For work on a change, you can describe the pair in the synthesis frame. Only actual architectures qualify for an exact row.
5. **For a proposed change, find the structures and characteristics that matter to it.** Use the available source-side and transformed-side structures, intended gain and known loss. For an unexplained dependency, use :4.1.1 to recover its operative condition or a discriminating inquiry. Include a window or source return when the use depends on it. A comparison relies on its relevant bound C.32.ACS criteria and any declared C.25 slots; earlier candidate construction can retain provisional heads.
6. **When seeking a remedy, consider four candidate forms.** Change the influence-source side, change the transformed architecture, change both, or keep a bounded mismatch with an explicit cost and reopen trigger. Develop the applicable alternatives and explain a consequential exclusion; an adequate existing candidate need not be rebuilt.
7. **Establish any mathematical correspondence under its definitions and assumptions.** Use C.29 when choosing or transferring the representation, or relying on its result, leaves an unresolved question. A correspondence row alone establishes no homomorphism, equivalence or architecture adequacy.
8. **Stop at the next governed claim.** Send comparison, selection, publication, choice, decision, evidence, assurance, gate, Work, or organization-governance claims to their patterns.

##### C.32.CONWAY:4.1.1 - How the organization of design shapes the alternatives

**How does the division of design work shape the system?** Start before the design is settled. Which parts of the problem can each group explore? Who can propose a different division? Which decisions will one group make on the assumption that another has already settled something? A division of work can shape a design before anybody proposes its modules. Alternatives requiring someone to question both assignments together can disappear from consideration when no one has that remit or contact.

**Recover the two structures independently.** Identify what the designers were developing and the period in question. For a system, recover its intended design at that time. At what scale was the division of the problem still open then? For that system, follow a required result back to the contributions it takes. Identify the modules that supply them and what must pass between them. If nobody had yet divided the system into modules, try a division using C.32 §4, step 4. Keep this proposal separate from evidence of what the designers had in mind. For each interface, which decisions on opposite sides must agree for the system to work? Follow dependencies through shared resources and conventions as well as declared interfaces. Look for a change within one part that would oblige someone to reconsider another part. Include dependencies that constrain several parts together.

For a theory, start with a conclusion to explain. Follow the derivation to the premises and rules it needs. At a proposed division, identify what one account must establish for another to use and which assumptions the accounts must share. Try changing a premise on one side. Find which derivations would lose a premise and whether another available argument still warrants the conclusion. For a new prediction, hold fixed what the second group already knows. Could two situations agree on everything the first group undertakes to supply and still require different predictions? Work back from the first operation where the missing information matters. What would let the second group perform it, and can the first group establish and communicate that much? Try changing the receiving calculation too. Who could propose a revision to both accounts while the shared assumptions are still open? See [§5.2](https://fpf.tools/C.32.CONWAY:5.2).

On the creator side, recover the groups doing the design, what each can decide and how they actually work things out with one another. Who could first raise a question about the interface? If there was a proposal, follow it through objections and revisions to the decision or the point where work stopped. Who learnt of the issue, what could they change then, and how did the affected designers learn of the resolution? Check shared specifications and tools, informal contacts and intermediaries. A reporting line alone tells you neither what the participants can settle nor what they did settle.

**Join the accounts through the design decisions.** For each module identify the group, if any, doing most of its design. Which decisions inside the module fall to others or have no owner? What else do the designers of this module contribute to other modules? Consult the contributors on both sides where possible. Check drafts, assignments and changes for evidence of what each could decide and what each did. Mark what cannot be reconstructed. Keep joint assignments visible. A decision about the way two parts fit together can fall between two complete lists of parts.

* From each interdependent choice, find the designers who must resolve it. Inside one group, check how they reach agreement. Across groups, trace what each must learn or establish, through whom, in which direction and before which choices become costly to reopen. Where no exchange is visible, look for a previous agreement that settles this choice, an indirect path, a missing observation or an unresolved dependency. What happens on the first change outside the agreement?
* From an unexpected or repeated exchange, ask which choice the participants were examining and what, if anything, they changed or confirmed. Which dependency would explain why these designers need to consult each other? Trace the effect through intermediate parts as well as direct interfaces. Check the proposed explanation against the design and its history. A previously unrecognised interface, shared operating limit or disputed assignment can surface here. Groups can also communicate for other purposes. A conversation alone establishes no interface.

**What would mirroring mean here?** For this graph test take interfaces between pairs of subsystems. Keep dependencies involving more participants together for the check in §4.1.1. Suppose each subsystem has one group responsible for its design. List each interface with its two subsystems and their groups. Mark the interfaces within a group so you can examine them separately. For the others, compare this list with evidence of what each pair of groups actually negotiated.

You can draw the first list as a graph of subsystems linked by interfaces. On a copy, label each point with its design group and merge points with the same label. Keep each interface identifiable even when several now join the same pair of groups. Independently draw a second graph with a point for each design group and a link between any two that negotiated. If each interface between groups was negotiated by those groups, the second graph must link every pair of distinct groups joined on your copy. To establish negotiation of each particular interface, match it to the subject of the negotiation. In mathematical terms, on the interfaces between groups, assigning each subsystem to its group preserves adjacency. This is the graph homomorphism test. To include links within a group in that test, you would also need a loop at that group in the second graph and evidence for the internal coordination it represents.

For the reverse inclusion between distinct groups, every pair counted as negotiating must also share such an interface. This latter condition needs its own evidence. Even if the same pairs appear on both sides, a negotiation about one interface can mask the absence of any discussion about another between those groups. A group can help another learn or explore a design that never gets built. Conversely, two subsystems with no direct interface may belong to groups that negotiated over other subsystems. Lack of a link in the first graph need not carry over to the second. Compare the same groups at the same scale and over the same period. Conway mapped from subsystems to designers to describe this correspondence. His explanation runs from the organization of design to the alternatives its members can effectively pursue. For shared responsibility, an intermediary or a standing standard, go back to the particular decisions and how they were settled. [See §5.1](https://fpf.tools/C.32.CONWAY:5.1).

**What does a missing connection exclude?** Fix the agreements already available. Keep the design choices each group is meant to make independently. Can every combination they could choose meet the interface conditions? If so, those conditions require no further exchange for those choices. Otherwise find a combination that fails. Which choice elsewhere would have made it work? Independent discretion as proposed admits a failure. If no choice elsewhere can work, reconsider the choice itself. Otherwise, to keep the working alternatives, find where the designers could rule out the incompatible combination together. They could settle a dependency before dividing the work, exchange a decision later or move the linked decisions into one remit. To keep the assignments, [derive what to agree on first](https://fpf.tools/C.31:4.1.1) from combinations that would fail. To change them, [find which decisions to keep together](https://fpf.tools/C.31.IA:4.4). A failed combination does not show that no design can work.

**Who must still be able to choose?** Work back from the decisions the project leaves to each designer. Which alternatives must that designer still have after the others have committed? For each alternative, find what the other groups would have to supply. At each commitment, what can the group making it tell about the designer’s choice? Find [one preparation that serves every option still possible given that information](https://fpf.tools/C.32:4). Check that the groups can act on their own information and still deliver the promised result together ([C.32.LCA §4.4](https://fpf.tools/C.32.LCA:4.4)). Could they agree on how to respond now and leave the choice to the designer? Compare that arrangement with fixing the design in advance or moving the decision. All the same designs might be possible across separate agreements, yet no single agreement might preserve the promised choice. Identify who could change the terms if keeping that choice proves impossible. What if an incompatible combination looks acceptable to every group? [Use the approvals it would get](https://fpf.tools/C.32.MWA.PP:4.6.1) to find which choices, observations or assignments would have to change.

To locate a design the organization may miss, try a different allocation of a function or a different interface. Who could have proposed it, compared its consequences on both sides, resolved the disputed choices and obtained agreement while they were open? Look for the first attempt in sketches, requests and draft agreements. If someone tried, trace how far the attempt went. If no proposal reached review, establish whether anyone had a way to raise it. If they did, look for evidence that the cost of exploring it or of recovering from a failed trial deterred them. If you want them to explore it, see whether a cheaper trial or an easier recovery would change that decision. For a proposal examined and rejected, recover the grounds for rejection. A claim that the organization prevented the design needs grounds that the required step could not be performed through another available arrangement. A claim about why an actual design took its form also needs evidence of what happened and consideration of rival explanations ([C.28](https://fpf.tools/C.28:4)).

**Use the inverse Conway maneuver.** Start with an architecture you want to make possible. Derive the decisions you want each group to make on its own and the matters they will have to settle together. Assign related decisions to a group able to explore them together, or give the responsible groups an effective way to reach and revise an agreement. Who can approve a departure from the old agreement? Try each arrangement on a change that crosses the proposed boundary. Can the designers detect the need, compare alternatives, resolve the dependency and carry the result into both parts? Which other designs would become harder to explore? Revisit the arrangement when the system concept changes.

With the proposed groups in place, try designing the product again. From the work each can now see, who would recognise a reason to change the division itself? A sound design might no longer occur to any of them. If they need to develop the problem together, [decide whom to involve before assigning the parts](https://fpf.tools/C.32.CT:4.2).

**What kind of contact does the work require?** While the interface itself is open, give the designers time to explore its alternatives together. When a settled interface lets one group supply what the other needs, try working through that service and agree how either group can reopen the interface. If a skill is missing, arrange temporary help. Trace what the recipient will have to decide and do when the help ends. Check that the specification, access and means will still suffice. To assess independent performance, use comparable prior work without that help, or observe the next such change if the choice of support still depends on it. Compare the effort of repeated coordination with the cost of moving responsibility, the knowledge each group would have to maintain and the risk of losing sight of changes beyond its remit. Preserve the ability to detect and propose changes across a boundary even when routine work can proceed separately.

Take care of the organization as a system in its own right. The system architect proposes a division of the target system and the conditions on its interfaces. The organization architect proposes where teams can act autonomously and how they can work together. The organization designer works out who takes on the work, how the teams get the expertise and tools they share, and how a proposal can reach those able to act on it. One agent may make several of these decisions and several agents may decide together. Check what each can still learn and change at that point. Check who can authorize a trial and who can accept a new interface. Have the system architect explain why an interface matters and check for connections that bypass it. Bring any obstacle back to both architects. A solution that makes one product easy to develop can leave the organization unable to change course. An inverse maneuver changes how the designers are organized or communicate to favour the intended design. Other options include changing the product alone, changing both sides or retaining a useful mismatch. Compare how each affects the system and the capacity to change it. Separate the cost of migration from recurring work. An independent design decision can still require a shared test or release. Conversely, a common means of testing can let each group test when ready. Try the change through design, testing, acceptance and use. At which step must the other group act, wait or reconsider its own design? [Try the question with a different kind of whole](https://fpf.tools/C.32.CONWAY:5.2). For coordinated decisions about product and organization see [OCE.7 §4](https://fpf.tools/OCE.7:4).

**Which other arrangements limit the design?** Production, testing, approval and maintenance can also rule out an architecture. Establish the particular constraint. Ask separately whether the organization of design shaped which alternatives the designers could develop. If only the order of introducing known changes is in question, [find the permitted groupings](https://fpf.tools/C.31.IA:4.2) and [check what the providers can sustain](https://fpf.tools/C.32:4). For the wider architecture question, trace the constraint to its source ([§5.3](https://fpf.tools/C.32.CONWAY:5.3)).

Use an already warranted explanation and candidate directly. Otherwise start with one needed product change or receiving result and the available instructions, change records, test material and participants. For work and provision dependencies, use C.32.MWA.PP:4.1 and :4.4–:4.7 to trace the result backward to its supplying operations and follow their outputs forward to the receiving use.

- **Locate the dependency that limits the intended change.** Follow a representative actual change or explicit proposed change through production, integration, testing, evidence and approval as relevant. At a shared or unavailable contribution, inspect the rule and the input it needs. Try the change while the other part stays as it is. Check separately what would happen if that part were unavailable for the work or the test. Check your prediction against the procedure, available records and, where possible, the provider’s account. A wait may come from a shared resource, a required joint check, incompatible information or a decision right; those conditions lead to different candidates.
- **Find out what makes the work joint.** Trace where a separate attempt could fail. Check what each part depends on in service, what the interface contract stipulates and how the test is run. Check what happened if a separate attempt was made. Identify exactly what the recipient needs, for example a test of both parts together or evidence that each meets its own limits. Distinguish a necessary domain or contractual dependency from the present arrangement used to satisfy it. If the choice turns on the reason, use the applicable rule, an observation or the provider’s explanation to distinguish the possible dependencies. For a permitted trial, weigh what its possible outcomes could change against its full cost and delay. A candidate that satisfies every dependency still in question can be carried forward while the reason for the old arrangement remains open.
- **Construct a change at that relation.** A source-side candidate can provide independent access, qualified verification, information or decision authority where shared provision is the limitation. A transformed-side candidate can change a module boundary or interface so the required joint condition no longer crosses it. A joint candidate changes the interface and the way its production or verification is supplied. A bounded mismatch retains the dependency and states its actual cost and allowable limit. Follow the retained dependency through the recipient’s work and check whether the recipient can still obtain the needed result within all applicable limits. Establish who may accept any remaining loss before committing to it. Develop the forms applicable to the recovered condition, including retaining an adequate arrangement.
- **Follow each changed connection through to the result.** Check that its input is available, its provider can supply it under the relevant capacity, timing and authority conditions, and its output establishes what the receiver needs. Preserve required joint checks or supply justified replacements. Explain the expected gain and any identified new burden or loss. A changed diagram alone does not establish these performance or causal claims.

The first result can be a candidate, a supported reason to retain the arrangement, or a precise open question with an obtainable source ([§5.3](https://fpf.tools/C.32.CONWAY:5.3)). For an influence claimed to hold, establish the predicate and case grounds in :4.2. A proposal can precede that finding.

#### C.32.CONWAY:4.2 - Exact reusable architecture-pair row

```text
ArchitectureInfluenceTransformedArchitectureCorrespondenceRow@Context <: U.Episteme:
  entityOfConcernRef: exactArchitectureInfluenceOrCorrespondenceRelationOccurrenceRef
  entityOfConcernKindRef: exactArchitectureInfluenceOrCorrespondenceRelationKindRef
  relationFunctionClaimRef: the defining or constraining ClaimGraph for this exact influence or correspondence predicate
  influenceSourceArchitectureRelationRef: one exact obtaining C.30 ArchitectureRelation
  influenceSourceHolonRef: the exact architectureBearingHolonRef participant of influenceSourceArchitectureRelationRef
  influenceSourceSelectedStructureRef: the exact selectedArchitectureStructureRef participant of influenceSourceArchitectureRelationRef
  influenceSourceArchitectureClaimRef?: exact C.30 ArchitectureClaimRef when the current use also needs claim content about that same holon, relation, or structure
  transformedArchitectureRelationRef: one exact obtaining C.30 ArchitectureRelation
  transformedHolonRef: the exact architectureBearingHolonRef participant of transformedArchitectureRelationRef
  transformedSelectedStructureRef: the exact selectedArchitectureStructureRef participant of transformedArchitectureRelationRef
  transformedArchitectureClaimRef?: exact C.30 ArchitectureClaimRef when the current use also needs claim content about that same holon, relation, or structure
  changedReferentRef: exact independently identified referent of the current change
  actualTransformationRef?: U.EntityRef constrained to U.Transformation, only when A.3.4 independently admits the bounded change of changedReferentRef
  performerRows[]?:
    actingSystemRef: U.EntityRef constrained to U.System; for performance, this is the exact performer recovered through performerA13CoreBasisRef
    performerA13CoreBasisRef?: required with workOccurrenceRef; cites the exact local kind and criterion, classification, same obtaining assignment, scope, working situation, window, and adequate core evidence
    workOccurrenceRef?: U.EntityRef constrained to U.Work, independently admitted by A.15.1 when performance is claimed
    actingSystemRoleAssignmentRef?: U.RelationRef constrained to U.SystemRoleAssignment, include when an obtaining assignment is separately represented and require the same A.13 assignment when attribution is represented
    performedUnderAssignmentRelationRef?: U.RelationRef governed by F.6, include only when this row represents precise assignment-bound attribution; omit otherwise; missing or failed F.6 attribution alone leaves workOccurrenceRef intact while the referenced Work's independent A.13/A.15.1 grounds hold
    actorSideOrWorkToChangeRelationRefs[]: U.RelationRef
  additionalInfluenceSourceRows[]?:
    influenceSourceRef:
    influenceSourceKindRef:
    exactInfluenceRelationRef: U.RelationRef
    influencePatternLocator:
  affectedArchitectureCharacteristicRefs[]: current C.32.ACS criteria-row refs; exact C.25 Q-Bundle slot refs when composite
  evolutionWindowRef:
  correspondenceUse:
  expectedArchitectureGain:
  knownArchitectureLoss:
  receivingUsePatternLocator:
  sourceReturnCondition:
  networkCrossFlowRelationRowRef?: E.18.NET NetworkCrossFlowRelationRowRef
```

The row is a `U.Episteme` about one already obtaining direct influence or correspondence relation whose exact participants include the two obtaining C.30 architecture-relation occurrences required by this use. Because those occurrences fill participant positions of another relation, each is individuated under A.6.REL for this receiving use. The row neither creates the influence occurrence nor mints a universal Conway relation. Each C.30 occurrence keeps its exact holon and selected-`U.Structure` participants; the influence occurrence keeps its identity under its direct relation pattern and A.6.REL. This row only describes them for the current correspondence use. `entityOfConcernRef`, its kind, its governor, both C.30 occurrences and their participant pairs, and the changed referent are required. A useful hypothesis or a modal claim about either side can remain in the account of the search or, for work on a change, in the synthesis frame. Assert the row only after the admitted influence relation kind's direct predicate is applicable and current facts satisfy it. A false predicate rules out that occurrence. For unresolved facts identify what remains open. If the kind or predicate is absent, return `missing-governor`. None of these branches permits inferring a relation from two architecture claims, structures, diagrams, or names.

#### C.32.CONWAY:4.3 - Qualified network reading

The same exact pair row may appear in `architectureCorrespondenceRowRefs[]` of several `TransformationFlowStructureNetworkRecord@Context` values while its pair, relation occurrence, evolution window, correspondence use, and claim scope remain current. Each citation contributes only one qualified architecture reading. The row's optional singular `networkCrossFlowRelationRowRef`, when present, qualifies only the exact current record edition named by that locator; it does not qualify the row's citations from other records. No citation makes the pair row the network, adds a member, or satisfies the network's exact cross-flow-relation discriminator.

Set `networkCrossFlowRelationRowRef` only when the pair row's exact influence occurrence and architecture-relation participants are independently grounded in member-flow positions and the locator's `transformationFlowStructureNetworkRecordRef` names the same exact current record whose `architectureCorrespondenceRowRefs[]` citation this mapping is intended to qualify. Resolve that record first, then require exactly one `crossFlowRelationRow` to match the occurrence and complete ordered endpoint-binding identity. That row must preserve the same kind, governor, participant order, endpoints, and bindings as this correspondence row. Zero or several matches, a different record, or a stale record edition leaves the locator unresolved. Do not reuse one locator to qualify another record's citation. A record citation alone infers none of those facts.

Acting-system identity, system-role assignment, F.6 attribution, Work, actual transformation, actor-side or Work-to-change relation, influence relation, and network cross-flow relation remain separately governed even when one case cites all of them.


#### C.32.CONWAY:4.4 - Candidate moves and repair rows

Begin with the action and what it affects. Name the acting system and its Work when the claim concerns actual performance. In a separate sentence identify the source of the proposed influence, the affected candidate and the relation. Keep a hypothesis distinct from an established influence. A term such as `creator`, `creation`, `producer`, `transformer architecture` or `uses` may help locate the question. Establish its meaning for that use.

Choose only pressures that change the candidate or protect against a concrete loss. Every `affectedArchitectureCharacteristicRefs[]` value in an exact pair row or comparison-ready candidate must resolve to a current `C.32.ACS` criteria row; when the pressure is one slot of a composite quality family, also resolve the declared `C.25` Q-Bundle and that exact slot. If those governed objects do not yet exist, put plain heads such as independent change, substitutability, evidence reuse, latency, coupling or cohesion, coordination load, and source-return cost only in the local frame's `provisionalArchitectureCharacteristicHeads[]`; never place them in `affectedArchitectureCharacteristicRefs[]`. These heads are discovery cues, not a universal catalogue and not criteria refs. Use `C.32.ACS` or `C.25` before making a stronger comparison, selection, or decision claim.

| Correspondence repair row | Use | Minimum repair against overread |
|---|---|---|
| `changedReferentRecovery` | An account of a proposed or actual change names a team, line, tool, method, or organization but not what changes. | Identify the exact continuing changed referent; when actual change is asserted, identify its A.3.4 `U.Transformation`; keep actor-side and Work-to-change relations separately governed. |
| `performerRecovery` | A source is said to build, design, repair, or operate. | Recover each exact performer through A.13 and let A.15.1 independently admit the dated `U.Work`; when precise assignment-bound attribution is consumed, separately represent the same obtaining A.13 assignment and its declared A.2.1 species, test F.6 `performedUnderAssignment`, and check holder equality. Add direct actor-side or Work-to-change relations separately; use A.15.1 `CC-A15.1-17` when several systems perform. |
| `influenceSourceRecovery` | An architecture or structure is said to shape a candidate. | Name its exact kind and direct influence relation; otherwise keep it as a candidate cue. |
| `architecturePairRecovery` | Two architectures are compared or linked. | Apply the direct relation pattern. With no kind/predicate, return `missing-governor`; with unresolved facts, keep the pair synthesis-local and name the missing grounding; with a false predicate, assert no occurrence; with a satisfied predicate, name the exact obtaining occurrence and pair. |
| `inverseConwayRetargeting` | The proposed architecture calls for design decisions the present organization cannot readily work out. | Change how design work is divided or how designers communicate. Identify the alternatives this opens, the cost of migration, the continuing burden and when to stop. For a change to provision alone, name the constraint it removes. |
| `transformedArchitectureRetargeting` | The source-side arrangement is fixed or too expensive to change in the current window. | Trace the proposed design to the contribution it needs from that source. Try changing the design so the contribution is available or no longer needed. Check the effect on the intended use and record any loss or exception. |
| `jointCorrespondenceSynthesis` | Neither side alone can carry the architecture characteristic. | Try changing both the source of the constraint and the architecture it affects. Check that the new combination still supports the intended use and satisfies the applicable rules and agreements. For example, revise the product interface and how the plant qualifies it. Trace which connections would still work, which would disappear, who would have to coordinate the change and what work that would take. |
| `boundedCorrespondenceMismatch` | A mismatch is tolerable for now. | State exception cost, bounded-use limit, source-return condition, and reopen trigger. |

**Stop condition.** For a question about the search, stop when you can explain which alternatives the organization made easier or harder to pursue, or identify the evidence still needed to tell competing explanations apart. For a change, a first account may finish with the changed referent, typed source, relevant known or unknown structures, provisional pressure or grounded characteristics, applicable candidate forms and next useful action. Every asserted acting, performance or influence fact needs its basis. Before relying on a candidate comparison, explain which sides change or remain fixed, the expected gain and its grounds, known loss, relevant window and conditions of use. Add a source return where omitted detail can change that use. An exact pair row additionally requires the obtaining architecture sides and satisfied influence predicate in :4.2. Keep missing governor, unresolved grounding or information sufficiency, and a false predicate distinct in provisional correspondence material.

**Lowering condition.** Withhold an exact pair claim for a current use when its influence occurrence, either architecture occurrence or participant pair, changed referent or applicable window is missing or no longer supports that use. Keep supported historical claims within their conditions and retain useful provisional pressure. Reconsider a candidate when a proposed change, mismatch or known loss no longer fits the intended window; revise its conditions or retire it according to that result. Use A.3.4 or E.18 for a missing actual change or flow relation, A.12/A.2.1/A.15.1/F.6 for the particular acting, assignment, Work or attribution question, and C.29 for an unresolved mathematical representation choice, transfer or reliance question.

