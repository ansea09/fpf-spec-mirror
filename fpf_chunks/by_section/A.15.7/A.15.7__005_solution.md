---
chunk_kind: "child"
pattern_id: "A.15.7"
pattern_title: "Situation-Responsive Work Steering and Next-Action Selection"
section_id: "A.15.7:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.7/A.15.7__005_solution.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "A.15.7 — Situation-Responsive Work Steering and Next-Action Selection"
  - "A.15.7:4 — Solution"
line_start: 34292
line_end: 34378
dependencies:
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.15.6"
  - "A.19"
  - "A.3.1"
  - "B.1.5"
  - "C.11"
  - "C.18"
  - "C.24"
  - "F.6"
  - "G.11"
keywords:
---

### A.15.7:4 - Solution

Use the following steering Method. Keep the answer as small as the current decision permits, and stop as soon as a result or blocker is available.

#### A.15.7:4.1 - Keep the two Method positions distinct

The **domain Method** is the reusable way whose current enactment is being steered. It states the applicable way of doing, participant meanings, intended result or preserved condition, allowed variation, and stops.

The **steering Method** supplied here uses current facts to choose one next action within those limits.

One Work can enact both Methods. Establish the actual performer under A.13 and admit the dated Work under A.15.1. Ground each `enactsMethod` relation separately. For assignment attribution see step 1. If the choice itself merits an account as smaller Work, establish its performer, occurrence and any relation to the larger Work.

To claim that the domain Method includes this steering Method, establish both identities and the composition relation under A.3.1 and B.1.5 or another applicable rule. Composition leaves actual enactment open. Reading a description, following a plan or receiving advice alone establishes none of these relations.

#### A.15.7:4.2 - Run the seven-step steering Method

1. **Identify the ongoing Work.** Which performance needs a decision? For a Work claim apply A.15.1:4.1, including common construction and each performer's A.13 core. Establish domain-Method enactment as in §4.1.

   For attribution under a particular assignment apply F.6 separately. It presupposes both performer and assignment. If attribution fails, retain independently established Work. Recheck any challenged admission premise and its consequences.

   If Work has yet to begin, use A.15.2 for intentions, A.15.5 for readiness or C.11 for a known chooser comparing a formed `OptionSet`. Stop here. After completion identify any later Work separately (A.15.6:4.6).
2. **Use only action-guiding information about current facts.** Name the relevant observation, participant response, available material, resource or safety limit, commitment, case fact, or time pressure. Recover the source and time conditions that can change its use. A missing timestamp or the age of a record alone does not defeat applicable information.

   When a changed condition or missing required support defeats a relied-on claim, retain the other qualified information and name the affected limit. Use `C.11.DUA` to compare a feasible, timely refresh with a supported narrower action, the declared safe fallback or stopping. Obtain the needed evidence for the selected use; do not act on an unsupported premise because refresh is costly.

   An observation sentence suffices for a directly checkable cue.
3. **Recover both Method positions.** What does the domain Method allow or require? Where must you stop? What do you use to choose within those limits? Draw on descriptions, plans, policies, scores, case models, recommendations or displays for the information they supply. Add the §4.1 account of co-enactment or composition only when claiming or relying on it.
4. **Which actions must you consider?** Keep to actions the domain Method and current constraints allow. If the Method requires one action and no material choice remains, skip comparison. Check that the work can be allocated and performed in time, including any joint action or later appointment (step 6). Respect the Method’s stops. If one workable response suffices, you can stop looking as soon as you establish one. To recommend it as the best, account for the alternatives you leave out (`C.11:4.2`).

   **Could the list itself guide the choice?** Before dropping an unused offer, ask how it got on the list. Could two cases that led to different actions now give the chooser the same list?

   Suppose one decision settles the matter. Group the cases by the revised list and everything else the chooser can tell in time. To reproduce the old choices, apply the old rule to the original inputs. For every case in a group the old rule must select the same action, and it must still be available (C.29.1:4.4). To guarantee a result, any action that works throughout the group will do. Check every group. If a group has no common action, can you devise one? Could you split the group so each part admits a common response and signal the part in time?

   **How many different messages will we need?** Ask what the recipient must still be able to report as well as do. For finitely many possible cases and actions, use complete lists of feasible actions that would secure the result in each case. An empty list rules out a guarantee. Suppose the sender knows the case and can choose and reliably send any agreed value before the choice. The recipient can apply any agreed rule in time. With no other clues, find the fewest actions that together cover all cases. A feasible cover gives an upper bound. Cases with pairwise disjoint lists give a lower bound. If the bounds meet, stop. Each message value can select only one action. Conversely, the sender can name a suitable action from that cover (C.39:4.3.4).

   If the recipient must also recover a fixed earlier answer for each case, group cases by that answer. Let `k(g)` be the minimum number of actions covering group `g`.

   * From the message alone, the recipient needs the **sum of the minima** `Σ_g k(g)`. Different answers require disjoint sets of values. Send the answer together with the local action number.
   * If the recipient already knows the answer and nothing else about the case, the **largest minimum** `max_g k(g)` suffices and is necessary. Reuse the numbers in each group. Any smaller range fails in a group that needs that many actions.

   With one value, the recipient can act without a signal. Check against the actual means of signalling. What will the rule in use choose, and will it work in time (§5.5)?

   When further candidate development is needed to make a supported choice, use a subject-specific generation Method; use `C.18` only when an open-ended candidate archive and front are needed.

   When the obstacle is a known constraint or missing required ground, resolve that question under its rule or stop; see step 6 and section 4.3. Do not hide invention inside choice.
5. **Use the lightest choice mode.** State the cue, comparison, quick forecast, value concern, or mandatory criterion that can change the answer. A reliable cue may support a familiar response after an applicability and consequence check. A claim that it is better than alternatives additionally needs the comparison rule and basis that establish that claim.

   An unfamiliar or consequential case may require diagnosis, adaptation, or a quick mental or physical forecast.

   When several live alternatives require comparison, pass the chooser, current `OptionSet` and comparison basis to `C.11`. Include an inquiry question only when it is live under C.11's conditions; an already supported choice needs no invented probe or omission account.
6. **Keep choosing, authority, and acting separate.** Identify who makes the decision. For the selected action, establish any constraints on who may or can perform it. A decision can appoint a performer, authorize joint performance or leave allocation to a later choice. If timely availability is part of the promise, give grounds that such an allocation can work in time. If the choice depends on permission, responsibility, commitment, capability, or authority, establish that relation instead of inferring it from a system-role label or recommendation score.

   **By when must someone know who will act?** Work back from the last moment the action can start. Allow for preparation and any earlier deadline for reserving a performer. What will the chooser know by the time the choice must be made? Which performers could still take it on, with the necessary authority, access and time? If the choice must cover several possibilities still open then, find an allocation that works across them (C.39:4.3.4). If acting together is allowed, check that the participants can make their contributions together in time.

   For example, a disputed reading came from one of two labs. Only the originating lab’s reviewer can check the record in time, and only with a booking. The dispatcher may book one reviewer. If either can then finish in time and the dispatcher learns the origin in time to book, one booking suffices. If the origin becomes known only after booking closes, neither single reservation guarantees review. Seek earlier notice or permission to book both. Even with both booked, allow time to route and complete the review once the origin is known. If neither arrangement works, reconsider the promise.

   In general, seek a missing fact from a suitable source. Where a condition fails, consider a permitted repair. In either case use a supported alternative or stop if necessary. Establish any obligation for another System to supply the information or repair independently.
7. **Return the supported answer and its continuation conditions.** When an action is selected, state the action, its grounds, any performer already chosen and any allocation still to be made under the decision. Include the stop, fallback, observation or return conditions the receiving use needs. If no action can yet be supported, state the blocker and the supported return or stop.

   If the choice revises a `U.WorkPlan`'s intended-work content, update that plan separately under `A.15.2`.

   If the receiving claim needs a distinct Work occurrence for the performed action, follow step 1 for its performer and independent admission; add F.6 only for assignment-bound attribution. Otherwise retain the action and observation at the current Work grain. Ground any asserted operation application separately.

   Use any resulting observation that bears on a subsequent choice. If it challenges an earlier Method-enactment or Work claim, recheck that claim and its dependents as in step 1; correct or retract the claim when the new grounds refute it. Preserve the actual performance history.

#### A.15.7:4.3 - Select the branch

| Situation | What to use now | Result and stop |
| --- | --- | --- |
| The domain Method already requires one action | Skip comparison. Check timely allocation and performance under step 6. | Follow the Method or its selected description with its existing stop. |
| One familiar live cue points to one response and a quick consequence check passes | Use the recognition branch in this pattern. | The decision, its live cue, any performer condition and any stop or feedback condition needed for the continuation. |
| Several admissible actions remain and comparison can change the choice | Use `C.11`. Add `A.19` kernels only when their comparison or selection result matters. | For an action selected under the applicable constraints, return to §4.2 steps 6–7 to establish who will act or how that choice can be made later, and what feedback is needed. If the task accepts a set, distinguish ties, incomparability and uncertain comparisons and identify who may choose an action. If a single choice is still open, state what would settle it and who can decide. Follow any next question named in the `ChoiceResult`. |
| Adequate action candidates need to be developed | Use a subject-specific generation Method; use `C.18` only for an open-ended archive/front question. | New candidates or a failure to generate; no premature choice. |
| The action is fixed but calls to tools or services must be planned | Use `C.24`. | A call plan and checkpoint return; the call plan is not the underlying choice. |
| A changed condition or missing required support defeats an action-guiding claim | Keep the other qualified information; compare feasible, worthwhile refresh with a supported narrower action, the named safe fallback or stopping under §4.2. | Qualified information supports the selected continuation, with the affected limit stated. Age or a missing administrative time field alone does not invalidate an applicable claim. |
| A required safety, authority, capability, applicability, or current-Work condition is unresolved or fails | Use the pattern that defines or tests that condition—for example, `A.2.2` for capability, `A.15.1` for performed Work, and `A.15.5` only for work-entry readiness; keep safety, authority, and applicability with the pattern that defines them. | Retain the supported result: if a needed fact is unknown, name the gap; if the applicable test fails, name the failed condition. Obtain a needed basis, make a permitted repair, choose a supported alternative, or stop. An unresolved or failed condition does not establish action, permission, capability, Work, or a Method change. |

A current account may treat an unexamined outcome or recurring adjustment as ordinary, so that no question enters this choice. `B.5.PI` uses a selected demonstration, handover or other ordinary work occasion to compare a result with its use and develop a question or retain an early cue. It requires access and attention, not a prior diagnosis. Use it when that contribution is needed; ordinary next-action selection does not require auditing every action.

When an available method repeatedly goes unconsidered at a relevant moment, use `A.15.11` to connect it with an occasion in the work. This can make a useful candidate available to step 4; the current constraints determine which actions are admissible.

#### A.15.7:4.4 - Keep the first result light

For a reversible local choice give the action, its grounds and stop, and who will act or how to assign the work in time. For the DJ in §5, “Choose track B. It keeps the promised genre and its beat matches the dancers’ pulse. If the decks drift apart before the change, hold the loop.”

When a current or later use needs an identified claim-bearing episteme, reuse a sufficient one or identify one under `C.2.1`. State the decision or observation it concerns and the distinctions on which that use relies. Arrange durable access when later reliance requires it.

