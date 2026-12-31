---
chunk_kind: "child"
pattern_id: "A.15.2"
pattern_title: "U.WorkPlan: Plan Content for Coordinating Future Work"
section_id: "A.15.2:4"
section_title: "Solution - U.WorkPlan as an account of intended work over a planning horizon"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.2/A.15.2__005_solution-u-workplan-as-an-account-of-intended-work-over-a-planning-horizon.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.15.2 — U.WorkPlan: Plan Content for Coordinating Future Work"
  - "A.15.2:4 — Solution - U.WorkPlan as an account of intended work over a planning horizon"
line_start: 35142
line_end: 35252
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.3"
  - "A.15.4"
  - "A.15.5"
  - "A.2.1"
  - "A.2.2"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1.4"
  - "B.1.6"
  - "B.3"
  - "B.5.MR"
  - "C.2.1"
  - "C.27.TA"
  - "C.32.P2S"
  - "E.17"
  - "E.24"
  - "E.24.UK"
  - "F.9"
  - "U.Method"
  - "U.MethodDescription"
  - "U.SystemRoleAssignment"
  - "U.Work"
keywords:
  - "PlanItem content"
  - "horizon"
  - "intended-work episteme"
  - "no actuality by plan"
  - "performer and capability conditions"
  - "positive or governed-negative local fulfilment assertion"
  - "possible future performance"
  - "present EntityOfConcern"
  - "reusable predicate semantics"
  - "variance"
---

### A.15.2:4 - Solution - `U.WorkPlan` as an account of intended work over a planning horizon

#### A.15.2:4.1 - Definition, membership, and identity

`U.WorkPlan` is a same-individual dependent kind under `U.Episteme`. C.2.1 first identifies episteme P by:

```text
<ClaimGraph, one already identified present EntityOfConcern, effective ReferenceScheme>
```

A.15.2 recognizes that same P as `U.WorkPlan` when its ClaimGraph substantively declares coordination of work intended as future from the planning perspective recorded in P, over one horizon through at least one `PlanItem` and, when it contains several items, their plan-content organization. The intended-performance designator may denote one proposed future performance, a named repeated-work family, or one bounded proposed group. It remains claim content: planning it neither asserts the existence of a dated Work occurrence nor makes a merely possible performance into C.2.1's already identified EntityOfConcern. The unchanged P retains its original intended-coordination claims after performance, cancellation or passage of that horizon. Which plan does the later question ask you to compare with performance? For compliance, establish which plan applied to each part when it was done. Preserve the intended-work claims of the selected plan as the baseline, including an earlier promise when the comparison is with that promise. A report of actual performance has its own claims.

**What can the first report change?** While the proposal is still open, [work out its consequences](https://fpf.tools/C.41.OF:4.1). Compare what each participant could receive and do in time with what they need and with any promises already made. Check the limits on the work itself. Trace a shortfall or conflict to the proposed assignments, timing or use of shared resources. Show whoever can revise the proposal what the shortfall depends on and [recalculate after their revision](https://fpf.tools/C.43:4.1.1). Keep the forecast with the proposal and assumptions it concerned. A revised plan can remove the predicted shortfall.

**What has the revision freed up?** Even announcing a proposal can prompt someone to reserve capacity or begin work. Recover which version each participant or system acted on. What reservations, instructions or commitments took effect? Which work has already started? For each, establish who can change it, what would make that change effective and what can still proceed under the earlier instruction. Allow for the work of stopping or finishing it. Reallocate only the capacity you can count on after those effects and the obligations that remain ([§6.4](https://fpf.tools/A.15.2:6.4)).

**Did the decision change, or did we correct the plan?** Compare what the participants decided with what each plan says. An agent can change course while the plan still describes the old decision. Conversely, a correction can change the intended-work claims in the plan while leaving the original decision in force. If adopting a plan constitutes the decision, establish who adopted which plan and when. To work out which intention to recall and whether it still calls for action, use [A.15.8:4.2.1](https://fpf.tools/A.15.8:4.2.1).

The present EntityOfConcern is the already identified existing entity that the plan's claims are about. It may be the system or asset being worked on, or the episteme expressing a promise that the work is meant to fulfil. When the plan claims are expressly about their own coordination commitments, C.2.1's reflexive option permits P itself. The ClaimGraph may also designate other independently governed entities as participants. When the asserted subject is a joint entity, identify that entity independently. Split the ClaimGraph only when it combines independent subjects in a way that makes the selected EntityOfConcern untruthful or breaks the intended identity or comparison use; do not split merely because one predicate connects several participants.

The stable positive membership condition is substantive intended-work content. At least one `PlanItem` must name its intended-performance designator, intended method or method family, planned window or entry condition, intended performer System or local system-role-kind condition, and enough constraints, resources, dependencies, commitments, targets, or baseline to make one coordination decision. Which allocation, order, staffing choice or target for a later check does the plan let its users settle? Membership depends on those intended-work claims, not on the carrier or presentation format.

The dependent kind supplies no second identity rule. Changing ClaimGraph content, the present EntityOfConcern, or the effective `ReferenceScheme` identifies another episteme under C.2.1. An explicit `EpistemeEditionRelation` may preserve historical continuity only when its own predicate obtains. Changing only a file path, carrier, layout, publication occurrence, ticket key, or version label leaves identity unchanged when the three C.2.1 discriminators are preserved.

The choices in §4.2 are intended-work content. Claims about actual occurrences, participants and effects retain their separate grounds under §9.

> **Distinction (memory aid):**
> **Method** = *how in principle*. **MethodDescription** = *claims about how the Method is done*.
> **WorkPlan** = *when, by whom in intent, under which constraints*.
> **Work** = *what was actually performed on this occasion*.

#### A.15.2:4.2 - `PlanItem` content

A `PlanItem` is a declaration-local content component in one `U.WorkPlan`. Its designator is interpreted inside that plan episteme. A receiving episteme may refer to this content component.

Use the recipient's required result to choose the work each item must coordinate. Where several items contribute, trace what a later item needs from an earlier one and what common resource or decision constrains them together. One item can suffice for a bounded reservation. Choose only the claims the team will use. The list is an open recognition palette, not a record schema or a kind defined by enumeration. When one row mentions a neighboring relation, state its own participants and predicate rather than treating the row or reference as proof that it obtains:

1. **Target Method and description use** — identify the intended Method or the family from which it may be chosen. If you have neither, start with the contribution due and work back to the operations that could supply it (A.3.1 §4.1). You may have to plan the development or trial of a method first. When a plan claim relies on a MethodDescription, cite that episteme and the instruction, constraint or justification it supplies. A.3.2 requires the admitted Method as its exact EntityOfConcern and substantive way-of-doing claims. Call it a later edition only when the C.2.1 `EpistemeEditionRelation` obtains. The plan says which contribution the intended Work is to supply and which Method a System is to enact for that purpose or which family the plan allows. These intended relations do not establish an actual Work occurrence.
2. **Planned window or entry condition** — earliest start, latest finish, timebox, recurrence, blackout period, or another exact intended temporal condition.
3. **Intended performer** — designate a `U.System` or give the local system-role kind and qualifying conditions. If relying on an existing assignment, identify its occurrence, declared `U.SystemRoleAssignment` species and expected coverage. A proposed holder and kind alone establish no assignment.
4. **Capability requirement** — an exact A.2.2 threshold or `CapabilityFitCondition` needed for planned work entry. Cite an existing capability claim only when the plan relies on it. The plan establishes neither the holder's actual ability nor fit for the later work interval.
5. **Resource budgets and reservations** — intended energy, materials, machine windows, money, and reservation claims. A planned budget is neither a performed resource-use fact nor a B.1.6 aggregate ledger result.
6. **Dependencies and commitments** — state the source item or commitment, the affected target item, and the condition that blocks, orders, overlaps, or excludes the planned work. A cited gate, approval, source-currentness, or promise claim keeps its own predicate; the citation establishes neither gate passage, approval, promise fulfilment, nor world-side ordering.
7. **Acceptance targets** — name the criterion and target value or window that a later evaluation will test. The target is not the evaluation or acceptance verdict.
8. **Location, affected-subject, and asset constraints** — where a proposed performance is intended to occur and which existing referent it is intended to concern, without asserting actual participation or change.
9. **Desired planned bindings** — use A.15.3 only when the plan fills one participant, argument, or result member already declared by A.6.5, A.6.1, or another pattern that states both the member meaning and its later actual-use predicate. A.15.2/A.15.3 state the intended choice; the declaration states what later counts as actual use. Without that member, keep an ordinary plan choice when typed reuse is unnecessary, or return `missing-governor` when it is necessary.
10. **Expected effect, result, or delivery target** — identify what is to change or be maintained, produced, published, measured or delivered. Specify the target and any time or window on which it depends. Use the pattern that defines that effect. The broad words `output`, `result`, `outcome`, `deliverable`, or `handoff` do not name one plan field or universal kind.

A method description may describe generic participant meanings and intended effects, but it supplies no planned filling by itself. Record the desired choice or expected effect in the plan.

> **Keep the baseline identifiable.** Record later fulfilment or variance claims separately from the plan being compared. A new plan may use actual observations as its basis, but changing its identity-bearing content identifies another episteme under C.2.1. Keep step logic and solver details in the applicable Method or representation.

#### A.15.2:4.3 - Distinctions for schedule, process, and workflow wording

What would you have to establish for the statement to be true? The same document can support several of these readings. Apply each test to the claim that matters for the decision ([§6.1](https://fpf.tools/A.15.2:6.1), [§6.4](https://fpf.tools/A.15.2:6.4)).

| Claim | What settles it |
| --- | --- |
| A schedule coordinates intended work | Use `U.WorkPlan` when the schedule satisfies §4.1. Check the intended performances, Methods or families, windows or entry conditions, intended performer Systems or the local system-role kinds they must qualify for and the constraints linking them. A list of times alone leaves the work open. |
| A workflow gives the way to do the work | Identify the `U.Method` or, if the claim is about the description, the episteme meeting A.3.2. If the document also states a plan, establish which intended work that plan coordinates. |
| The process ran | Under A.15.1 recover the performer's A.13 core, independent occurrence history, enacted Method, temporal extent and containing-System relation. Add F.6 only for precise assignment-bound attribution and other result or resource claims only when needed. |
| A trajectory represents how a state varies | Identify the trajectory representation or model. Classify it as `U.Dynamics` only if it meets the state-space and transition-law criterion in A.3.3. Recover separate grounds for a plan, performed work, a change to a continuing subject or a `U.Transformation` if claimed. |
| The plan specifies a performer or a role | Recover the intended System and any conditions the plan places on its role. If only a role is specified, identify who would qualify and leave the performer open. To rely on an actual assignment, establish its declared species and occurrence for the required time. |
| The plan sets a budget | Establish the planned amount and scope. For consumption, recover the Work under A.15.1 and the facts required by the resource-use predicate. Aggregate under B.1.6 when a ledger or allocation result is needed. |

#### A.15.2:4.4 - Plan mereology (composition of plans ≠ composition of methods or work occurrences)

Keep these three relations distinct:

* **Method composition** admits a composite `U.Method` only when A.3.1/B.1.5 supplies the submethods, whole-forming relations, and commitments for the whole.
* **Work organization** starts with A.15.1 work-part relations. Temporal overlap is an independently governed interval fact under C.27.TA, and coordination is a separate direct claim when it obtains. Shared parentage or overlap creates neither a `ConcurrentPartOf_work` primitive nor coordination.
* **Plan-content organization** arranges declaration-local `PlanItem` components inside the ClaimGraph for coordination. It is epistemic organization, not world-side work or method mereology.

Common plan-content claim families include:

* **precedence or dependency constraints** naming source and target item designators, start or finish conditions, and any prerequisite or gate condition;
* **overlap or exclusivity constraints** naming the scheduling policy and the windows it permits or excludes;
* **model-refinement claims** comparing two plan models for one coordination inquiry about the same intended work under B.5.MR; and
* **alternative claims** stating the alternatives and the independently governed condition used to choose among them.

To compare plan models for refinement, recover what each plan model permits and requires. Establish how every completion of the proposed refined model is read against the earlier model. At least one completion must exist, and every completion must satisfy the earlier assertions under that reading. For strict refinement, show that an answer the earlier plan allowed is now impossible under every schedule the revised plan permits. For example, fixing the technician can rule out one schedule and still leave every possible start time if the chosen technician can cover them all. For abstraction use the converse comparison and check the conclusion still needed. A tighter window, constraint, target or budget can supply the restriction. Check it together with the other assertions. C.2.1 identifies each plan episteme and any edition continuity separately; §4.5 tests later Work against a plan.

For a dependency between two items, say which operation on one depends on what condition on the other, when it must hold and how long it remains applicable ([§6.4](https://fpf.tools/A.15.2:6.4)). Keep that constraint inside the WorkPlan ClaimGraph with both item designators, scope and qualification. Display order alone establishes no world-side ordering or Work parthood. When the receiving use needs a stable parameterized plan rule, A.6.RCD may supply a predicate-definition episteme. Open relation-kind admission only when a named receiver must distinguish occurrences of that relation; then E.24/E.24.UK and the standalone direct pattern must supply obtaining and identity before A.6.REL is used. If the rule, its source predicates, or occurrence identity cannot be stated, return the corresponding A.6.RCD blocker rather than minting `Precedes_pl`, `MutuallyExclusive_pl`, `Refines_pl`, or another pseudo-kind here.

A `PlanItem` does not force an identical work shape. A later one-case comparison with an independently identified Work occurrence remains a separate local plan-use assertion unless an admitted direct relation has been supplied.

#### A.15.2:4.5 - How `WorkPlan` meets `Work`

**Did Work W satisfy plan item I?** Identify W under A.15.1, plan episteme P, item I in P and policy episteme F. Establish the facts F requires independently, such as Method, assignments and extent in §6. Put the answer in a separate C.2.1 assertion about P. It neither changes P nor admits a `WorkPlanFulfilmentRelation` kind.

**Did anything qualify by the deadline?** Start from I and F. A qualifying performance can settle an existence question. To say none qualified, establish closure of the eligible history and rule out fulfilment under F, including any allowed combination of performances.

For each item, distinguish what the plan called for, what was done and what each report covers. Which [attempts or resumptions](https://fpf.tools/A.15.1:4.1a) took place? Which reports could describe the same attempt or its result? A repeated confirmation may concern a single earlier effect. Check separately whether that effect still holds when needed ([§6.4](https://fpf.tools/A.15.2:6.4)).

Start with what F would accept, including any permitted alternative route. Which qualifying performances would necessarily have become visible by the deadline for this judgement? [Rule out an unseen performance only on grounds that cover its possible routes](https://fpf.tools/A.6:4.1.1). For several items, include complete combinations of performances where F permits them. Start with the item that has the fewest possible matches. After each match, apply F to work out which combinations remain possible, including which performances can still count towards other items. If another item has no match left, abandon that combination and try the next. Retain a completed match only if it meets all the joint conditions. With finite lists, trying all remaining choices covers every solution. At every step a genuine solution supplies a choice that survives the exclusions. [OPS.11.1 §4.4](https://fpf.tools/OPS.11.1:4.4) shows what to count when one performance serves several recipients. A possible match establishes compatibility. Check that at least one history fits the evidence. If none does, resolve the discrepancy before relying on the comparison. Otherwise, what does F establish across all the histories that fit? They may settle whether the item was fulfilled while leaving open which performance did it, provided F allows that conclusion.

A positive answer requires every fact in F's positive criterion. State a negative answer only when F contains an applicable failure or closure criterion and the case facts satisfy it. If missing occurrence facts prevent that judgement, return `missing-information`; an absent predicate or policy authority returns `missing-governor`. Neither stop is a negative claim. Give P, I, F, polarity, grounds and any Work relied on. A matching label, window, ticket, record link, or policy name alone does not establish the facts required by F. Several Work occurrences may satisfy different parts of I, or one consolidated Work may satisfy several items, only when F states that mapping. Unplanned Work remains valid Work; a separate assertion may classify it as unplanned for one named variance or improvement use.

If a receiving use needs a stable parameterized fulfilment definition but consumes no relation-occurrence identity, use A.6.RCD disposition 3 to publish one predicate-definition episteme with one truthful EntityOfConcern, participant meanings, derivation, applicability, polarity, dependencies, and currentness; it is not a `RelationSignature` or relation kind. Only when a named receiver also needs distinguishable fulfilment occurrences may A.6.RCD return a relation-kind candidate for E.24/E.24.UK admission, a standalone direct subject settlement, and later A.6.REL discipline. Until those requirements are met, preserve the local assertion and reusable predicate semantics, and return the A.6.RCD blocker for the occurrence-facing use.

A variance question is handled in the same economy. Use a separate local comparison assertion unless the measurement, evaluation, acceptance, resource, or temporal pattern already states the exact comparison. Name the planned value or range of permitted choices in P and I, the independently established actual value or bounds on it, the comparison method, scale, qualification window, and result. If a limit has to hold throughout, trace the observations to what they cover. Allow for error at each reading and variation over the intervals and regions it must cover, including the ends. On an additive scale, compare the sum of valid error and variation bounds in the same units with the margin everywhere. For a strict limit the sum must be smaller to certify compliance by this bound (§6.2). An inconclusive bound leaves the comparison open unless other grounds settle it. Do not make variance an intrinsic field of a Work occurrence, enter it into P's identity-bearing claim content, or rewrite the plan. Common comparison questions include:

* **schedule variance:** actual Work extent against the planned window or entry condition, using the exact temporal comparison and any B.1.4 aggregate needed by the receiving KPI;
* **resource or cost variance:** A.15.1 performed resource-use facts or a B.1.6 aggregate result against the planned budget;
* **method variance:** actual `enactsMethod` against the permitted Method or family, including a substitution claim when the comparison asserts substitution;
* **description-selection variance:** the method-description episteme cited by a named assertion about a Work occurrence or by a separately governed instruction-use claim, compared with the description reference planned earlier; call either object an edition only when the C.2.1 `EpistemeEditionRelation` predicate obtains, and do not treat that episteme as enacted;
* **acceptance-target variance:** a separately governed measurement, evaluation, or acceptance verdict against the planned target; and
* **assignment variance:** start from the contributions the plan constrains. Establish the F.6 links this comparison requires and test them together against the permitted allocations. A missing link alone leaves conformity open. Report a **species mismatch** if the directly declared species is outside the permitted set. For an allowed species, report an **occurrence-value mismatch** if the actual holder System, local system-role kind, other participants and coverage interval together violate the plan’s conditions. A matching label settles neither question.

> **Manager's view:** A usable coordination plan can stop before later comparison. If a receiving question needs fulfilment or variance, recover the relevant baseline and policy under §4.5; missing comparison grounds limit that use rather than cancelling the plan's membership.

