---
chunk_kind: "child"
pattern_id: "C.24"
pattern_title: "Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
section_id: "C.24:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.24/C.24__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.24 — Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
  - "C.24:4 — Solution"
line_start: 74348
line_end: 74521
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "B.1.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.28"
  - "C.40.JF"
  - "C.44"
  - "C.5"
  - "E.17"
  - "E.23"
  - "E.24.PUB"
  - "G.5"
  - "G.6"
  - "G.9"
  - "U.PromiseContent"
keywords:
  - "agentic tool-use"
  - "call planning"
  - "route probe"
  - "service calls"
---

### C.24:4 - Solution

#### C.24:4.0 - Local objects and boundaries

- `ATC.CallRouteDescription` is a `U.MethodDescription` whose EntityOfConcern is the selected admitted Method and whose claims explain how that Method is carried out through the route, under A.3.2. When it carries vendor-local route data, it states the vendor or source scheme, exact scheme or API edition, intended use, and selected Method ref before any access details, inputs, outputs, or route limits.
- `ATC.CallPlan` is a `U.WorkPlan` for intended calls. Its steps select Methods and may cite route descriptions.
- `ATC.CheckpointReturn` is a C.2.1 result episteme stating what was tested, the budget used, and which route action follows from a prior decision or is recommended to the holder of the outstanding route decision. The probe itself is dated Work.
- `ATC.CallGraphRef` cites the applicable `G.6` trace representation over actual call Work. The representation records or points to facts; it creates none of them.

`actionBasis` identifies the grounds that fix the action in the present conditions. Use the entries the planning decision relies on.

- `commissionedAction` identifies the operative instruction or commitment, what it requires of the performer, and when the recipient can count the order as fulfilled. Where the terms depend on acceptance or delegated authority, establish those facts. A recipient can commission a fixed result while leaving selection of the Methods to the planner.

- `domainPrescribedAction` identifies the applicable domain Method, the exact prescription and its required action, applicability and stop conditions. An optional intended WorkPlan may carry that intention; it establishes neither authority nor permission. No decision wrapper or ongoing Work is required for this branch.
- `situationResponsiveDecisionEpistemeRef` refers to an episteme identified under C.2.1 because the plan relies on an A.15.7 decision. It states the selected action, deciding System, current fact on which the choice depends, relevant Method limit and applicable stop or feedback condition. Preserve who will act or which choice of performer the decision leaves open.
- `fixedOptionChoiceResultRef` refers to a C.11 `ChoiceResult` whose result is `choose now`.

Consuming either decision result here preserves its existing result kind.

There is no catch-all `ATC.PolicyRef`. When a constraint branch is current, cite its object: C.19 `PoolPolicyResult` or `EmitterPolicy`, a C.19.1 probe, comparison, local-policy, or waiver result, or a domain constraint whose kind and defining pattern are named. The plan retains applicable time, compute, cost and risk ceilings and its stop or replan conditions.

#### C.24:4.1 - Owned planning operations

C.24 covers planning and replanning. The signatures below describe successful returns. If no route is established, report the obstacle and its reach (step 4).

```text
planCalls(
  actionBasis,
  objective,
  admittedMethodRefs,
  routeDescriptionRefs?,
  budget
) -> CallPlan

revisePlan(
  currentCallPlanRef,
  checkpointOrSignalRefs,
  residualBudget
) -> CallPlan | CheckpointReturn | neighborExit
```

Select admitted Methods (A.3.1). An instruction, prescription or decision can fix the action (§4.0) without settling who may perform it. If allocation is open, find the first call that depends on it and any earlier deadline to arrange access. Can the allocator still secure a qualified, authorized performer? Settle a choice due now or identify what blocks it.

C.18 candidates and C.19 pool treatment can inform the choice. Use the selected evaluation Method for comparison and C.19.1 for a scale preference. Only `choose now` among C.11 results fixes an option here. For execution and replay see ATC-5.

To construct the route, use the backward construction and forward check in `OPS.11.1:4.2–4.3` for this fixed action:

1. **Recover usable contributions.** Read the available Methods and any needed route descriptions for the results they supply, required inputs, preconditions, relevant effects and limits. Resolve missing interface meaning from the maintained description or provider. Begin with the action's receiving completion conditions.
2. **Work backwards from the required result.** Establish what must hold for the recipient, including conditions that several services must provide together. Choose admitted Methods for the required contributions. For a missing input, trace it to an available source or a qualified supplying Method. For concurrent provision, establish whether all necessary contributions can be available together for the required interval. If a contribution cannot be supplied, return that particular gap rather than adding an ungrounded call.
3. **Check forwards from the available inputs.** Follow a proposed output to the operation that uses it, and follow jointly required contributions to the condition they establish. Check consequential units, scope, access, timing and other use conditions. Reconcile shared resources and applicable budget. Elapsed time is not the sum of resource expenditure when calls overlap. Reuse established interface and performance bounds where adequate. Check whether the proposed calls and their connections supply the entire result promised to the recipient. If a call only prepares the input for delivery or acceptance, include the work still needed and its time and entry conditions in the plan.
4. **Return the route or the unresolved question.** Give the order, including safe parallelism, the results needed at each handover, shared resources and stop or replan conditions. If this route fails, try another available source or order. How far does the obstacle reach? Rule out the action only if the grounds cover the alternatives. If the action changes, apply §0.4.

**Who needs to know while the route can still change?** Trace what proposing, reserving and calling would each commit, including capacity other work would lose. Bring the consequences back to the planner and to anyone whose earlier choice is needed ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). If their response changes the route or another commitment, work out the consequences again from what is now committed. Keep this projection available for comparison with what happens. A report of execution needs the grounds in ATC-5.

**Work back through a check.** What will the authorized chooser know before the next commitment? Group cases by that information, including silence or delay. For a guarantee, find a continuation the chooser can select for the whole group. It may branch again when a later observation permits. Test it in the state the check will leave in each case (C.40.JF:4.3–4.4). Work back to the preparation needed before the answers arrive (C.43:4.3). Then follow the calls forward again. At each handover bring together all the cases that still look alike to the next chooser, even if earlier callers could tell them apart. Can that chooser get what they need and make the same justified choice throughout each such group? Where decisions depend on one another, [try the choices together](https://fpf.tools/C.32.LCA:4.4). A permitted stop can protect equipment while leaving the order unfilled. If observing or interrupting competes with doing the work, try moving the observation, saving its result or changing who responds (C.44:4.4).

For a serial route with time `T` left, pair the time to get and act on each possible reply with the time its continuation requires. Include review, permission and entry exactly once. Each pair must fit in `T`. A uniform allowance for the check and decision is `T` less a sufficient bound on the remaining work across replies. Exceeding that allowance can still fit when the slower replies leave less work. Use the joint bounds before rejecting the route. If a reply can fail to arrive, derive when to stop waiting from the time needed to act without it.

**What must I observe before it is lost?** For a finite set of required one-off checks, draw an arrow from each check to every other one that would make it impossible. Add fixed precedence requirements. Suppose these are the only restrictions. Each check stays possible until a blocking action and the results remain usable together. Put any check with no incoming arrow next. Remove it and its arrows and repeat. If checks remain but none can come first, following predecessors must reach a cycle. No order works. Change the tests or means. Also check what must survive for delivery. If every permitted order destroys it, change the route or [revisit what was commissioned](https://fpf.tools/C.24:5).

**How much must be free before the call?** For one stock of interchangeable units, suppose calls run in sequence. A call requires `h` initially free units to cover its peak and leaves `d` unavailable throughout the remaining work, `0 ≤ d ≤ h`. More free units cannot hurt. If the rest needs `k` free units, start with

`max(h, d + k)`.

The first term lets the call run. The second leaves at least `k` after release. Work back from the last call, including delivery. For alternative outcomes of one plan take the largest requirement, pairing each outcome's depletion with its own remaining work. Exact needs give a minimum for that plan. Safe upper bounds give sufficient provision. Falling short of a bound can leave feasibility open.

**Which call leaves room for the next?** A lower peak can cost more overall if more remains in use. Check the two terms above. To compare substitutes over a range of continuations, [find the extremes that can decide the comparison](https://fpf.tools/C.25:18.2). If the peak is manageable but retention rules out the route, [what could we recover later](https://fpf.tools/C.24:4.2)?

**Can you change the order?** If all calls are required, independent and freely reorderable with fixed pairs, put the largest release `h − d` first, then the next largest. To see why, take adjacent calls A and B. Let A release more. Putting A last needs at least both depletions plus A's release. Putting A first needs at most that amount and leaves the same stock afterwards. Swapping inverted neighbours therefore justifies one sort. This shortcut does not apply across dependencies, overlapping calls or changes to the subject that alter later requirements. Reconstruct the feasible continuations there.


#### C.24:4.2 - Bounded scout or probe cycle

First try the interface description, provider or existing observations. **Before spending the enactment budget**, compare going ahead with the continuations the probe could open (§4.1, C.11:4.2.2). Include interpretation, adoption and what the probe consumes or changes. Could the operation itself supply the observation? Reserve mandatory checks. For an optional check, what finding could change the route, its warranted use or the grounds you can give for it? Would the gain [justify the cost and risk](https://fpf.tools/C.11.DUA:4.2)?

- If another probe could still change which option survives the `OptionSet`, the budget remains a C.11 probe budget and planning returns there.
- If changed live facts or domain-Method limits could change an A.15.7 action, return there instead.
- If a commission or prescription ceases to apply, establish whether the action still has a sufficient basis. When it reopens, return to its responsible holder before committing further resources.
- If the action or option remains fixed and the uncertainty concerns the route, rollout order or grounds for using that route, the probe uses enactment budget and its checkpoint belongs here.

What changes when the `commitTrigger` is met? Identify the proposed plan and who can adopt it. If the decision holder reserved adoption, meeting the trigger brings the plan to them for a decision. Return the evidence and recommendation. If a prior decision adopted the route conditionally, check that the decision still applies and its conditions hold. In both cases account for the budget spent and what remains. State which decision, if any, is still due. For bounded specialization scouting under E.16-S1.A, establish the explicit checkpoint decision through the declared guard or override path before leaving the probe state. A prior choice of route can leave this decision outstanding. Apply the autonomy limits in force. Establish permission at work entry.

**When a call gets cheaper**, price the same routes again. Then ask who can change what is requested, computed, retained or repeated. Which possibilities were set aside because the call cost too much? Reconsider them even if the current plan still works. Hold the commissioned result fixed. Take a proposed change to that result back to whoever can authorise it.

**How cheap would the call have to be?** For a fixed plan and a single price per call, subtract all other costs from the budget on each possible course of execution. Divide the remainder by the number of chargeable calls on that course. For a guarantee meet every such limit. Where no chargeable call is made the other costs must fit on their own. This assumes the price alone changes. With fixed fees, discounts or shared calls, use the actual charge for the whole course. Recheck the other limits ([§5](https://fpf.tools/C.24:5)).

**Can I defer producing part of the answer?** Separate what the next operation needs from what a later recipient requires. What could I release now and recover after peak demand? Include the inputs, rights, version and state needed for recovery. Compare both orders by [§4.1](https://fpf.tools/C.24:4.1), charging the recovery time and cost. A fresh run can give a usable new answer while leaving the original outcome unknown. If the job requires that earlier observation, establish how to recover it.

**Could a successful run conceal a need to revise the plan?** Take a call that returned the answer you needed. What other response could the provider have given? After each permitted response, what time, means and rights would be left to complete the work (§4.1)? Can the performer tell in time which route to take, even if the reply is late or never comes? If a response would leave no way to finish, or no route works across the cases the performer still cannot tell apart, try changing the earlier call, what you reserve or what the provider undertakes.

**When the plan fails, what needs changing?** Recover the instruction and the state reached. Would the intended calls, correctly executed, have supplied what was ordered? Use the instructions, interface edition and conventions available to the performer at the time. Trace each planned call to the operation and inputs they specify. Where several readings fit, follow each to the required result. Check what actually ran and whether the result reached its next use (ATC-5). At a departure from the plan, what could the performer recognise and still change? Revise from the state left by the attempt. If repetition could break a commitment, hold the repeat. Use a receipt, a status check tied to that request or evidence of the effect itself to establish what has already taken effect and what the provider could still do. Acceptance alone can leave both open. While the effect remains uncertain, look for a permitted route that works in all remaining cases, including partial completion, a late success or no reply (§4.1).

When no admitted route fits, return the rejected choices and the binding constraint. Did [selection discard a usable route](https://fpf.tools/C.40:4.2.10)? If each situation admits a route but you cannot tell which to take, [design a probe that leaves a usable route for each possible reply](https://fpf.tools/C.39.INV:4.3.1). If even full knowledge leaves a situation without a route, [work out what operation could connect a reachable start to a feasible finish](https://fpf.tools/C.39.INV:4.4.1). Submit any new Method for admission (A.3.1). Reuse recorded answers under a new order where their validity carries over. Obtain missing grounds where the old order stopped early or the new one changes what is observed.

#### C.24:4.3 - Planning laws

**ATC-1 — Plan the call, not the app.** A plan step selects a Method. A route description, endpoint, service promise, trace row, or response does not become that Method or an actual call.

**ATC-2 — Use the C.19.1 probe for a scale claim or a generality policy.** Plan under the task, budget and guards when no scale claim or generality policy applies. Otherwise establish which scale conclusions are supported, what policy governs the choice and what further comparison or audit the decision requires (C.19.1 §0.4).

A completed comparison of usable responses over the receiving budget range, with uncertainty and applicable floors, may then warrant a bounded preference or `no scale-based preference`. A larger slope alone is insufficient; a generality tie-break needs its separate policy basis.

Keep a `BLP-waiver` separate: it is used only when a declared generality preference would otherwise decide the use, and it records rationale, the admitted review System, the direct waiver-review responsibility or missing governor, and expiry or review.

If comparable evidence is absent, stop the empirical preference; do not invent a slope vector or treat a waiver as evidence.

**ATC-3 — Protect the continuation.** State the ceilings and safety conditions. Before an irreversible call check what it could consume and what must remain. Hold or replan when required grounds are missing. If a limit is breached, stop or replan under the applicable safety rules. Account for actual use at the checkpoint or in the Work record.

**ATC-4 — Keep live-pool exploration declared.** Cite a C.19 `PoolPolicyResult` only while treatment of that still-live pool constrains this plan. Cite its exact `EmitterPolicy` only when the plan uses that profile; then record `explore_share`, including `0` when the current profile explicitly plans none. Do not fabricate either ref after the fixed action or option has made pool treatment irrelevant, and do not silently turn illumination or novelty telemetry into a decision criterion.

**ATC-5 — Follow an answer into use.** For a claim of execution establish the dated call, performer, enacted Method, interval and containing System (A.15.1). To establish use, follow the answer. Who chose the test, representation and rule? Who implemented it in the tool? What ran where? Which answer reached the decision in time? Who applied the rule, assigned the action and carried it out? An unchanged output can hide both use and non-use. Check the active input path and the rule applied ([§5](https://fpf.tools/C.24:5)). For replay retain the relevant plan, budget change, permitted inputs and outputs, description edition and G.6 trace reference. A trace alone cannot establish these facts.

**ATC-6 — Add assurance only for a named use.** When a planning or rollout decision depends on assurance, name the target claim and use, then cite the B.3 result with its basis, disposition, limits, and reopen condition. No policy label or confidence level substitutes for that result.

**ATC-7 — Bind vendor routes to the selected Method.** Use the edition-specific description in §4.0. If there is an executable adapter, distinguish it from its Method, description, implementing System and any performed Work. A profile, adapter or F.9 Bridge cannot supply the binding. Cite a Bridge only where its relation obtains.

#### C.24:4.4 - Policy and comparison branches

Include all and only the constraints still in force. Check that the route can meet them together:

```text
CallPlan optional branch fields:
  poolPolicyResultRef?             # C.19; only while live-pool treatment still matters
  emitterPolicyRef?                # C.19; only when this exact versioned profile is used
  scaleClaimProbeResultRef?        # C.19.1 conclusions
  scaleComparisonResultRef?        # only when the probe selected a bounded comparison
  scaleAuditResultRef?             # only when the probe selected a full Scale-Audit
  blpLocalPolicyRef?               # C.19.1 local policy or analogy, not empirical evidence
  blpWaiverRef?                    # separate from the comparison result
  explore_share?                   # only with the applicable C.19 branch
  risk_bound
  cost_ceiling
  time_ceiling
  stop_conditions
  tie_breakers?
  comparison_tolerances?
  assuranceResultRef?              # only for a named assurance use
```

Each comparison tolerance names its characteristic, bearer, scale, evidence basis, and window. Graduation, rollout, or widening uses a condition defined by the cited result or direct domain pattern.

Plan-local ceilings and stop conditions need no policy object. If another domain constraint is current, give its field the result-kind name and cite its defining pattern; do not put it in a catch-all constraint ref.

When a condition relies on assurance, cite the exact B.3 result and its supported scope; no universal assurance level is inherited from C.19.

#### C.24:4.5 - Causal action-use field

Add the causal field only for a named causal use in which the planned calls are intended to observe, intervene, collect counterfactual-rung evidence, simulate for a causal claim, condition a counterfactual policy, or evaluate a policy causally:

```text
CallPlan.causalActionUseSpec?:
  causalUseQuestionRef: CausalUseQuestionRef
  targetCausalityLadderRung: CausalityLadderRung
  causalUseClaimKind: CausalUseClaimKind
  causalActionPolicyClass?: CausalActionPolicyClass
  causalEvidenceDesignRef?
  causalSupportComponentRefs?
  causalUseSupportResultRef?: CausalUseSupportResultRef
  supportedUse
  unsupportedUse
```

The field states the planned causal use and any support already consumed. It does not estimate an effect, prove identification, certify fairness, or turn simulation output into realized counterfactual evidence. Use `C.28` for those support questions.

#### C.24:4.6 - Public quick card

Recover what fixes the action. Work back from what must reach the recipient to admitted Methods and their inputs. Then follow each possible outcome forward. Check that the chooser can tell which call to make in time and that the earlier calls leave the means to finish (§4.1). Identify who can proceed, replan or stop.

An existing plan in ordinary prose can suffice. Include material dependencies, concurrency, budgets, guards and the next action. Bind a route description under ATC-7 when needed. Add policy, assurance, causal-use or provenance references only for the uses in §§4.3–4.5.

#### C.24:4.7 - Closure and worked cases

When asked for a plan, return a `CallPlan` with an order and budgeted route that can complete the specified action within its applicable limits, or report what prevents you from offering one (§4.1). After a bounded route probe, state in the `CheckpointReturn` whether to probe again, stop, use a previously adopted route whose conditions now hold, or seek the still-required adoption decision. Identify any separate decision needed to leave the probe under §4.2. When the action reopens, return to the commission or the corresponding domain prescription, A.15.7 or C.11 decision. Use the applicable neighbouring pattern when pool treatment, selector declaration, readiness, execution or publication becomes the question.

