---
chunk_kind: "child"
pattern_id: "C.39.WI"
pattern_title: "Discover Worthwhile Method Improvements"
section_id: "C.39.WI:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.WI/C.39.WI__005_solution.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.39.WI — Discover Worthwhile Method Improvements"
  - "C.39.WI:4 — Solution"
line_start: 100958
line_end: 101147
dependencies:
  - "C.11.DUA"
  - "C.11.MV"
  - "C.39"
  - "C.39.MF"
  - "C.40.NP"
keywords:
---

### C.39.WI:4 - Solution

Discover a consequential limitation from work, estimate its relevant consequences, distinguish what needs to change, and compare feasible remedies with the current arrangement. Develop and use the selected contribution, then return what happened to the next choice. These operations can use existing results and return to one another; they are not a compulsory cycle after every task.

#### C.39.WI:4.1 - Find consequential work from the current position

Start with a decision or result you have, or one still needed. Who depends on it and what do they do next? If work never began, ask what they would do with the result and what held up the start. Where must people reconstruct the way of working, find missing inputs, wait, negotiate incompatible commitments, check and repair? On an undertaking that occurs only once, look inside it for an operation people have to repeat. At either scale ask what useful work could be done with the same means.

Look beyond reported failures. Examine a successful result whose preparation or support remains expensive, a recurring difficulty treated as normal, and an important contribution nobody can yet obtain. The last case may have no hours recorded because the work was abandoned or never attempted. State that opportunity and its basis; do not assign it an invented cost.

Recover the affected work population and horizon. For a recurring occasion, separate how often the work occurs from how often the difficulty occurs within it. For an uncommon but consequential choice, identify the later work or loss it can influence. Use records of the work, invoices and participants’ accounts. When a change also affects which occasions get reported, look for an independent way to find the work that could have needed help. A sample can reveal a mechanism without establishing its prevalence.

**How much could omissions matter?** If you know the total number of occasions and have distinct, correctly classified findings for some, count the observed occurrences of the difficulty. When each occasion counts at most once, the total lies between that count and the count plus the number unexamined. Both ends are possible if nothing constrains the missing cases. To compare the rates for two periods, divide the bounds by the respective positive population sizes. Subtract the earlier upper rate from the later lower one and the earlier lower rate from the later upper one. Could the sign reverse? Where the same omissions or obligations link the periods, compare only combinations that could hold together. These are bounds on what happened. Attribution needs further grounds (§§4.4.1, 4.6). See the comparison in §5.4.

To propose an improvement, try tracing a delay to what the next step needs. Who could supply it earlier, or make it unnecessary while meeting the same obligations (§4.4)? Before widening an optional search, consider what looking at work you have missed could reveal. Could it expose a more valuable use of the same means? Compare the potential gain with the cost of finding out (§§4.2–4.5). Stop when the choice is supported and further search would not repay its cost. Complete any separate inquiry due.

#### C.39.WI:4.2 - Make the burden and possible gain comparable

Describe the incumbent and proposed alternatives over the same receiving result and horizon. Retain any material difference in quality, uncertainty, accepted demand, service conditions or participant protection. A cheaper result with a different acceptance boundary is a different offer, not automatically a more efficient way.

For recurring work add the effort of each participant on each occasion, including time spent switching tasks and recovering the work. With uniform participation and effort, multiply the number of occasions by the number of participants and the effort per participant. If larger groups also need longer, multiplying separate averages can understate the effort. For recovery work use the additional effort on each failure. For a forecast, estimate how often failure occurs and how much effort recovery takes under those conditions. Separate roles and use ranges where the choice depends on them. Only part of the total may be avoidable.

Keep distinct:

- human effort, including learning, oversight and work displaced elsewhere;
- elapsed delay and its effect on a commitment or opportunity;
- payments, receipts and investment;
- usable capacity released, including when and for whom it becomes available;
- accepted output, reliability, exposure and other consequential results;
- the future capability or reusable means acquired.

Count each burden once, however many purposes the same work serves (§5.2).

Do not add an opportunity-cost deduction when the comparison already includes the foregone contribution. Distinguish gross work from work added by the change: a new conversation may replace an older meeting.

Trace every claimed gain to its consequence. Released salaried time is not an avoided payment merely because it has a labor rate. It may enable another useful result, protect recovery time or remain unused. Reduced per-use charges or a contract not renewed can change cash even if throughput stays the same. A less burdensome method can be valuable on human grounds without fabricating a monetary return.

**How much of the burden would we have to remove?** Suppose the existing work takes H hours over the chosen period. A change would remove a fraction f of those hours and add C hours of introduction, support and other new work over that period. Make sure the new work is feasible when due. A later saving cannot supply time needed for the first change. On effort alone it breaks even when fH = C. For H > 0 the required fraction is C/H. If even removing every hour the change can affect would save less than C, look elsewhere for a gain. To compare with another feasible change saving S hours net, ask whether fH exceeds C + S. Compare on the same work and period. With variable participation or a later start, find the work the change would reach. Express the fraction and the hours on the same basis. With a known reachable share r, removing a fraction g of the reachable work saves grH hours. For rH > 0, compare g with C/(rH). If rH = 0, there is no saving from that work (§5.2).

Use C.11.DUA for the value and burden of further inquiry and C.11.MV for a consequential Method comparison. OPS.14 supplies an operating financial comparison when that is the current use; the appropriate professional practice supplies other cost, service or risk accounts.

#### C.39.WI:4.3 - Relate local savings to the encompassing work

Identify the whole result whose accepted output, completion time or conditions might change. Ask whether the proposed remedy acts on a currently limiting relation, changes the load reaching it, protects it from rework, or only changes another contribution.

The operating constraint for sustained output, the conditions determining a deadline and the resource-constrained critical chain of a project need not select the same action.

**Would a quicker response be early enough?** Trace the delay from the event through noticing, interpreting, deciding and acting to the first effect the recipient needs. Which waits overlap? Can a change of permission or policy remove a wait? Does an earlier answer leave the recipient able to act earlier?

For a fixed finite network with no cycles, suppose the only restrictions are known durations and required predecessors. Include transfers. All steps are required. Start each as soon as all its predecessors finish. From a common start add durations along each path to the required finish. At every join take the latest arrival. Thus the longest path gives the earliest finish ([C.27.TA §4.4](https://fpf.tools/C.27.TA:4.4)).

If only one step can be shortened, find the longest time A on paths through it and B on paths avoiding it. Cutting its duration by x moves the earliest finish from max(A, B) to max(A − x, B). Without an avoiding path the full cut counts. If an avoiding path exists, finishing by D is possible this way exactly if B ≤ D and you can cut at least max(0, A − D). For several cuts, each path that exceeds D must lose at least its excess. This suffices when the cuts can be achieved together and all other conditions hold. If the change introduces new work or competition for the same resources, recover the feasible schedule first (§5.1).

When accepted demand and a limiting relation are adequately supported, compare the useful effect of relieving it. A faster nonlimiting operation does not by itself increase the whole's output. Do not count extra intermediate products as accepted throughput or remove protective capacity solely because it is not fully occupied.

Also compare consequences that do not require more output: avoided variable charges, a smaller future resource commitment, less rework, safer conditions, lower fatigue-producing load, or a reusable means that makes later change attainable. Obtain the appropriate basis for those consequences. A claim of safer conditions needs its professional grounds; a cost calculation supplies none.

Include what improvement takes from the whole: scarce professional attention, interruption, transition failures, review, qualification, support and displaced delivery. A useful nonconstraint improvement can be postponed, performed by another capable participant or made smaller when its current implementation would displace a more valuable contribution at the constraint. Conversely, an independently attainable saving need not wait for every constraint initiative to finish.

Use OPS.9 when the operating limiting relation is disputed, B.1.5.EW for the relevant encompassing Work, and C.32.MWA.PP when changing the arrangement across performance, provision and development is the live question. Do not impose a throughput model on every purpose. Binding service, authority and protection conditions retain their force even when a proposed alternative has an attractive economic comparison.

#### C.39.WI:4.4 - Distinguish the missing way from missing means and failed use

Before investing in a better way to perform the work, recover why the receiving result needs it. If a simpler contribution could suffice, compare removing or reducing the work or changing the demand that creates it. Preserve the acceptance conditions and obligations; changing a requirement needs its responsible authority.

If the work remains necessary, examine its way and support.

Follow a representative difficulty using the complete available Method and the support available there. Preserve what the practitioner or agent must bring, obtain elsewhere or invent. A plausible description is not performed work; an observed success with expert assistance is not unassisted capability.

Use the distinction that changes the remedy:

| What the work exposes | Candidate contribution |
| --- | --- |
| No adequate obtaining way or a necessary connection is available | Develop or adapt the Method or its relations through C.39. |
| A way is known, but its description does not supply the promised selection, adaptation, joins or reasons | Develop its explanation, preserving a usable whole and direct constituent uses. |
| Adequate content is available but cannot be found or recovered in the receiving conditions | Repair entry, access, representation or retention. |
| The intended performer lacks relevant capability, tools, information, time, assistance or authority | Obtain or change that provision; do not infer a Method defect from its absence. |
| Adequate guidance and means were available, but the action departed from them | Examine the selection and execution conditions, including attention, incentives and competing obligations; repair the supported cause. |
| The result is adequate but a newly feasible way offers a better combination of consequences and burden | Compare the current and new arrangements without first manufacturing a failure. |

Several rows can apply. Ask which condition each proposed change would leave in force. Even after repairing access, check which instruction actually directs the choice (§5.3).

Conversely, a newly available agent can make a professional result obtainable without teaching every recipient its production Method. Preserve an intended human mastery result when that is what the undertaking promises.

For a source or framework adequacy question, recover the source's substantive difficulties, remedies, conditions and constructive organization before distributing them among familiar owners. Compare those contributions with the available explanations and intended reader preparation. Which conclusions and choices can the reader recover from the common explanation? Set the illustrations aside. If the reader still has to invent a connection, work out how the contributions fit. When practitioners choose the combination as a method in its own right, [give the whole its own pattern](https://fpf.tools/E.4.CM:4.5).

**What would reveal a lost contribution?** Derive a test from a distinction the source needs. Find the first decision it changes. Construct situations in the assigned range that look alike under the proposed explanation. Vary the condition the source uses, with its necessary consequences. Can the practitioner still choose or explain what is needed in each? Include a use outside a proposed restriction if the source still covers it. When several responses are allowed, test for a common acceptable one across all situations the practitioner cannot distinguish. Check separately any promise to preserve every option or explain the difference. Restore the missing distinction where the choice is made. [Repeat the comparison](https://fpf.tools/C.39.SQ:4.5) with the old and new accounts (§5.2).

A few successful cases support those cases; they cannot establish that an assigned field or source repertoire is covered. Known constituent Methods also do not settle whether a new domain framework or a better organized explanation would improve use.

C.39.MF resolves the focus when the subject remains ambiguous. Do not turn the table into an obligation to investigate every possible cause. Return the supported remedy or precise unresolved distinction, and preserve unaffected results.

##### C.39.WI:4.4.1 - Repair a failure that survives correction

Use this branch when a consequential failure survives a correction, several results suggest a shared failure of method use, or an earlier repair leaves dependent work relying on a rejected basis. Restore the receiving work by changing the conditions that reproduce the failure and revising the affected results. A known sufficient correction can proceed. Protect a recipient who needs an immediate correction while resolving the remaining question.

The failed use identifies what needs restoration. Evidence about how it was produced, checked and previously repaired selects the intervention. Dependence on the changed basis determines which earlier results need reconsideration.

What happens after the intervention can reopen the explanation or the repair's reach. These connections let a repair finish with a usable result while leaving the cause uncertain. If an explanation is due, say which causes still fit and what could distinguish them. Preserve any evidence the inquiry will need and may retain.

**Recover the episode and the result it had to supply.** Start with what the next participant needed to decide or do, the applicable Method and the condition that was not met. Establish that condition on the receiving practice's grounds. A useful result can be rejected by a mistaken local check; the checking criterion then needs examination.

Follow available evidence from the input and its interpretation through the consequential choice and action to the result and its use. Recover the assignment, material and edition, available support and relevant constraints. A connected account from the performer can locate a missed transition; compare it with the passage, action or result that bears on the claim.

Distinguish an observed operation, a participant's account and an inferred cause.

Opening a document establishes access; a retrospective account from an AI agent does not expose its hidden reasoning.

Keep unavailable history unknown and obtain a comparable present observation when it can distinguish the remedies.

Locate the earliest supported loss while preserving later contributions that remain valid on their own grounds. When the assignment or acceptance criterion is disputed, recover how it was selected and what supported that choice. A sound operation applied later to a narrowed assignment can still leave part of the original work undone.

**Find what directed production, checking and the earlier correction.** Compare the governing operation with the instructions, examples, tool behavior and criteria available at the consequential decision. Trace a contributing input to its maintained source and to the working form used.

A source that permits the wrong move and evidence that this source directed the observed move support different claims; retain that distinction in the diagnosis.

If the result passed a check or returned after repair, include those interactions. Recover what the checker or previous repairer had to establish, the information and feedback they received, the criterion they applied and the relevant condition they changed.

A shared mistaken criterion can direct both production and checking. A corrected source may never reach the working template. A previous intervention may reach its user yet address a different cause.

Ask what would have interrupted the failed transition and whether the earlier correction could provide it under the observed conditions. Before attributing an omission to a performer, establish who was expected to act, on what occasion and with what means. If nobody had the duty, examine the allocation of responsibility. If someone did, investigate what made the omission possible and how the missed action could have affected the result (§5.4).

When repeated authoring and checking share a disputed interpretation, obtain a separately formed account of the original question and relevant subject grounds before supplying that interpretation as the answer. This can reveal an omitted operation or an unjustified criterion.

Verification of a proposed repair then uses the diagnosis and its evidence. Select the needed independence and reader preparation for the judgement being made; a second participant using the same unsupported basis supplies no independent ground.

**Distinguish explanations when the repair or the requested finding depends on the difference.** Use C.28.CM to construct or challenge an unresolved causal account: state the outcome contrast, proposed relations and serious alternatives, then derive what would differ in available evidence or an obtainable case. A missing operation, an unavailable current edition, a contrary criterion and a resource conflict can produce similar omissions while requiring different interventions. Several causes may contribute.

Select further inquiry through C.11.DUA. Existing evidence may settle the choice. A contradiction between an operative criterion and its governing rule can be corrected on substantive grounds while its contribution to past recurrence remains uncertain.

If the surviving accounts support the same sufficient repair, preserve that uncertainty and proceed.

If the repairs conflict, trace the first predicted difference to a record, action or response that could still reveal it. Can you recover it before intervening? [Design a comparison or work out what one repair would have to do in all the remaining situations](https://fpf.tools/C.39.INV:4.3.1). Keep the choice open if neither route settles it. Give priority to explanations that would change the repair.

**Change the contributing condition and make the change usable.** Choose the object of repair from the supported account. Use C.39 for a missing way or explanation; A.15.8.MS for method-use support; and the responsible provider for missing capability, inputs, resources or authority. A.15.10 helps restore lost continuation meaning, and A.15.11 brings an applicable Method into consideration. Use an already sufficient contribution.

Correct a wrong criterion where it is maintained and in the working forms that supply it at the decision. Remove the obsolete instruction when leaving it alongside a reminder would preserve the conflict.

When the criterion is sound, establish whether the performer can use it and whether it actually governs the consequential choice. A performer can demonstrate the operation once the omission has been pointed out. Both a repaired practice and the old practice with that extra prompt can produce this demonstration. At the next ordinary decision, supply the information and authority available there and observe which result gets accepted. A direct demonstration can also suffice: identify a condition the earlier faulty decision required and establish that the changed practice rules out that condition at the relevant point. Receiving the right information still leaves open whether it governs the choice. Preserve the useful operation and change the support its use requires.

When the remedy changes the Method, identify and qualify that change. A.3.1.MI connects introduction with the comparison of delivery, mechanism and context; IS.2 and IS.3 supply diagnosis and strategy within a helping undertaking. Their adequate results can enter this repair without repeating their work.

Choose how to obtain the needed contribution. Qualified provision can supply an immediate result. When human mastery is promised, identify the operation the learner needs to acquire. Choose how this person can learn it and use suitable evidence of their own performance under the intended support. Practice with feedback is one such arrangement.

For an AI system, distinguish changes to instructions, retrieval, external state, tools, an evaluation criterion and model parameters, and obtain the corresponding technical method. E.10.LRN explains why those changes support different learning claims.

Make the corrected contribution obtainable at the relevant occasion, with its needed means and authority.

Select verification that can expose the remaining failure: does the corrected criterion reach the user, is the intended operation performed, or does the proposed cause defeat it? A changed condition is useful when it tests the relation being repaired.

Reuse checks whose grounds apply. Include diagnosis, transition, verification and continuing support in sections 4.2–4.5's comparison.

**Restore dependent work and return what happened.** Start both from the commission and from what was produced. Which proposals, questions or operations could the old criterion have screened out before anyone recorded a decision? Compare what the work required with what reached consideration. Bring omissions back to the choice they could affect. Use the records and participants to follow the changed premise into instructions, judgements and later work. Keep any unresolved cause of an omission open.

Shared wording can locate candidates; their dependence determines inclusion. A sampled failure can expose a cause while leaving the affected population unknown.

Use B.5.RR to revise the affected reasoning. A conclusion may survive on independent grounds, need a weaker or conditional form, or require withdrawal or reconstruction.

Carry each changed result into its receiving use. Correcting a review criterion can require revising both the verdict and the published instruction altered to satisfy it.

Restore every result in the established affected set and identify any unresolved boundary. A newly discovered dependence extends that set; several successful repairs do not settle its unexamined remainder.

Keep source correction, restored outputs, changed ordinary performance and worthwhile effect distinguishable. An actual use establishes the supported performance under its stated conditions.

A claim that the intervention reduced recurrence or improved the encompassing work needs evidence about that consequence, including relevant changes in demand, other causes and added burden. Obtain that evidence when the intended decision or claim requires it.

If use contradicts the proposed explanation, return to the affected relation and preserve repairs and findings whose grounds hold. A sufficient receiving result can close the bounded repair while a further effectiveness question remains open.

#### C.39.WI:4.5 - Choose a worthwhile and attainable contribution

Compare materially different remedies for the same receiving need. Include continuing current practice where admissible; removing or reducing work that the receiving result does not require; a repair or better use of existing means; developing a missing explanation or Method; changing the performance/provision arrangement; and deferral where timing changes the comparison. Include only real alternatives.

Estimate the whole burden of reaching and sustaining the useful result. Include discovery, source recovery, construction, qualification, introduction, learning, coordination, publication where needed, recurring support and later refresh. Compare usable changes with their coupled dependencies. For a change to an explanation count both the cost of putting it into use and maintaining it and any repeated reconstruction it would spare.

Compare expected and adverse consequences at the strength the evidence permits. Use common assumptions for the alternatives. Compare their differences under each credible condition. A high cost for one and a low cost for the other may be impossible together. If the choice reverses, identify what could tell you which conditions apply while you can still act. Where the same choice survives the plausible range, check for any findings or tests still due. Omit optional measurement that adds nothing to the choice, the findings or their grounds. For noncommensurable gains, state the trade-off and the responsible decision instead of hiding it in an arbitrary score.

When a change is worthwhile, choose one whose required conditions can be met when the work needs them. A decision today can secure a later window if there are grounds for relying on the required performers, means and permissions by the relevant dates. Identify who will do the work, who will use its result, what must remain protected and which commitments still depend on confirmation. If the choice is deferred, carry the date or event that calls for a decision in the existing programme or decision account. If a justified upper bound on the gain over the remaining uses falls short of the required return even on the most favourable admissible terms, give the recipient the grounds to stop now.

#### C.39.WI:4.6 - Follow the change into use and renew the search

Develop, introduce and qualify the chosen contribution through the Methods governing its subject. Readable guidance and training can help. To assess recognition, observe what the recipient notices before a prompt. To assess execution, examine the recipient’s or provider’s performance with the intended support. Check the effect and its worth in the receiving work.

Observe the effect at the promised scope, including new burdens and displaced problems. Where possible compare the same unit of effort and the result it buys before, during and after the change. Count the work of obtaining the evidence and any change of behaviour it induces. Fewer reports may mean that fewer problems were noticed (§4.1). A record of compliance can establish use while leaving the effect open (§5.4). Reuse adequate observations. If the reported indicator improves while the result deteriorates, reopen the comparison.

Return a missing operation, explanation, provision or execution mechanism to its supported owner. Keep a successful local remedy local when transfer is unsupported. When a reusable contribution is warranted, carry its reasons, limits and consequential variations into the maintained repertoire. E.4.CM supplies the framework-publication form when a public pattern is the selected receiving product.

Reconsider the next improvement from the changed position. A constraint may have moved; a recurring payment may have disappeared; a previously unavailable agent may change the attainable division of work; or a new practitioner may reveal an explanation gap. C.40.NP develops the next worthwhile problem from an achieved result. An unresolved opportunity can remain in the existing programme with a meaningful reconsideration condition. Adequate ordinary practice can continue without another improvement task.

Fit the recurrence to change in the work, meaningful accumulated loss, an existing planning occasion or a qualified signal. “Continuous” means retaining the capacity to notice and act over time. It does not require a permanent survey, constant monitoring of every method, or a fixed quota of changes.

