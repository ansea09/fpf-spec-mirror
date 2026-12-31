---
chunk_kind: "child"
pattern_id: "C.28.CM"
pattern_title: "Construct and Challenge a Causal Model"
section_id: "C.28.CM:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.CM/C.28.CM__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.28.CM — Construct and Challenge a Causal Model"
  - "C.28.CM:5 — Archetypal Grounding"
line_start: 78158
line_end: 78257
dependencies:
  - "A.15.9"
  - "B.5.2"
  - "B.5.FM"
  - "C.11.DUA"
  - "C.16"
  - "C.27"
  - "C.28"
  - "C.28.IE"
  - "C.28.MR"
  - "C.29"
keywords:
---

### C.28.CM:5 - Archetypal Grounding

The following constructed cases demonstrate reasoning under stated premises. They do not report field effects.

#### C.28.CM:5.1 - Separate an omission, its record and the incident sample

**“Missing information caused the delay.”** An operation can wait for information it needs. Overload can cause both omission and delay. A logging failure can make an available item appear to be missing. Filling a field, changing how the item is supplied, correcting the record and providing a temporary alternative call for different grounds (§§4.1–3).

Four incident tickets mention missing order identifiers after a reporting-template change. A planner asks whether supplying the identifier before import would remove manual matching. All four tickets came from problematic reports; the frequency among all reports is unknown. A particular delivery is a case. To explain a missed deadline we may need its lateness in hours. For the planner’s narrower question we need to know whether matching was necessary.

Choose M for an actually missing identifier and Y for the need to match manually after import under the stated procedure. To use a record of manual work as evidence for Y, check what the automatic join could do and why the operator intervened. X denotes template use and L high process load. One account proposes X → M → Y, with load affecting template deployment and identifier omission. A second account proposes that load produces both missing identifiers and an additional wrong join key K; K causes matching work even after the identifier is supplied. The second account has L → M and L → K → Y without an M → Y mechanism.

These accounts make different conditional predictions. If missing identifiers are the operative joining failure and supplying one changes no other input, supplying it removes that modeled obstacle. If K remains wrong, the same correction leaves the K-related work. A report with its identifier restored but the same failed join can challenge the first account's claim of sufficiency. It does not establish the second account merely by eliminating one rival.

Now recover the observing process. Let R be a log saying the identifier is missing. A logging defect can make R=1 while M=0. Inspecting the submitted report and the importer’s actual inputs can therefore resolve a recording question before further causal research is useful. Check which tickets refer to distinct incidents. A copy adds a report, not an incident.

**Did the two investigations find the same omission (§4.3)?** The incident analyst used “missing” for a warning in the log. The engineer inspected the input at the join. The warning can follow the omission. It cannot have caused the earlier omission. Even with a correct input it might prompt manual work if staff read it before attempting the join. Establish who saw the log and when. If staff could act on the warning, check their response against reports and work records. To test R → Y separately, inspect the procedure in force. It might require manual matching on a warning even when the join was possible. Supplying the identifier and suppressing the warning can now have different consequences.

Let S=1 mean a report entered the incident sample, either because R=1 or because manual matching took too long. Let T be the time spent matching, zero if no matching was done. Compare the need for manual matching under the procedure (Y) with what the records show the operator actually did. Allow for skipped checks and extra work prompted by warnings when tracing their effects on T and then S. Analysing only incidents conditions on the collider in R → S ← T (§4.4). We still need grounds for the number and composition of the reports outside the incident sample, including those without an incident. The four tickets cannot by themselves establish the population association or the effect of correcting identifiers. For a comparison that is due, check which reports it must cover and obtain the missing evidence or identify what remains open. For an optional study, weigh its possible contribution to the explanation or decision against its cost (§4.6). The cause may remain open.

Check which inputs were actually wrong, who saw the warning and how the join was made. Compare the explanations on that evidence. If all still support an affordable temporary manual check, we can protect the work without settling which mechanism operated earlier.

**Onset, persistence and amplification.** Why did a queue form? Why does it persist? How could we shorten it now (§4.1)? A queue first appeared while a specialist was absent. This dates its onset. To decide whether the absence produced the queue, compare the service those arrivals actually received by the time the queue formed with the service they would have received by then under the dispatch rule with the specialist present. If the rule holds requests for a batch, they may have waited even with the specialist on duty. Enough capacity over the whole day could still leave work waiting when several requests arrive together.

After the specialist returns, suppose the backlog is 12 comparable items. Ten items arrive each day. While enough eligible work is waiting, the service uses its capacity of ten completions per day. Under `B(t+1)=max(0,B(t)+A(t)+R(t)−C(t))`, with arrivals A=10, rework R=0 and usable capacity C=10, the backlog stays at 12. Two extra items of rework each day make it grow by two per day under the same conditions. Preventing that rework would stop the growth in this model. To reduce the total backlog to zero, cumulative completions must also cover the initial 12 on top of arrivals and rework. These conclusions about the period after the return can guide action even if the cause of onset is still open.

**What if we add a reviewer?** A publisher can assign one extra reviewer to initial review or to final approval. The reviewer is qualified for both. Compare publication dates, not just the number of people (§4.2). Suppose the issue is ready for approval, waits its turn behind other issues and can be published as soon as approved. New issues join at the back. Initial review already supplies more work than final approval can finish. Faster initial review alone will not advance this issue in the approval queue. If the new reviewer can take the waiting issue now, complete approval earlier and hand it on in time, the very same increase in staff brings publication forward.

Keep the assignment and the handoff in the model. If even the later date meets the promised deadline and these are the only two arrangements, we can answer the deadline question without knowing the assignment. Explaining why this issue waited still requires the actual handoff history.

**Would warning the publisher help?** Staff can revise the plan on seeing a forecast of overload or on hearing of an absence. Among revised plans a missing warning can thus make an absence more likely, even if warnings and absences are independent before selection. In the simplest case revision occurs exactly when either signal arrives, each can arrive alone and the notice arrives exactly when there is an absence. Among revisions without a warning an absence is certain. Among those with a warning it is not. Compare giving and withholding the forecast before revision becomes possible (§4.4).

#### C.28.CM:5.2 - Construct the measurement and device mechanisms separately

An idealized regulated supply has command C=12 volts and a fixed 6-ohm resistive load. Its display reads D=14 volts. The practical question is whether correcting the display can reduce the load current.

Construct separate variables for delivered voltage V, display D and current I (§4.2). Use the load relation I=V/6. Two accounts fit the displayed value:

| Account | Proposed mechanisms | Current implied by the account |
| --- | --- | --- |
| Display bias | V=C; D=V+2. | V=12 and I=2 amperes. |
| Supply offset | V=C+2; D=V. | V=14 and I=7/3 amperes. |

Setting the displayed number to 12 replaces the display mechanism in either model. It leaves V and I unchanged. Changing C to 6 instead gives V=6, I=1 in the first model and V=8, I=4/3 in the second, if the stated offsets and load relation remain valid. Yet both give D=C+2 for every such command. Even if we choose each new command from all preceding readings, the same readings permit the same next choice under either account and again give the same display at that command. For a randomised choice compare runs using the same draw.

The two accounts already differ at the load. An independent reading there can distinguish them if it resolves the difference in voltage or current. At C=12, a meter with up to 1 volt of error could show 13 in either case. A smaller error bound separates the ranges. Can we measure at the load with that accuracy, with permission and at the time in question?

**Can we learn which offset was present by correcting the display?** With only the display to read, try removing one possible offset while letting the other show through (§4.6). Suppose the display has a reset that removes its bias if present and then shows V faithfully. The command, load and supply behaviour persist. A reading of 12 after that reset singles out display bias. A reading of 14 singles out supply offset. The response identifies the earlier fault within these alternatives. Merely setting the number to 12, as above, would tell us neither.

Suppose instead that one operation resets both devices to the specified behaviour. Both accounts now give 12 on the display and 2 amperes at the load. If this erases the only difference between them and all that survives from before the reset is the reading of 14 at C=12, even a perfect meter used afterwards cannot recover the answer. In the two columns of §4.6.1 each row still names a different earlier fault. Both rows now end in the specified state. The one operation solves the second identification problem while making the first impossible.

**What might survive elsewhere (§4.6.1)?** The previous shift could have recorded an independent voltage reading at the load. Establish that it concerns this supply at the time in question with C=12, and that the instrument could distinguish the two voltages. In our idealized case, 12 identifies display bias, 14 supply offset. If no such evidence will survive and the answer is required, [arrange to preserve the difference](https://fpf.tools/C.28.IE:4.2) before resetting both devices. For an optional inquiry, [what would finding out be worth](https://fpf.tools/C.11.DUA:4.2)?

These inferences depend on the two alternatives. Admit a third account with a supply offset of 2 volts and a display whose bias was zero at this reading but differs at other voltages. A reading of 14 after the display reset still identifies the delivered voltage under the stated conditions. It no longer tells us that the original display was accurate over its range.

Return to the original two accounts, before either reset. Now suppose an automatic controller uses the displayed value to choose the next command. The earlier absence of a display-to-device path no longer applies over that horizon (§4.4). Add D(t) → C(t+1) → V(t+1) and obtain the controller law before predicting the later current. The current instant and later controlled behavior are different questions. C.28.MR then performs the chosen replacement in the model constructed. If instead command and voltage must satisfy simultaneous equilibrium equations, solve them together. To impose a fixed command, remove the controller equation. For either supply law in the table, substituting that command already gives a unique voltage and hence a unique current. Without a supply law, one observed operating point does not tell us the voltage at a different command.

#### C.28.CM:5.3 - Separate AI assistance from assignment and selection

A team reports more successes on tasks using AI assistance A. Would using A improve success Y for the same eligible tasks? Include prior difficulty D and skill H, each affecting both use and success. Compare the account with A → Y to the one without that arrow. Both can fit the report (§§4.3–5). Adjusting for D and H needs grounds that they block the common causes, comparable versions and adequate overlap. An unmeasured expectation of difficulty affecting use and predictive of success could defeat the adjustment. One plausible choice of controls under these two accounts would thus not settle what to do with this third one. See §5.4 for how to search when a control helps under one account and hurts under another.

Selection for a showcase S by both use and success opens A → S ← Y. Recover the eligible population and inclusion process. Randomizing an offer while leaving use voluntary addresses the effect of the offer. If the offer itself teaches a technique, it can improve success even without use. That breaks the exclusion needed to use the offer as an instrument for A. More selected cases cannot fix either defect.

**Does asking for the first choice change it (§4.6.2)?** Look for a draft already produced in ordinary work before advice. Check whether the performer could still revise it, whether the draft governed ordinary action and whether anticipation of review changed its production. The analyst may have a trace that the adviser could never obtain in time. Where help can wait, advice is optional and random assignment is permitted, you can randomize the offer of advice after an ordinary choice, without advance clues. This tests the offer only for tasks with a choice by then. To evaluate a rule for all tasks, include what it does when no choice has yet been made. Check receipt, use and actual action separately (C.26.2:4.3.1). An on-time message can coincide with a scheduled action. To compare sending early and late, randomize among permissible dispatch times where feasible, keep other conditions comparable and follow all assigned tasks. Comparing only messages read in time selects on the response.

If you must ask, compare ordinary work with asking and carrying out the reported choice. Include what the procedure does on a refusal or late reply. To evaluate reversing the **reported** choice for a common group with a timely binary reply under all the rules, add the two fixed-action means for that group under the same request and subtract the mean from following the reply (C.28 §4.10.1). Each job contributes once to following and once to reversing across the two actions. Account separately for any remaining tasks. Hold the request fixed and settle the report before the routing rule can affect it. If routing itself affects performance beyond the action, compare the complete procedures.

For example, suppose there are two repair routes, each uniquely right for half the jobs. Asking prompts reconsideration. In each group the share choosing correctly rises from a quarter to three quarters. The route totals stay equal. Reversing the reported choice now succeeds on a quarter, even with unchanged fixed-action outcomes. Assume in each procedure the dispatcher can see the applicable choice before the decision to follow or reverse could affect that choice. Looking only at how often each route was chosen would miss the reversal of the recommendation. Before asking, reversing would have succeeded on three quarters. The gain over following the choice changes from +½ to −½. Asking increased success from following by ½ and reduced success from reversing by ½. The difference between these shifts gives the change in the gain (§4.6.2).

**How far may a prompt reach?** In a different comparison of advice against unaided work the team can establish a gain of at least 0.30 in success probability after prompting. It requires at least 0.20 without the prompt. Since success lies between 0 and 1, §4.6.2 allows a combined reach of 0.10. If each procedure can expose at most 5% of tasks to any consequence of the prompt, that suffices. Asking on 5% of tasks would not establish this if the lesson carried over to later jobs. If the team narrows the prompting scheme it must establish the gain for the narrower scheme too.

**Which technicians gain?** The team randomly assigns both whether to give advice and when to ask. Technicians work independently without influencing one another. Half are initially confident, as a faithful early reply establishes. In the early-question arms everyone fails, with or without advice. In the late-question arms everyone now reports confidence and half succeed under each procedure. Treat these as population facts. All the successes with advice could belong to the initially confident and all the successes without it to the others. Or those assignments could be reversed, with the same reports. In the first account advice under late questioning helps the initially confident and harms the others. In the second the beneficiaries change places. To settle the sign, look for a reliable earlier trace that links initial confidence to those later outcomes without prompting a change (§4.6.2).

**Did this repair need the advice?** A technician acts on an AI warning at nine, takes ten minutes to correct the error and meets a ten o’clock deadline. Assume the warning was unexpected and the same correction would take ten minutes without it. Suppose the only other way to catch the error was the technician’s own check. If that would have led to a start at 9:30, timely completion did not depend on the warning, though the earlier start did. If the check could first prompt action at 9:55, the warning made the difference to meeting the deadline. Look for evidence about how far the check had progressed before the warning. The finished job alone fits both accounts (§4.7).

**Which attempts reached the test?** In a search for better methods, work from the same starting tasks. For each rule measure both “tested” and “tested and successful” as shares of all the same starts under that rule. With both rates known and the first positive, their ratio (second over first) gives success among those tested. Restrict both counts to complete reports and the result applies only to those reports. An untried variant has no observed test result. A lost report may conceal an actual test. For a defined yes/no outcome, a known success share s and unresolved share u of all starts give limits s to s + u (§4.6). For example, if timely advice yielded a recorded success share 0.6 with 0.2 unresolved, and later advice 0.5 with 0.3 unresolved, the difference could range from −0.2 to +0.3 given just those shares. Those are bounds for the assigned groups. A causal inference still needs its design and uncertainty assessment.

Count rejection as zero only for a goal it really precludes, such as delivery through that test. A different generator may offer different variants. Return to the first changed choice and obtain the missing continuations (C.26.1:4.4.1, C.28.MR:4.3).

#### C.28.CM:5.4 - Which paths does selection open?

Use the search in §4.4 on this graph, with no other edges.

~~~text
Z → X → M → Y
Z → Y
X → S ← Y
S → D
~~~

Condition on Z to block X ← Z → Y while retaining X → M → Y. Add M and both routes close. On X → S ← Y the visit from X cannot turn to Y until S is marked. Selecting on S or on its child D marks S and opens the third route.

In the original graph M is a descendant of X. Holding M fixed blocks a route the total effect should include. Instead, remove X → M and X → S for the back-door test. Only X ← Z → Y remains as a simple path from X to Y. Conditioning on Z blocks it. That is a result about adjustment in the original population. It does not justify using the distribution in the selected sample in its place. Restore the arrows to examine selection (§4.4).

**What if two accounts require different controls?** In a separate study the team can record just Z in addition to X and Y. Both accounts include X → Y. In one the only other links are X ← Z → Y. In the other they are X ← A → Z ← B → Y. With no adjustment the first fails the test in §4.4 and the second passes. To close the first path we must add Z. But this opens the second path. We have no eligible noncollider left on it. Each account permits adjustment, counting the empty set, but no one choice passes both tests.

Now suppose A and B can be measured too, with neither linked to anything in the first account. Start again. After Z we may add A or B. Either blocks the second path without reopening the first. Suppose all these comparisons otherwise work. If adding a measurement cannot reduce the total price, ask for whichever of Z with A and Z with B costs less. If a combined order of Z, A and B is cheaper still, buy it. The analyst can use Z and A alone. Even using all three passes here: both A and B block the second path. In contrast, if each instrument can supply only one of A and B and we can use only one instrument, compare just the two available orders. Taking the union of the original two answers, just Z, would have missed this choice.

**Can we tell the direction from the residuals (§4.5)?** Two meters in a workshop give correlated readings with a nonsingular joint normal distribution. The engineer asks whether independent additive noise favours one direction. In each direction the conditional mean is a straight line. Subtract it. The residual is uncorrelated with the input and, being a linear combination up to a constant, is jointly normal with it. Hence they are independent. Both directions pass. The engineer still needs to know how the meters are connected. A shared input could even undermine the choice of these two alternatives.

