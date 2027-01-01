---
chunk_kind: "child"
pattern_id: "A.3.2.DE"
pattern_title: "Describe a Method for Its Intended Use"
section_id: "A.3.2.DE:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.2.DE/A.3.2.DE__007_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.3.2.DE — Describe a Method for Its Intended Use"
  - "A.3.2.DE:5 — Archetypal Grounding"
line_start: 13987
line_end: 14042
dependencies:
  - "A.3.2"
  - "C.37"
  - "C.39"
  - "E.8"
keywords:
---

### A.3.2.DE:5 - Archetypal Grounding

#### A.3.2.DE:5.1 - Stop at the Candidate Whole

`C-EC-Release-v2` is a prospective account of a possible release-coordination whole. It proposes waiting for signed supplier evidence before software integration, or integrating from a versioned provisional edition and reconciling it with signed evidence before safety closure. It also specifies recovery when signed evidence is missing at the agreed checkpoint after early integration, who may decide, what must stay confidential, how long rollback must remain possible and when to stop. The Method identity of this proposed whole remains unresolved; `B.1.5.CM:5` gives the full case.

Improve the claims required for selection or trial planning and retain the unresolved Method-identification condition. The result remains a candidate account.

#### A.3.2.DE:5.2 - A Bounded Description of an Admitted Constituent Method

For the admitted constituent `M-HW-Verify`, suppose the named use is preparing safety-verification Work for one EC-417 release. A description edition can state the applicable safety-relevant change family, the distinction between provisional and signed evidence, the comparison and affected-verification actions, the requirement for signed evidence before safety closure, confidentiality conditions, and the mismatch or stale-edition stop. The use-coverage account says that it exposes those Method claims but omits dates, assignees, actual evidence versions, actual verification results, and release authority decisions.

The planner may cite that edition when constructing a WorkPlan. Supply separate claims about the Work schedule, the assignment of `SafetyReviewer-17`, the required capability, closure authorization, and whether verification occurred whenever the plan or later Work relies on them.

#### A.3.2.DE:5.3 - Turn a reconciliation reminder into an instruction

In this constructed case, a stock-reconciliation Method has already been identified. Its working rule is available, but the draft for a new storekeeper says only: "Reconcile stock and investigate discrepancies." The reader can add and subtract counts; they still need to know which counts to compare and what the difference means.

The author recovers the rule's inputs and dependencies. For one item, unit and interval, an opening stock count plus receipts minus issues gives the expected closing count, provided the movement account includes every change once. A physical count at the closing boundary supplies a different input. Here the store records only receipts and issues. The author gives the following instructions.

1. Select the item, counting unit and interval. Obtain the opening count, receipts and issues for that same scope, and the physical count at its closing boundary. Resolve a missing movement class, unit conversion or mismatched boundary before treating the balance as complete.
2. Calculate expected closing stock as opening stock plus receipts minus issues. A receipt adds units to this stock and an issue takes them out. At a different store, first check how every gain or loss enters the records. A transfer between shelves in the same stock leaves the total unchanged. Subtract a recorded loss from breakage if it reduces the stock and has not already been counted as an issue.
3. Subtract expected stock from the physical count. Return the difference with the counts and scope used. A negative difference means fewer units were counted than the movement account predicts; it does not identify the cause.
4. If the counts disagree, report the discrepancy. Look for independent counts at the same times and for evidence of receipts, dispatches and other changes. Match entries to events and events to entries. Try correcting a suspected omission, duplicate, timing or counting error on paper. Recompute both the expected stock and the difference. Would the correction explain all or part of the difference? Check the events themselves and possible combinations of errors. Identify any checks that still need access or evidence. Report any remaining uncertainty. Do not change a source count merely to force agreement.

With opening stock 48, receipts 12, issues 17 and a closing physical count of 41, the expected count is 43 and the discrepancy is -2. If an unrecorded issue of two units would account for the difference, so would counting two units twice at opening. Check the dispatch and the opening count separately. The description now supplies an operation, its operands, their origins, the reason for their combination and a useful return. Its authoring result is the instruction, not evidence that a storekeeper performed it.

For any such interval, steps 1–3 supply the scope, operands, signs and meaning of the difference. With the stated arithmetic and comparable counts the storekeeper can therefore compute and report it. If two possible conversions from opening boxes to individual units would give different balances, the unit counts of receipts and issues alone cannot settle which balance to report. A comparison-only description could legitimately omit this enactment detail; this edition promises the storekeeper a way to perform the reconciliation. For design, start with the stock decision and available records. Find a change in what is stocked that would warrant a different decision. If the proposed comparison misses it, seek records that reveal it. In a design exercise leave that choice to the learner. Equal counts can conceal the replacement of one item by another. If the decision concerns which individual items are present, comparing their identities can settle it. If the commission specifies a movement balance, the design choices left open may concern the unit, interval and movements to include.

#### A.3.2.DE:5.4 - Explain the Basis of a Professional Judgment

A stakeholder map can keep the same boxes and labels while the way of constructing and using it changes. In this constructed case, an admitted contact-planning Method directs the facilitator to include whoever holds the approval or supply roles needed for a rollout. A proposed child account asks whether a new shift-handover routine covers the work of those who produce and use the handover information. A service producing a shift report can be a necessary source even when it has no authority to approve the rollout. Its author cannot explain that change merely by adding "be inclusive" to the old instruction.

The receiving use is a facilitator's preparation of a handover review. Available inputs are the proposed routine, the two-shift role roster, the information each role's holders supply or need, and the known limits of those accounts. The author writes the proposed instruction:

1. Take a job the next shift must start, resume or monitor. In thought follow it without the handover. At each choice or check, what could the operator still tell in time? Trace each missing fact to whoever could supply it, on the outgoing shift or elsewhere. Check the roster and operators’ accounts for other jobs and handovers, including relief cover. Use these dependencies to find what must reach the next shift and identify the roles whose holders produce or use it in their work. Include a role because of that working dependency, even when its holder has little influence over rollout approval. Use supplied facts; mark an uncertain dependency for clarification.
2. For each included role, obtain an account of the information its holders need, the action that information enables and a relevant missing-information case. Distinguish what a participant or work record supplies from the facilitator's assumption. A manager's approval does not supply another role's working account by itself.
3. Relate those needs to the proposed routine. Show which handover action supplies each needed result and which dependency remains uncovered or unknown. Influence can help arrange contact; it does not remove a required receiving role from this check.
4. Return the map with the supported coverage and the missing account or handover contribution. Stop a claim of complete coverage when a material dependency remains unresolved. The result can guide a correction or a bounded trial; it does not itself authorize rollout or show that the routine works.

For a small worked case, suppose a day lead approves the trial, an IT maintainer supplies the display, and a night operator uses unresolved-item flags to resume work. The approval-contact map may correctly contain the first two roles. The proposed method also includes the night operator because the operator consumes a result needed for the handover. Can the operator infer the next action from the flag? If the handover must supply it and the flag leaves it open, restore that contribution. If a relief operator's information need is unknown, add that unresolved dependency rather than treating a full roster of names as complete coverage.

The explanation now makes the changed judgment recoverable: inclusion follows a working dependency, and completion requires an account of its contribution. The canvas may remain unchanged, but the operation, required evidence and stop differ. This is proposed reusable content, so retain candidate status and use A.3.1.MV:5.2 for its derivation and evidence boundaries. For any job examined, step 1 selects roles by their dependencies and steps 2–4 require grounds for coverage or a stated gap. The night operator illustrates why the two selection rules can differ. Whether the routine works on the shifts remains open.

#### A.3.2.DE:5.5 - Example of a choice hidden in an instruction

Suppose a dispatcher has two machines, 1 and 2. Whenever jobs A and B arrive together, they must run simultaneously on different machines. A can run on either. B can run only on 1. The instruction “Assign A to 2 and B to 1” suffices for every such pair. Why does it specify machine 2 for A?

**From the rule to the instruction.** On paper, try assigning A to 1. That leaves no machine for B. Go back and try A on 2. Now B can run on 1. Alternatively, start from B’s sole option. Since B needs machine 1, rule out that machine for A before trying it. Both ways yield the same instruction. From that instruction alone you cannot tell which way its author reasoned. The jobs run together in either case.

**Back to the rule.** The same instruction would be correct if a plant rule also required assigning B to 1. Now suppose B can also use machine 2. With that plant rule, only the old assignment is allowed. If simultaneous operation on different eligible machines is the whole requirement, a dispatcher may now swap the assignments. The old instruction still suffices to start the jobs. A developer asked to offer every feasible assignment needs to know whether the plant rule applies.

**Change what the dispatcher knows.** Set the extra plant rule aside. For each run, B can use just one machine, sometimes 1 and sometimes 2. A can use either. A replacement service requires a firm assignment for A before revealing which machine B can use. The dispatcher has no other way to tell the two cases apart. Each run has a feasible assignment. But if the dispatcher commits A to 1, B might need 1. Committing A to 2 has the same problem when B needs 2. To guarantee a solution, change the service to disclose B’s options before commitment or to accept a provisional assignment for A until then. Reordering the two trials on paper cannot supply the missing fact.

**Back to writing instructions.** If you leave the choice to the performer, check how they will learn what they need in time to choose. For a fixed instruction, explain what made the choice necessary or allowed it as one of several options. The next developer can then see when to reconsider it.

