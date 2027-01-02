---
chunk_kind: "child"
pattern_id: "C.26.3.OR"
pattern_title: "Choose Observations and Responses within a Shared Reserve"
section_id: "C.26.3.OR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.3.OR/C.26.3.OR__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.26.3.OR — Choose Observations and Responses within a Shared Reserve"
  - "C.26.3.OR:4 — Solution"
line_start: 76811
line_end: 76924
dependencies:
  - "C.26.3"
  - "C.27.RTA"
  - "C.32.LCA"
  - "C.39"
  - "C.44"
keywords:
---

### C.26.3.OR:4 - Solution

*What must still be possible when we know more? → What must we commit before we know it? → What could we do on the evidence we already have? → How much would that leave for finding out? → Which distinction could we get to whom by then? → What would we still be able to do together, even if no answer came? → Where would a different preparation change the choice?*

#### C.26.3.OR:4.1 - What draws on the same reserve?

What must someone be able to obtain or do, and by when? If a service has to continue or resume, what would the user lose if it stopped? What would let them carry on? Include any commitments that still stand even if the user could manage another way. Trace each way of securing the result back through response, decision, receipt, observation and preparation. Mark what else must continue and how long each use lasts. Include the means of recognising a situation and choosing and carrying out the response. Identify who can authorise each step. A response may itself be a plan for further work. Check that its later choices can be made on evidence available then.

**When can we use the same unit again?** For a stock with fixed flows, follow withdrawals and usable returns in order. The initial stock must cover the largest cumulative excess of withdrawals over returns, including any amount that must still be on hand then. For reusable capacity, count everything occupied at the same time, through release. With interchangeable units, known periods of use and no other restrictions, their peak simultaneous demand suffices. At each start enough free units remain because the new total fits. For a deadline, follow the actual sequence and overlap of activities. Check the order at a shared endpoint. If work can move, choose a feasible schedule before using its peak. If location, qualification or several resources matter, [assign the resources together](https://fpf.tools/C.32.MWA.PP:4.7.3) to one feasible schedule. Could the same person or unit be due in two places at once?

**What can be prepared once?** Fix one attainable preparation across all situations still possible when we commit to it. Include its cost. Which observations, messages and responses does it leave open? Compare preparations by the work each can support all the way through. Keep required checks, and include a plan without optional checks. See [§5.1](https://fpf.tools/C.26.3.OR:5.1).

The following calculations seek a guarantee. For the searches use finite lists of choices and possible situations. Before relying on a minimum, check that a plan can actually work at that amount. Assume extra capacity may be left unused. A bound on demand can establish sufficiency. To claim necessity show why the demand cannot be avoided. If the assignment permits risk, use its criterion and [assess the consequences](https://fpf.tools/C.11.DUA:4.2). Failure of a guarantee leaves that comparison open.

#### C.26.3.OR:4.2 - What can we still do on this report?

Start with one decision maker. Fix one feasible way to obtain the reports and any other evidence. For each report, collect the situations still possible on **everything** the decision maker could obtain together that way and be allowed to use in time. Charge the observations against the same reserve (§4.1). For a collective decision, trace which observations can enter it (§4.5). Include an absent or delayed report if it can occur. A response must work throughout the group. Exclude it if any member rules it out on grounds other than capacity. If none remain, find a way to divide the group or change what we can do.

**How much does one response take?** Choose one limiting resource and measure it in the same units throughout. For one situation s, follow the proposed response d through completion. Use §4.1 to find the least amount that would suffice for that response. Call it c(d,s). If a response lets the operator choose a schedule, when can they tell which schedule to use?

Keep the choices together that the operator must settle on the same evidence. If two situations call for different schedules, pricing the cheapest schedule in each can understate the reserve. Try each schedule as a distinct response when it must be fixed now. When later evidence can guide the work, price a plan that specifies how to use that evidence (§4.7). Count what that same plan takes in each situation. Include any further choices the user is entitled to make.

For a group G of situations the operator still cannot tell apart, take each response in turn. The largest amount it needs within G covers that response. Anything less leaves at least one situation uncovered. Choose a response whose largest amount is least. With the same reserve left in every situation this gives

    R(G) = min over remaining d of max over s in G of c(d,s).

Keep a response attaining the minimum for each report. The largest R among possible reports suffices: follow those instructions. Less fails for at least one report since every response then fails somewhere in its group. This assumes the instructions can be prepared together. A different installation for each report may be too late ([§5.1](https://fpf.tools/C.26.3.OR:5.1)).

**Does the remainder vary?** Start again with all responses allowed on other grounds. Use the actual remainder r(s) in each situation. If the decision maker can tell how much remains in time, include that knowledge before grouping. Retain a response d just when c(d,s) ≤ r(s) throughout the group. Comparing the largest demand with the smallest remainder can combine different situations. When availability changes during the response, check demand against availability at each use in the same situation.

**How much more would let us proceed?** Suppose an extra unit secured in advance adds one usable unit throughout, changing nothing else. For each response use its largest positive shortfall, or zero if none, over the course of each situation. Apply the calculation for R to those shortfalls. The largest of these minimum additions across reports gives the least extra provision because the same addition can cover whichever situation arises. Include shortfalls incurred before the report. If there is no admissible response even with unrestricted capacity, extra units alone cannot help.

#### C.26.3.OR:4.3 - Which checks must we make?

Suppose we can select a set of checks before work starts. For each possible situation each check supplies the same definite reading in time whichever other checks we select. Which checks we select affects only what we learn and how much of a single reserve B we tie up. Each set has a known total cost t, the same across situations, held throughout the response. The costs need not add. Use the same preparation, possible situations, other information, available responses and resource use of each response in the comparison. Check that any choices you make separately for the different reports can be combined in one set of instructions (§4.2). If choices across reports are linked, compare whole plans (§4.7). A plan can fail without any one group lacking a response. Apply step 3 only to a group for which no response fits, even considered on its own.

Start with a group G still indistinguishable without optional checks. **To leave it together we can spend at most B − R(G) on all checks combined.** Even an expense incurred to resolve a different group draws on this allowance. At equality we can still use the retained response if the group remains intact and no other situations join it. If R(G) exceeds B or there is no common response, some members must be told apart even if observation is free. A single situation that cannot be served with B already defeats this preparation.

**Find the least expense on checks that lets us finish.**

1. For each group that has to be split, list all checks whose readings differ within it. We need at least one from each list. One check may meet several needs. An empty required list leaves no solution among the sets subject to it.
2. Try the allowed sets in order of increasing t, skipping those that cost more than B or miss a required list. For each set form the new groups and apply §4.2 with B − t left. If it works, keep the checks and the responses.
3. If the set fails, find a group that no remaining response can serve within the reserve. If every group has a response but the choices cannot be made together, turn to §4.7. Any set costing as much or more leaves at most the same reserve for action. If its readings still leave that group together, even within a larger group, any response that served the larger group would have served this one. So such a set must separate some members. Add the list of checks that do and choose afresh. Allow replacements. A different check can split several of the groups at once. Keep the lists of alternatives, even for a group that a previous set split successfully.

Each failure rules out that set without discarding a feasible one. A complete finite search therefore either finds a least-cost set or establishes that none fits. If we work out of price order, keep the spending limit with each group. Require a split only where the proposed charge exceeds that limit or no common response exists. A less expensive set might keep the group together and pay for the common response. Rebuild the groups from the new reports to see which other situations would then share that response. To claim a minimum after finding a solution, still rule out every cheaper alternative. To tell whether a particular check is indispensable, exclude it and repeat for the required expense limit. Finding it in one cheapest set does not answer that question.

For the **least total provision**, compare each set's cost plus the largest R for its reports, if the charge is the only prior use. Where earlier demand could set a higher limit, compare the amounts needed through the whole preparation and response (§§4.1–2). A more expensive check can reduce this total. See [§5.1](https://fpf.tools/C.26.3.OR:5.1) and [§5.2](https://fpf.tools/C.26.3.OR:5.2). For evidence arriving over time use §4.4.1. For a check that changes later possibilities use §4.7.

#### C.26.3.OR:4.4 - How long can we wait and still afford the response?

Fix how we watch until we respond. One operator remembers all the evidence, can decide at any of the agreed times and responds once. Evidence available at the decision can be used immediately. For this calculation and §4.4.1 the operator is free to decide on each distinguishable history whether to wait or which response to use. If a rule or the equipment links these decisions across histories, compare the permitted plans as wholes (§4.7). Fix a finite set of possible courses, responses and decision times here. Trace each possible course as if the operator kept waiting. Include timing and informative silence. At each decision time take each response still possible. Work out how much of the reserve it would use on each course, including any use before the decision. Cover every continuation the response must handle. Include continuing unchanged as a final response where it suffices.

**What is the least initial reserve?** Assume any larger reserve also works and changes neither the evidence nor the choices. Use [§4.1](https://fpf.tools/C.26.3.OR:4.1) to include waiting, watching, responding and completing the work. Exclude responses that would breach a condition even with enough reserve, including breaches while waiting.

1. Group the courses by what the operator would know at that time. Use the answers that would actually reach the operator, including any loss of timing or detail. If a source reports only whether a fault was detected, all the faults that would give the same answer stay together unless another timely observation distinguishes them. For each response possible throughout a group, find the largest amount it would take on any course in the group. Mark that time for the group with the smallest such amount and retain a response that achieves it. Leave it blank if none works.
2. On each course take the **smallest** of its marks. A course with none defeats the proposal. Take the **largest** of the resulting amounts over the courses.
3. With that reserve, use the response at the first mark we can afford. Each course must reach such a mark unless we have acted already. That mark covers the wait too.

**Why may we minimise separately along each course now?** At each time we priced a response that works throughout the group the operator can identify then. Different groups can use different responses. The operator can therefore recognise an affordable opportunity from the evidence so far. The operator need never identify the cheapest time on the course. Wherever we actually respond, all the courses still indistinguishable would have led to the same earlier decisions to wait. The response must work on all of them. It needs at least the mark there. On the course with the largest minimum no smaller reserve can work. Requiring one fixed time in advance could instead rule out an affordable arrangement ([§5.2](https://fpf.tools/C.26.3.OR:5.2)).

**How long can we wait with the reserve we have?** On a finite schedule, ask at each decision whether every course still possible has a later mark we can afford. If so, we can wait. Those later times may differ. If any course has its last affordable mark now, use the response for the whole group now. If any course has no affordable mark left, we cannot guarantee the result. Count continuing unchanged as a final response only where it works for the group. This rule preserves a way to finish after each wait. A later mark already covers every course we would still be unable to distinguish then, including the cost of waiting ([C.43 §4.6](https://fpf.tools/C.43:4.6)).

For a response time fixed in advance, require an affordable mark at that time on every course. A completion deadline alone permits earlier responses at otherwise admissible marks. Keep only marks that leave time to finish. Exclude equality at a strict limit. If our choices change the later observations or available actions, use §4.7.

If a warning service holds a constant amount of capacity throughout, first omit that charge but use exactly the evidence the service would supply. Subtract the least reserve for the rest of the work from the available reserve. The difference is the most the service can tie up. A negative difference rules it out even for free. When capacity returns during the work, include its real periods of use instead.

##### C.26.3.OR:4.4.1 - Which sources could give us a usable occasion?

Combine §4.3 with §4.4. Each selected source now supplies a specified history of readings and times on each course. Retain the assumptions that selection is made in advance and affects only evidence and the fixed charge. Allow absence of a reading to distinguish courses only when recognisable by the decision time.

For one proposed charge, subtract it from the reserve. List on each course every pair of time and response that works on that course with what remains. Take one such pair. **Try that response at the same time on each other course. Set aside the courses on which it still works in time, with the means left and within the commitments and permissions that apply. Of the rest, keep those that match the operator’s ordinary evidence up to that time.** For each of them list the sources that could distinguish it from the course in hand by then. Use the history up to the decision, including anything the operator can still remember.

* To make this pair usable we must select a source from every one of its lists. If there are no rivals to exclude, no extra source is needed for that pair.
* We need one usable pair per course. Try the other pairs before abandoning a course. The **same set of sources** must do the job on all courses and have the proposed total charge.

The lists exclude exactly the courses that would prevent a common response at that time. The first affordable common response therefore works, and every successful rule supplies such a pair on each course, by §4.4. Try the attainable charges in increasing order to minimise the amount tied up in sources. If the opportunities shrink, recalculate the lists. A late observation can still serve a later choice after it has lost its value for the first one ([§5.2](https://fpf.tools/C.26.3.OR:5.2)).

#### C.26.3.OR:4.5 - Who needs to learn the difference?

First suppose several participants each choose once without further exchange. Fix what each will know at that choice. In thought pool their reports instantly and for free, keeping the same means and obligations. If a single chooser could imitate the team, the least reserve for that chooser is a lower bound. **Can the team attain it?**

In each situation retain every combination of actions that meets the conditions within the proposed reserve. Include combinations costing more than the cheapest. They may let someone act alike across several situations. Link a participant's choices wherever that participant has identical evidence. Can we select one combination per situation while keeping the linked choices identical?

* A successful selection gives [local instructions](https://fpf.tools/C.32.LCA:4.4) because each participant has a single action for each reading. Conversely their instructions must supply such a selection. Include whatever limits the participants' ability to implement the instructions.
* To find the least capacity for action at fixed information, try the amounts at which another combination becomes available in some situation. No list changes between these amounts. If the links still prevent a selection when every otherwise feasible combination is available, extra capacity alone cannot help.

**Work back to an observation and its recipient.** Keep the proposed reserve. Start afresh with the combinations for each situation, before tying any decisions together. An empty list means more information alone will not do. Otherwise restore all the links. If they prevent a selection, try removing them one by one. Leave one out whenever the remaining links still prevent a selection. Each kept link is essential to the conflict left at the end: without it a selection was already possible with at least those other links in force.

Any new arrangement with the same situations, actions, costs and obligations but **no more capacity left for action** must break at least one link in that conflict. Otherwise the conflict remains. For each link ask which check would let **that participant** distinguish the two situations by the decision. A call to somebody else can help only if it also changes what reaches the choice or what can be done. If a cheaper check could free enough capacity for a different combination, try that too.

For a finite menu of checks as in §4.3, now with specified recipients, use this conflict to guide the search. List the checks that would break any of its links. Require a member of that list from each remaining set at least as costly, just as for a required split. This step assumes each selected check adds its own readings to the recipient's information alongside the other readings. Rebuild all the links on the new evidence and use the actual remainder. Another conflict may survive. [§5.3](https://fpf.tools/C.26.3.OR:5.3) shows why a report that settles the matter for a supervisor may be useless to the team.

The search gives **one** rule. If the participants must be free to choose among several actions independently, check every combination left to them in each situation. When their decisions include when to start, link the choices to wait as well as the responses, on histories still possible at those choices (§4.7).

#### C.26.3.OR:4.6 - Can the observer afford to call and act?

One participant can send a message before another decides. The sender also acts, choosing the message and action on the same local evidence. The recipient has a reading of their own that the sender may lack. Include what the recipient could learn from the time or cost of contact. If no call has arrived by the decision, keep every situation compatible with that absence, including late or lost calls where possible. Treat absence as a decision to keep silent only if the recipient can rule out late or lost calls and other reasons for not hearing from the sender. Even when the reason is unknown, exclude every situation in which a call would certainly have arrived by now. Choose a response that works for all the rest.

1. Try one set of instructions for the recipient: what to do on each possible combination of message received and local evidence. Hold that rule fixed.
2. For one sender reading try each **pair** of message and local action in every situation compatible with that reading. Follow what the recipient would actually learn and do, including every allowed delivery outcome. Exclude the pair on any breach of the other conditions. Otherwise take the largest reserve required for sensing, contact, both actions and continuation. Count simultaneous use (§4.1).
3. Keep a least demanding pair for each sender reading. If any reading has none, discard these instructions. Otherwise take the largest amount of reserve needed by any of the retained pairs. Minimise that amount over the possible sets of instructions.

The sender can use the retained pair without knowing the recipient’s reading. Conversely, any successful arrangement supplies one such set of instructions and one such pair per sender reading. Neither can beat the corresponding minimum. This assumes the pair for each sender reading can be chosen independently once the recipient's rule is fixed. Where preparation or obligations tie these choices across readings, compare only whole compatible assignments. If sending can depend on an action chosen freely, preserve that freedom and check delivery for every allowed choice. See [§5.4](https://fpf.tools/C.26.3.OR:5.4).

#### C.26.3.OR:4.7 - What if the next observation depends on what we do?

Start at the first consequential difference, including [notice of the proposed check](https://fpf.tools/C.26.1:4.4). Derive the observations and remaining actions after each permissible choice. Use the state the check leaves, including effects on other work, reporting and who may act. If that effect is uncertain, group the possible continuations at each decision by what the participant making it can then distinguish. A handover may bring previously distinguished cases together again. Do not assume that adding a check preserves what we could learn or do without it.

**In a finite decision tree with one chooser who retains all earlier observations and choices**, work back from acceptable completed courses. After the same observed history retain a move exactly when it meets the immediate conditions throughout the group and leaves a way through after every possible next observation, including no news. Retain all such moves until any earlier commitments are settled. A retained first move with the selected continuations gives a rule to follow. Where no move survives, every possible first choice fails immediately or leaves some observation without a workable continuation. This argument uses the freedom to choose continuations independently after distinguishable histories.

**If choices remain linked**, try complete local rules. Include the choice to check, wait, call or stop. At each reached decision use the same instruction wherever the same participant cannot tell the histories apart. Carry each candidate rule forward from all allowed starts under all allowed disturbances. Check deadlines and availability throughout. Avoid imposing choices from a branch the rule itself prevents. If another participant has the right to keep that branch open, include it. With finite histories, actions and participants, trying every admissible assignment covers every such rule. For larger problems a working rule can settle feasibility without settling a minimum.

**Return to the work.** State what to prepare, who will learn what by when, how to act and what will remain for the next obligation. Confirm that the means, attention, permissions and reporting rule are actually available together. A change to any of them can bring back a case the instructions cannot handle. To establish what happened, [follow the information into the decision](https://fpf.tools/C.26.2:4.3.1). To preserve the option of revising it, check what evidence the successor could still obtain ([§5.5](https://fpf.tools/C.26.3.OR:5.5)).

