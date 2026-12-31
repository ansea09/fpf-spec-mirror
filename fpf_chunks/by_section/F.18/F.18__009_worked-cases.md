---
chunk_kind: "child"
pattern_id: "F.18"
pattern_title: "Local-First Unification Naming Protocol"
section_id: "F.18:7"
section_title: "Worked Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/F.18/F.18__009_worked-cases.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "F.18 — Local-First Unification Naming Protocol"
  - "F.18:7 — Worked Cases"
line_start: 153840
line_end: 154030
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.6.RSIR"
  - "B.3"
  - "C.2.1"
  - "E.10"
  - "E.10.ARCH"
  - "E.24.PUB"
  - "F.0.1"
  - "F.1"
  - "F.13"
  - "F.14"
  - "F.15"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.8"
  - "F.9"
  - "G.10"
  - "G.2"
  - "G.6"
keywords:
---

### F.18:7 - Worked Cases

**What must the reader do?** In a pump, **the bushing is part of the shaft support** identifies systems at different scales. **Reaming the bore is a submethod of making this bushing** identifies two scales within the chosen method. In the machining shop **the machine tool reams the bore in the blank** identifies a system doing work and the material it changes. In assembly **the fitter installed the bushing in the support** identifies an occurrence of work. **The bushing is now part of the support** gives a consequence of successful installation. A shop note that the bushing *goes into* the support could specify insertion, physical fit or membership in the finished assembly. For an instruction say *fit the bushing into the support*. For a report say *the fitter installed it*, *it fits the bore* or *it forms part of the support*, according to the claim. If only the drawing changed, its revision might correct an as-built view or propose a new arrangement. Its status matters for a claim about an approved design. Establishing installation takes evidence about the pump. E.18 follows the actual transformation and use. E.10.ARCH and A.22 distinguish the organization of the equipment, its planned arrangement and what a view depicts.

**What does a finding about a part establish?** Calling one system a subsystem of another lets a reviewer ask how a finding about the part bears on a claim about the whole. Here a design engineer chooses a measurement. “This pump, as a subsystem of our station, met its pressure criterion on the bench. Can I accept the station’s specified outlet flow? Bench pressure alone gives no installed flow even with a direct path. Find the delivery point and trace the installed path. For each operating mode the specification covers, find out how much of the discharge can reach the outlet. The drawing shows a bypass. I check whether it is installed and can return flow in that mode. I can measure delivery at the station outlet or calculate it from the flow balance, accounting for the actual discharge, returns, other flows and changes in storage. To combine readings I need to establish that they apply together. I check the settings and times of the runs, then compare delivery with the specified flow for that mode ([C.45 §5.2](https://fpf.tools/C.45:5.2)).” The subsystem relation directs attention to the installation. The bypass supplies a local reason to change where the engineer measures. If an operator needs only a gauge reading, the engineer can ask for it in the usual shop language. When teaching how to assign the type, the same utterance makes both the general role and the particular pump audible. Use the number of levels the decision calls for (B.5.MR:4.3).

**An example of testing two metaphors.** “Go up a level” might prompt an engineer to find a larger system or to leave more design choices open. To find a containing system, follow the motor’s connections and check which assembly incorporates it under the installation rules (A.1 §4.2.1). *Systems at different scales* suggests looking for a larger whole. A larger motor beside this one is a useful check on that image. Size alone cannot establish membership. To compare *levels of model abstraction* for the same motor, ask which designs each specification permits. Check that a design can meet the revised specification and that any design meeting it still meets the original. Try to obtain a design the original allowed and the revision excludes. If the question concerns just one performance figure, check whether any remaining design could still give the same figure. To show strict refinement for that question, identify a value no remaining design can attain. To leave more choices open, go the other way in this comparison, from the revised model to the original (B.5.MR). The engineer can refine the model while continuing to consider the very same system.

**An example of choosing what to follow.** Suppose an engineer wants to replace a supplier without interrupting work. The supplier's name may suggest looking for another firm in the same trade. Follow the result that the receiving system actually uses. For example, a laboratory issues a calibration report for a survey instrument. The survey team uses a correction from that report to calculate distances. Following the **performers** identifies the laboratory as the producer of the report and the team as its user. Following the **methods** identifies the correction obtained by the calibration method as an input to the distance calculation. A new laboratory may supply a pass certificate alone. The survey team can now ask a prospective supplier for the correction it needs for this instrument. Either view can be the easier starting point. The result produced and used in the two activities lets the engineer move between them (E.18.NET:4.7).

Now suppose both laboratories supply a pass certificate that the equipment desk accepts. Only the first also supplies the applicable correction. Either service can meet the desk's requirement. Only the first meets the survey team's. Matching a single label on each side would give both offers the desk’s label and leave no way to distinguish them for the survey team (§4.3.2). What else could supply the correction? If the team can derive it from the readings, ask which laboratory can supply those readings and whether the team can complete and check the calculation in time. That proposal moves part of the work to the team. Test it as a new arrangement.

#### F.18:7.1 - System-Role Kind, Assignment, Capability, Method, and Work

A shipyard team wants one reusable name for the local system-role kind used in shipbuilding Work. It first separates the values that the source word *shipbuilder* could hide. Suppose the yard classifies a crew by its ability to assemble the specified hull. A certificate is one way to establish that ability. A successful trial under the required conditions also suffices.

Recovered values:

- `ShipbuilderSystemRole`, one local C.3 kind whose admitted-system candidates count when they satisfy the yard’s hull assembly criterion; the member/non-member probes and continuity rule expose the boundary, while the ShipyardProduction source only locates the definition;
- one direct assignment occurrence under A.2.1 whose admitted holder system and assigned `ShipbuilderSystemRole` kind are explicit, while any work area, schedule, interpretation, or reference scheme remains separate unless that direct species needs it for occurrence identity;
- `ShipbuildingCapability` with envelope and measures under the capability pattern;
- `ShipbuildingMethod` or a method family under A.3.1; if a separately identified `ShipbuildingMethodDescription : U.MethodDescription` episteme is current, name it separately under A.3.2 only when its exact `EntityOfConcern` is that Method;
- `HullAssemblyWork` under the Work patterns.

Here `HullAssemblyWork` is a work-family label or a label in a plan or assignment episteme. A designator such as `HullAssemblyWork-42@2026-07-15T09:10–11:35` names performed Work when the System credited with assembly at the stated scale has its A.13 core and A.15.1 independently admits the occurrence from the Method actually used, temporal extent, containing System, affected hull referent, material bindings, resource-use facts, and any current continuity policy. The established assembly Work of a crew may be named even when authorship of one weld remains open.

If the naming record also expressly represents which assignment covered that Work, identify the relevant performer's contribution and its obtaining A.13 assignment, and add that F.6 link. Missing or failed attribution alone leaves independently admitted Work and its name intact, subject to the premise recheck in section 5.3.

A changed hull state, measurement result, evaluation verdict, delivery occurrence, or acceptance verdict remains a separately defined and separately named value.

The local card is:

```text
NameCard:
  NameCardId: NameCard.ShipbuilderSystemRole.ShipyardProduction.2026
  GovernedValueRef: ShipbuilderSystemRole
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.2 with C.3
  ReferenceScheme: Shipyard-Production-Scheme
  ClaimContent: NameCard.ShipbuilderSystemRole.ShipyardProduction.2026.ClaimGraph
  LocalSenseRef: local expression `shipbuilder (system role)`; sense claim: the C.3 kind whose admitted-system candidates satisfy the yard’s hull assembly criterion. Boundary probes and the continuity rule concern the kind; ShipyardProduction provenance locates this settlement but does not identify the kind
  LocalSenseBasisRelationRef: absent; no independent local-sense basis relation is current
  TechLabel: ShipbuilderSystemRole
  PlainLabel: shipbuilder (system role)
  CandidateSet: ShipbuilderSystemRole; ShipbuilderRole; ShipbuilderSystemRoleKind; ShipbuildingCapability; HullAssemblyWorker; CertifiedShipbuilder
  CandidateCoverage: system-role-kind head; ambiguous role head; redundant kind suffix; capability head; holder-or-work head; certification-or-status head
  RejectedCandidates: ShipbuilderRole; ShipbuilderSystemRoleKind; ShipbuildingCapability; HullAssemblyWorker; CertifiedShipbuilder
  SelectionRationale: the selected label designates the already recovered local kind without claiming admission, assignment, capability, performed Work, or certification
  BridgeRefs: absent; this local settlement makes no semantic-correspondence claim
  PublicRowStatus: localOnly
  UnifiedTermRowRef: absent
  LineageEntries: `ShipbuilderRole` is retained only as predecessor wording; source word `shipbuilder` remains ordinary where no stable kind reference is needed
  RefreshCondition: reopen if the local kind identity changes or repeated readers restrict candidates to humans or machines without a local membership condition, or infer admission, assignment, agency, capability, or Work from the name
```

The candidate comparison meets the section 4.3 stopping condition: each live head family is represented, and the recovered Method and Work objects are not synonyms for the local kind. If public or cross-context reuse becomes current, apply section 4.4; until it passes, keep this card local.

#### F.18:7.1a - Reviewer in a Journal Context

`ReviewerSystemRole` designates the local kind whose admitted-system candidates count when they can supply the substantive review judgment required under the current JournalReview conditions. Check evidence of ability and fit for this submission and phase under the journal’s criterion (A.2 §5.1). The candidate range, operative condition, member/non-member probes, and continuity rule recover the kind; JournalReview-2026 provenance only locates the definition. A review assignment, responsibility, authority, capability, permission, and performed review Work remain separate claims.

```text
NameCard:
  NameCardId: NameCard.ReviewerSystemRole.JournalReview.2026
  GovernedValueRef: ReviewerSystemRole
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.2 with C.3
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NameCard.ReviewerSystemRole.JournalReview.2026.ClaimGraph
  LocalSenseRef: local expression `reviewer (system role)`; sense claim: the C.3 kind whose admitted-system candidates satisfy the current substantive-review condition. Boundary probes and the continuity rule concern the kind; JournalReview-2026 provenance locates this settlement but does not identify the kind
  TechLabel: ReviewerSystemRole
  PlainLabel: reviewer (system role)
  CandidateSet: ReviewerSystemRole; ReviewerRole; ReviewerSystemRoleKind; ReviewerSystemWorkRole; reviewer
  RejectedCandidates: ReviewerRole; ReviewerSystemRoleKind; ReviewerSystemWorkRole
  SelectionRationale: `SystemRole` exposes the system-classification reading; `Kind` is already stated by `U.Kind`, while `Work` would add a false occurrence claim
  BridgeRefs: absent
  PublicRowStatus: localOnly
  UnifiedTermRowRef: absent
  LineageEntries: `ReviewerRole` is predecessor wording only; ordinary `reviewer` remains available when no stable technical reference is needed
  RefreshCondition: reopen on a changed local kind, a recurring human-only or machine-only reading unsupported by the criterion, or an inference of admission, assignment, agency, capability, participation, or Work from the name
```

This local reader can use the card directly. Try §4.4 if a later citation needs a durable route back to this decision.

#### F.18:7.2 - Engineer-Roboticist and Musician

A lab says: “Vasya is an engineer, does robot engineering, is therefore an engineer-roboticist. These are musical robots, and Vasya is also a musician, performs music, and teaches robots music.” What name does a colleague need to reuse? For a category of engineers, find out what counts as robotics engineering in this lab and whether another performer meeting those conditions would qualify. To tell someone how the robots are taught, look for the teaching method. Vasya could change that method while continuing to qualify as the lab's robotics engineer. His playing music can matter to a third question. The facts needed for these uses are different.

Recovered values:

- Vasya as an admitted system; `MusicalRobotLab_2026` is the lab and Work locus in its direct relations, not a generic assignment participant;
- `RoboticsEngineerSystemRole`, one local system-role kind whose admitted-system candidates count when they satisfy the current robotics-engineering condition. Boundary probes and the continuity rule concern the kind; MusicalRobotLab provenance locates the definition but does not identify the kind;
- robotics as the qualification that distinguishes this local engineering kind, with any non-monotonic restriction retained as a separate A.2.7 relation;
- `MusicianSystemRole` as another exact local kind when its own music-performance condition and boundary matter separately;
- any current engineering or musician assignments as occurrences of their declared A.2.1 species;
- robot-engineering Method or Work, music-performance Work, and robot-music-teaching Method or Work under their direct patterns;
- an optional representation only if the project uses it to describe the selected system-role-kind relation structure.

If the exact robotics-qualified local kind has been admitted, its local naming settlement is:

```text
NameCard:
  NameCardId: NameCard.RoboticsEngineerSystemRole.MusicalRobotLab.2026
  GovernedValueRef: RoboticsEngineerSystemRole
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.2 with C.3 and A.2.7 for the separately current qualification relation
  ReferenceScheme: MusicalRobotLab-Scheme
  ClaimContent: NameCard.RoboticsEngineerSystemRole.MusicalRobotLab.2026.ClaimGraph
  LocalSenseRef: local expression `engineer-roboticist`; sense claim: the C.3 kind whose admitted-system candidates satisfy the current robotics-engineering condition. Boundary probes and the continuity rule concern the kind; MusicalRobotLab provenance locates this settlement but does not identify the kind
  LocalSenseBasisRelationRef: absent; no separate source-bearing basis relation is current for this use
  TechLabel: RoboticsEngineerSystemRole
  PlainLabel: engineer-roboticist (system role)
  CandidateSet: RoboticsEngineerSystemRole; RoboticsEngineerRole; engineer-roboticist (system role); robotics engineer; engineer and roboticist; RobotEngineeringMethod; engineer-roboticist-musician
  CandidateCoverage: system-role-kind head; ambiguous role head; two ordinary expressions; method neighbour; compressed multi-kind neighbour
  RejectedCandidates: RoboticsEngineerRole; engineer and roboticist; engineer-roboticist-musician; RobotEngineeringMethod
  SelectionRationale: the Tech label exposes one local system-role kind; the Plain label retains the laboratory expression and adds the head needed for a local system-role kind (E.10 §6.2.2); musician classification or assignment, Method, and Work remain separate
  BridgeRefs: absent; the card makes no semantic-correspondence claim
  PublicRowStatus: localOnly
  UnifiedTermRowRef: absent
  LineageEntries: `RoboticsEngineerRole` is predecessor wording only; ordinary `robotics engineer` remains available in local prose when no stable technical reference is needed
  RefreshCondition: reopen if the local kind or A.2.7 qualification changes, or readers merge musician classification or assignment, Method, or Work into this name
```

If no durable qualified kind is admitted, keep *engineer-roboticist* as local ordinary wording rather than filling the card. Ordinary project communication may say “Vasya is our engineer-roboticist and musician” when the separate claims about his engineering and musicianship remain recoverable; any assignment is another claim.

Name a current Method, MethodDescription, or performed Work through A.3.1, A.3.2, or A.15.1. If public reuse becomes current, apply section 4.4; do not infer an F.17 row from this local card.

#### F.18:7.2a - Method Relation Structure and Method Algebra Name

A lab instructs its operators to “use the robot-engineering method algebra”. The instruction continues, “Choose scouting, then calibration, then training. Fall back to teleoperation if training fails.” An operator asking what to do on a training failure already knows the prescribed fallback. To act, check whether teleoperation is available and can still achieve the required result. A terminology editor asks what must keep the same name if the lab revises those instructions. Keep the list of methods fixed and change the fallback to apply on a calibration failure. The individual methods can keep their names while the arrangement changes. This identifies the relation structure as a candidate for its own name if a reader needs to cite that arrangement. After the change, can the operator still use the camera if calibration fails? Check which inputs the fallback needs and which survive the failure. A fallback shown on a diagram may require information the operator cannot get in time. Keep the diagram fixed and delay the failure signal. Does the prescription still work? To design a fallback, work back from the required result to the contribution a failure could interrupt. What must the robot still do without help? What must the operator do? For each contribution that may be reassigned, find out who or what can supply it, with which inputs and authority. For each proposal, allow for any preparation needed before the failure is known. Work back from when the result is needed. Find an opportunity to decide that leaves time to switch, finish the work and make any checks due by then. Compare what the operator could notice before deciding in each case, including a successful run. Can the operator tell when to switch or follow a permitted course that works throughout the cases still possible (C.45 §§4.1–4.2)?

Recovered values:

- one or more robot-engineering methods or method families under `A.3.1`;
- a method-family registry or selector outcome under `G.5` when the family registry or selector result is current;
- `MethodRelationStructure` for the named `MusicalRobotLab_2026` use when the current claim concerns serial composition, guarded fallback, or family selection among exact methods;
- a C.2.1 description episteme whose EntityOfConcern is that selected MethodRelationStructure; it is not thereby a U.MethodDescription;
- a `C.29` mathematical-lens use when the algebra represents how the methods combine or under what conditions the operator can switch. Compare the sequences, timing and choices it permits with the lab’s rule. What did the representation preserve or lose? For a switch, group the possible runs by what the operator can tell when they must decide. Does the algebra let the operator rely on a difference they cannot observe in time (C.29 §4.1.2)? A diagram showing a route to teleoperation may omit when the operator learns of failure;
- work plan or dated work only when a concrete plan or occurrence is current.

F.18 settlement: `RobotEngineeringMethod` names a Method or method family only when that is the governed value. `RobotEngineeringMethodRelationStructure` may name the selected method relation structure when durable naming is needed.

`RobotEngineeringMethodAlgebra` names the lens only when the algebraic representation itself is the governed value. Do not use a system-role-kind label such as `RoboticsEngineerSystemRole` to name the method relation structure, and do not use *method algebra* to hide a WorkPlan or performed Work.

#### F.18:7.3 - Evidence-Like Source Phrase

A review table contains the phrase "model card evidence role". What does the reviewer need to name? If the question is whether a reported test supports a performance claim, locate the test in the card, identify which model and conditions the claim concerns, and check what that result warrants. A card for a different model could use the same words. A test can support, refute or constrain a claim. To establish actual use, trace the reviewer’s inference or action back to this test result. For instance, check which value entered a comparison you observed or one described in the review notes or the reviewer’s account. A test listed on the card may never have reached the reviewer. Assess the grounds for relying on it separately.

Distinguish the following possible participants and relations:

- a model-card episteme;
- an evidence-use relation to a target claim;
- possible source-currentness and assurance-use relations;
- no system-role kind, assignment, or acting system merely because the episteme is used as evidence.

F.18 settlement: mint no system-role-kind or assignment name. Recover the exact evidence-use relation under A.2.4 or another direct subject rule, including its participants and obtaining condition. A.10 supplies only its descriptive evidence-provenance account and bounded-reliance disposition.

If durable naming is needed, compare names for that independently recovered relation; `ModelCardEvidenceUse` can be a candidate, not a relation created by the phrase or card. Then apply §4.4 only when a public row is needed; otherwise retain the local settlement.

#### F.18:7.4 - Interface-Like Source Phrase

A software team says "the payment interface owns customer identity".

Recovered candidates:

- module interface under `A.6.M`;
- API description or protocol under `A.6.C`;
- signature or SlotSpecs under `A.6.0` and `A.6.5`;
- claim-bearing interface description under `C.2.1`;
- multi-view publication face or form under `E.17`;
- publication availability, exact expression, reusable form conformance, form-mediated expression, or carrier bearing under `E.24.PUB`;
- a system-role assignment under A.2.1 only when an occurrence belongs to a declared species, has an admitted System as holder, and has the local kind as assigned-kind value; any responsibility or authority relation remains separate.

Do not mint `PaymentInterfaceRole` from the ambiguous phrase. If the speakers mean that the API specifies a customer identifier, name that field through its declaration. If they mean responsibility for the identity data, identify who holds that responsibility and under which rule. Ask which claim they mean if the phrase leaves it open. Apply F.18 when the recovered value needs a durable name.

#### F.18:7.5 - Cross-Context Name

Two teams use `component`, `module` and `unit`. Find what readers in each practice must identify. Trace each word to a description, instruction or example of its use. Look for the part in the assembly rules, check deployment dependencies to see what can be deployed independently, and find who answers for the work in the allocation of responsibilities. The same word can lead to different objects. Suppose the teams’ descriptions and operating rules establish the following local uses:

- structural component under architecture and part-whole patterns;
- deployable module under module-interface patterns;
- management unit under organizational patterns.

F.18 settlement: first keep the three recovered values and their local labels separate. If only local speech is needed, stop there; do not name a claim merely because one team wants to explain the difference.

If a public term use relies on direct correspondence between different `<ReferenceScheme, LocalSenseClaim>` projections, identify the exact source and receiving F.17 cells and test the F.9 Bridge predicate between them. The same scheme with different `LocalSenseClaim` values qualifies; a different scheme only opens the question and never establishes the relation.

When the Bridge obtains, state in ordinary C.2.1 wording whether it is suitable for this naming use, naming the direction, label-correspondence rule, tolerated loss, and polarity, and establish the current A.10 or B.3 reliance required by section 4.4.1. The Bridge does not choose the Tech label, the claim does not identify the governed value, and neither authorizes or performs publication.

For this cross-projection use, apply F.17 as specified in section 4.4 only after the Bridge, the use claim and the required reliance are current. If that public-row use lacks a required input, keep the name and card local and mark the row pending. A team that wants to publish its own term without claiming correspondence can use §4.4 directly. If only local speech is needed, keep the local wording.

