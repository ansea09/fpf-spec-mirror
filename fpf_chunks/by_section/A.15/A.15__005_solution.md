---
chunk_kind: "child"
pattern_id: "A.15"
pattern_title: "System-Role–Method–Work Alignment"
section_id: "A.15:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15/A.15__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.15 — System-Role–Method–Work Alignment"
  - "A.15:4 — Solution"
line_start: 34337
line_end: 34470
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.3"
  - "A.15.4"
  - "A.15.5"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.5"
  - "A.2.7"
  - "A.20"
  - "A.21"
  - "A.3"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.3.4"
  - "A.6"
  - "A.6.5"
  - "A.7"
  - "B.3"
  - "C.28"
  - "C.29"
  - "C.3"
  - "C.32.P2S"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.ROLE"
  - "E.17.EFP"
  - "E.18.1"
  - "F.6"
  - "U.SystemRoleAssignment"
keywords:
  - "A.13 core"
  - "Method"
  - "MethodDescription"
  - "WorkPlan"
  - "conditional agency profile"
  - "dated Work"
  - "independent A.15.1 Work admission"
  - "performedUnderAssignment"
  - "readiness"
  - "result boundary"
  - "same obtaining assignment"
  - "separate later F.6 attribution"
  - "system-role kind"
---

### A.15:4 - Solution

Begin with the receiving question. To coordinate future work, identify who would use the result, what it would let them do, when and with what means. Check what, if anything, has already been promised. Compare what the recipient will have with what they need at each point. At the first shortfall, trace the missing contribution to an operation that supplies it. If none is known, try constructing one from the change, finding or continuing service required (A.3.1 §4.1). Repeat for its inputs. Work forward again from what is available to check whether the proposed work can start and finish. Keep any operation separately promised, even when its output is already available. Choose the Method and the capable performer or performer condition for each necessary contribution. Establish that each handoff supplies what the next performer needs in time and that the contributions can coexist under any shared constraint. Make the planning choices entrusted to you and state what a later decision maker can still choose. A plan may be proposed before an appointment is made. An existing appointment, authority to commit and the feasibility of the arrangement each have their own grounds.

If a forecast could change the plan, [who can revise it while the choice is still open](https://fpf.tools/C.43:4.1.1)? Get the forecast to them in time. Where the same performer is required, [check coverage at the required times](https://fpf.tools/A.2.5:4.5). Two operations can require the same performer and leave the interval between them free. For continuous service check the whole interval and whether a handover is permitted.

For a question about past work, recover the actual performer, occurrence, Method and any attribution needed from the performance history. In either use, keep system-role kind, assignment, Method, MethodDescription, capability, WorkPlan, Work and records distinct.

**Who did the work, and how did they use the means available?** Start with the particular change or choice to be explained. Which operation could have depended on a particular property, action or result of the proposed means? How, if at all, did the performer use it? Trace how that contribution connected the operation to its object. For a proposed use, show how to make the connection. For an actual use, establish that it held. A facility can be available without a call, a call can go unanswered and an answer can go unused. Even an unsuccessful attempt can involve actual use.

If the means also performed Work, identify its own operation and Method. Establish the System, its qualification for the local role and the assignment that actually held (A.13). Establish the dated Work separately (A.15.1). Use F.6 for a claim about which assignment covered a particular contribution. The same system can perform one operation and serve as a means in another. For the second claim it can suffice to trace the contribution into the other operation. Ordinary use of a hand tool requires no claim of agency for the tool.

**How did the work fit together?** For several performers of one Work occurrence, connect each contribution to that joint performance (A.15.1). For a separately identifiable part of a larger undertaking, establish each occurrence at the scale claimed and show how performing that operation did part of the larger job (B.1.5.EW). A performer can also draw on a result of outside work. For example, surveyors may have produced a map last year or made it as part of this year's route survey. Using the map to select a route establishes neither account of its production.

**Who chose what was done?** Work back from execution to each point at which a participant could retain, reject or change the proposed action. What alternatives were available to that participant then? Trace the selection forward through any later veto or substitution. Credit each decision at the point where it took effect. If several routes produce the same final record, seek the request and response before those routes converge.

For example, a reviewer may stop a release on receiving a warning from a test of the new revision. If the same warning arrived after the decision, that delivery could not have informed it. The reviewer might have acted on the absence of an expected message (C.27.RTA §4.3) or relied on the same words in an earlier report without a new test (A.15.9). To tell whether the service chose the test or merely ran it, compare what the caller asked for with the alternatives left to the service. Check what actually took effect. Check what the service received and how it chose any substitute. It may apply a fixed default to an unreadable request, as in the next example.

**What could a substitute have supplied?** Recover what one substitution can replace. For an indivisible replacement compare the whole output immediately after that operation with the possible outputs of each route. One incompatible part excludes a route for the entire unit. Agreement leaves every route capable of giving that output in contention until other evidence excludes it. If only a later result is known, work back through the allowed intervening changes before making the comparison.

Suppose a service replaces an unreadable test request with the pair A and B. Read or reconstruct the complete list at the service output. If you find A and C there, you can rule out this replacement even for A. Further downstream someone could have changed B to C. The pair A and B alone need not identify the source. The caller might have sent a valid request for both tests or proposed both in a format the service rejected.

**How many actions could have come from substitutions?** Specify which actions count. Trace each to the request that supplied it, allowing for changes after substitution. Suppose each action counted has one such origin and a replacement supplies the entire contribution of the request it replaces. In each history consistent with the evidence, count it once under that request. Count the credits per request eligible for full substitution, including zeroes. Sort the counts in decreasing order. If the service substituted exactly `k` requests, the number `h` of credits through substitution satisfies

`sum of the last k counts ≤ h ≤ sum of the first k counts`.

Exchanging a smaller count for a larger one increases the sum. For an upper limit on `k`, sum the largest counts up to that limit or the end of the list. If the allocation is uncertain, use bounds covering every compatible allocation and value of `k`. A bound is tight only if some compatible history attains it. For partial substitution count replacements by entry. Trace other routes before attributing a choice to one performer.

Trace use even when the outcome hides it. Availability may have influenced the decision to undertake the work. To establish use in performance, trace the contribution of the means to the operation actually performed. What force, material, information, authority or other support did that operation draw on? Check where it entered, even if the final result would have been the same without it. A controller may process a reading within its dead band and leave the command unchanged. Disconnecting the input could yield the same command. Did the reading enter the active control rule? In a network of transformations take the established contribution into both views in E.18.NET §4.7.

**Can we leave the means out of the account?** For past work, establish that at least one history fits the evidence. Does any such history refute the statement? To rely on a guarantee about the method, [establish how the work stays within its conditions](https://fpf.tools/A.6.4:4.3). When designing work to guarantee a result, can the performer choose and execute one action in time that works across all the cases still indistinguishable at this decision? For the next decision, regroup all possible histories by what that decision maker can tell apart in time. An earlier distinction may be lost on handover. The choices at earlier steps must work together so that each new group admits a common response with the remaining time and means. Carry this test through to the promised result. A different successful plan for every hidden case may leave the performer unable to select one. Where the commitment allows risk, apply the agreed criterion for that risk (C.39.SA, C.43 §§4.2–4.4). Sometimes the recipient can act without knowing who did what. For example, the finished slope can meet a surveyor's acceptance criterion under both manual and automatic excavation. The same measurements cannot establish that the automatic controller passed its trial.

**When designing or replacing the means**, start with what the next performer must still be able to do. Which operations will the means perform, which choices will its maker have made already, and which remain for the user? Trace how the needed force, information or authority can reach the operation in time. If a choice depends on a distinction the means no longer supplies, can the performer obtain it elsewhere before committing? If the promised guarantee fails for lack of a common action, restore the distinction, put the choice where it can be made or change the arrangement (C.43 §4.2). A new rule might work while the recipient’s present rule fails. Apply the present rule to what the replacement would make available in each case and follow its choices to the promised result (B.1.5.RS §4.3). To establish which rule the recipient actually follows, start with evidence from their work. When support changes, test continuation under A.15.8.

When wording about changing, producing, selecting, deriving, controlling or maintaining leaves its object unresolved, use `E.10.ARCH`. A workflow graph, process calculus, matrix, category, embedding or neural representation may describe or serve as a lens over a Method relation structure; its representation form alone establishes no Method, assignment, WorkPlan or Work occurrence. To interpret a workflow arrow, trace how it was drawn. An arrow copied from a procedure can require a sequence. One inferred from time stamps may report only the order observed. To check whether the second operation needed the first, trace its inputs and the applicable rule. Could it use another source? Was the first operation itself required?

#### A.15:4.1 - Core entities kept distinct

* **Local system-role kind.** A value such as `InspectorSystemRole : U.Kind` is admitted under A.2 with C.3 through its `U.System` candidate domain, operative work-facing membership condition, member/non-member boundary, and continuity rule. It is not a system, assignment, relation slot, capability, Method, Work, responsibility, or authority. A system classification judgment and an assignment occurrence are separate claims.
* **`U.SystemRoleAssignment`.** This is the relation family consumed by A.15 and F.6. It has no permissive root `RelationSignature`. Each direct species declares `HolderSystemSlot : U.System`, a declaration-local `AssignedSystemRoleKindSlot` whose ValueKind is one local system-role-kind domain, its predicate and applicability, every additional participant, and its occurrence-identity rule.
* **`U.Method`.** The run-independent semantic way of doing. A Work occurrence can stand in `enactsMethod(W, M)`; the Method does not act.
* **`U.MethodDescription`.** An already identified `U.Episteme` whose `EntityOfConcern` is an admitted Method and whose substantive claims say how that Method is done, as judged by A.3.2. Wording, file form, or publication alone establishes no membership.
* **Holder capability (A.2.2).** The holder's ability to perform named work under stated conditions and bounds. Its assertion, evidence, currentness assessment and fit to a demand remain separate. Ability establishes neither assignment nor performed Work.
* **`U.WorkPlan`.** A `U.Episteme` about possible future Work, including intended windows, dependencies, performers, and budgets. It does not bring a future Work occurrence into existence.
* **`U.Work`.** The admitted kind for concrete dated Work occurrences. One Work individual has its own temporal extent, at least one obtaining A.15.1 `enactsMethod` relation, and at least one obtaining locally declared containing-system relation. It may stand in further enactment, affected-referent, binding, resource-use, production, and result relations when the receiving use needs those independently obtaining facts. Any log, ticket, assertion, description, or performed-work record is a separate episteme.

**Work occurrence and record boundary.** Recover the affected-referent, transformation, speech-act effect, commitment effect, production, delivery, acceptance, or other relation under its direct pattern. Labels such as *operational*, *communicative* and *epistemic* can remain recognition cues; they do not define Work subkinds by enumeration.

To decide which participants the assignment needs, hold the System and the local system-role kind fixed. Under the rule that establishes the assignment, which other participants does it require? What could distinguish two concurrent assignments or end one while the other continues? Check which changes affect the assignment itself and which affect only the evidence for it. Cite a vocabulary used to interpret the rule separately (A.2.1).

#### A.15:4.2 - Canonical relations

For proposed work, compare the operations and conditions with the holder’s demonstrated capabilities. To attribute past Work to an assignment, follow what was actually done back to the undertaking it fulfilled or attempted. For example, to allocate tomorrow’s inspection, check what the holder would have to inspect, how and under which conditions. Compare that work with what the holder has been shown able to do. To report which assignment the holder acted under yesterday, start from the actual inspection and identify the commission it executed. The same inspector can hold two assignments covering the same day.

```mermaid
graph TD
    subgraph "Direct system-role assignment species"
        H["holder H : U.System"] -- "HolderSystemSlot" --> RA["RA : InspectionShiftAssignment<br/><: U.SystemRoleAssignment"]
        K["InspectorSystemRole<br/>local kind"] -- "AssignedSystemRoleKindSlot" --> RA
    end

    subgraph "Method, description, and capability"
        M["M : U.Method"]
        D["D : U.Episteme<br/>A.3.2 membership: U.MethodDescription<br/>EntityOfConcern = M"]
        Cap["Qualified ability claim about H"]
        Fit["capability-fit condition"] -- "tests" --> Cap
    end

    W["W : U.Work"] -- "performedUnderAssignment<br/>H performed W under this covering RA" --> RA
    W -- "enactsMethod" --> M
    style K fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    style Cap fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    style Fit fill:#d5e8d4,stroke:#82b366,stroke-width:2px,stroke-dasharray: 4 4
    style M fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    style D fill:#f8cecc,stroke:#b85450,stroke-width:2px
    style H fill:#e1d5e7,stroke:#9673a6,stroke-width:2px
    style RA fill:#dae8fc,stroke:#6c8ebf,stroke-width:3px,stroke-dasharray: 5 5
    style W fill:#ffe6cc,stroke:#d79b00,stroke-width:2px,font-weight:bold
```

The diagram shows a simple direct assignment species. A stronger appointment can declare an additional participant such as a review commission; that specialized occurrence itself is the `U.SystemRoleAssignment`. Do not create a weaker generic occurrence beside it. The displayed F.6 edge is included because this example claims precise assignment-bound attribution; a Work claim that does not need that attribution omits it.

* **Capability fit.** A MethodDescription, WorkPlan, or work-admission assertion may require a holder capability threshold. The fit condition compares the holder's qualified ability claim with the receiving work conditions and bounds and may cite declared measures, `U.Characteristic` values, Q-Bundle slots, or architecture-characteristic criteria. It is neither an assignment participant nor a second capability kind.
* **MethodDescription membership.** `D` is a `U.MethodDescription` only when A.3.2 recovers Method `M` as its EntityOfConcern and at least one substantive way-of-doing claim. “D describes M” is shorthand for that constitution and membership result, not another binary relation.
* **`enactsMethod(W : U.Work, M : U.Method)`.** This relation states which Method the dated Work enacts. A.15.1 defines its participant order, predicate, occurrence identity, and multiplicity. It neither attributes a performer nor turns a description into the Method.
* **`performedUnderAssignment(W : U.Work, RA : U.SystemRoleAssignment)`.** F.6 defines this relation. For a precise actual performer, `RA` is the same obtaining assignment used by A.13 for the action, scope, working situation, and window. It must be an occurrence of a declared assignment species, have the A.13-qualified System as holder, and cover the Work while the species predicate obtains. The assignment is the attribution ground, not the actor. A record may state the relation without constituting it. Read an existing `performedBy(W, RA)` claim only through the F.6 compatibility boundary after resolving the holder System; do not author new claims with that spelling.

One assignment occurrence continues through the maximal uninterrupted interval in which its direct species predicate obtains for fixed participants. A declared interval, taxonomy, scheme, KindSignature, assertion, evidence item, or selected model-use structure can describe or interpret the claim but does not create the occurrence or become a generic participant.

For a precise performed occurrence, first recover the A.13 core for the actual performer System and action, then admit `W : U.Work` under A.15.1 from its independent occurrence, Method, extent, and containment facts. Only afterward trace `W` to the same `RA` through F.6 `performedUnderAssignment` when the receiving use needs precise assignment-bound attribution, and compare `RA.HolderSystemSlot` with the already recovered performer; F.6 identifies neither. Trace `W` to `M` separately through `enactsMethod`. Cite a characteristic profile only when conditionally consumed; cite a MethodDescription, plan, capability claim, evidence item, taxonomy, or scheme separately only when the receiving use relies on it. The performer System acts; the kind, assignment, capability, Method, description, plan, evidence, and record do not.

#### A.15:4.3 - Bounded specialization scouting and `CheckpointReturn`

When planning tool calls or probing a route, establish who sets the criterion, who devises and tests alternatives and who can adopt a plan. Recover only the Systems, assignments, Methods, plans and Work needed by the alignment claim, with their applicable admission grounds. For instance, a human and an AI system working together may use four local system-role kinds for this bounded work: `OutcomeCriterionHolderSystemRole`, `AIScoutSystemRole`, `AISpecialistProbeSystemRole`, and `CommitAuthoritySystemRole`. Claim an assignment only by naming its occurrence and declared species under `U.SystemRoleAssignment`. The `CommitAuthoritySystemRole` name does not supply decision authority; any authority relation must obtain independently.

If the aim is to acquire a specialization, start with a task the intended performer needs to master. What would count as doing it, who needs to learn and what help will be available then (C.22.1 §7)? In a human–AI pair, who must make each decision? Where could responsibility shift? For a decision either partner could make, compare helping with it, preparing one partner to make it and changing how the two work together (C.40.JD). Can the intended chooser recognise when to use a specialist and get the needed contribution in time? Include that work in the comparison. A faster answer from an existing specialist can meet a delivery need while leaving acquisition open.

Which decision is still open? If another probe could change which option survives the `OptionSet`, return to C.11. If changed live facts or domain-Method limits could change the next action during ongoing Work, return to A.15.7. Use C.24 when an operative commission, an applicable domain prescription or a completed decision has fixed the action or option and tool or service calls must be planned.

Use a sufficient existing `CallPlan` directly. Otherwise use C.24 to construct the fixed action's route from available inputs, qualified Method contributions and required intermediate results, then check its feasibility. Include required checks. Choose an optional probe when its attainable answer could change the route or the grounds for using it enough to justify the inquiry within budget and permission. After actual probing, return what was tested and observed in a `CheckpointReturn`. Use A.15 for the assignment, Method, plan and Work claims this use needs, and C.24 for planning and checkpoint semantics. When an E.16 autonomy budget governs the scouting, retain its scout budget, probe budget, commit checkpoint and guard or override path.

After a bounded probe, its `CheckpointReturn` carries the C.24 action basis and:

- the objective or `TaskFamily` and the applicable outcome criterion;
- the Methods tested, with approach descriptions when needed;
- the evidence observed for those tests and important failure signals, including progress toward any work-measure threshold used by the decision;
- burned and residual budget;
- the recommended next action, such as a further bounded probe, adoption of an identified `CallPlan`, a narrower supported claim, return to the applicable pattern or domain prescription, or stop; and
- the conditions for using the identified `CallPlan` and whether adoption is still pending.

The return is evidence about the tested approaches, observed results, budget and proposed continuation. It is not the selected Method, `U.WorkPlan` or actual Work. Check the trigger, probe evidence, residual budget and required safety or assurance results. Does an earlier conditional adoption now apply? If a choice remains, who may adopt the plan, probe further or stop? Retain any required checkpoint decision (E.16). Plan adoption, permission to perform calls and actual Work remain separate. Recover the execution-evidence, provenance or rollout-decision claims consumed by that decision or later rollout under their applicable rules.

#### A.15:4.4 - Boundary to A.15.4 Work-Relevant Appearance-Based Reliance Repair

Use `A.15.4` when an encountered episteme, carrier, display, credential view, generated explanation, copied statement, provenance mark, dashboard tile, schema wording, API wording, or source-relation chain is being relied on by appearance for Work, assignment currentness, assignment state, source currentness, approval, authorization, gate passage, evidence, engineering justification, release, or another reliance-bearing claim.

A.15 itself keeps the local system-role kind, holder system, direct assignment occurrence, Method, MethodDescription, WorkPlan, dated Work occurrence, and every separate episteme distinct. A.15.4 recovers the project-side value and relation that must hold before the visible item can warrant the attempted use.

A principle scheme, functional diagram, scenario, screen, or explanation that exposes an `E.18.1` P2W carry-through structure may help a team plan Work or find a source. It does not become the selected Method, plan, Work occurrence, result, evidence, or authority by publication.

#### A.15:4.4a - Inspecting Method–Work Alignment Across an Unfolding Structure

Do not create a linkage record merely because one unfolding structure mentions several Method- and Work-related values. Keep each direct relation under the pattern that defines it. When a receiving use must preserve an inspectable explanation across those relations, write one bounded `C.2.1` episteme whose EntityOfConcern is the selected unfolding `U.Structure`. Its ClaimGraph may cite, as separate claims, the selected Method and Method-relation structure, MethodDescription epistemes, relevant local system-role kinds and assignment occurrences, the Work that enacts the Method, Work-part relations, independently identified transformations and their direct Work-to-change claims, intended WorkPlans, readiness results, capability-fit conditions, evidence, assurance, and gate decisions. Include only claims needed by that receiving use.

Call this episteme a *Method–Work alignment account* in ordinary prose. Its identity comes from its EntityOfConcern, ClaimGraph, and effective ReferenceScheme, not from a field bundle. Each claim in the account remains defined or tested by its own pattern: A.3.1 for Method, A.3.2 for MethodDescription, A.15.2 for planning, A.15.5 for readiness, A.15.1 for dated Work and Work relations, B.3 for assurance, A.20 for internal-constraint results, and A.21 for gate decisions. Assess evidence under the rule for the claim it bears on; use A.10 when a replayable source-to-use account is needed. If the useful account would need several unrelated entities of concern, split it instead of using one umbrella record.

Another structure, such as CGUS, P2W, P2S, an improvement-loop slice or a transformation-flow slice, may cite the episteme when its receiving use needs the alignment explanation. Recover the cited claims under their source, identity and applicability conditions; reuse an established result while those grounds remain valid.

#### A.15:4.5 - Boundary to A.15.5 Work-Entry Readiness

Use `A.15.5` when the current question is whether intended Work is ready to enter its boundary. A.15 keeps system-role kind, assignment, Method, plan, and Work distinct; A.15.5 carries `WorkEntryReadiness@Context`, `FullKitCondition`, commitment disposition, resource-readiness references, WIP or flow-policy references, planned baselines, and launch-gate references when those values are current.

Readiness is not performed Work, evidence sufficiency, or gate passage. A briefing, dashboard, source bundle, or P2W record may cue A.15.5. Ground the result in the WorkPlan being judged, the PlanItem content, the applicable criterion and the facts used to evaluate it. When the criterion is yours to design, derive it from what must be in place to carry out the intended work and honour any promises, including what performers depend on together. State the readiness result, its qualification window, and the applicable stop or degraded-use condition. Identify missing or unknown required inputs; include performed preparation Work or a planned baseline only when the criterion or receiving use consumes it. Address the PlanItem content through that WorkPlan; it is not another readiness target.

