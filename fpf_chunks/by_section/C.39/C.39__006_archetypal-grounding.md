---
chunk_kind: "child"
pattern_id: "C.39"
pattern_title: "Find and Develop a Way to Obtain a Result"
section_id: "C.39:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39/C.39__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.39 — Find and Develop a Way to Obtain a Result"
  - "C.39:5 — Archetypal Grounding"
line_start: 99090
line_end: 99387
dependencies:
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.11"
  - "C.30.ASV"
  - "C.32.MWA"
  - "C.38"
  - "C.39.RO"
  - "C.40"
  - "E.4.CM"
  - "F.0.1"
  - "F.1"
keywords:
---

### C.39:5 - Archetypal Grounding

#### C.39:5.1 - Explain recurring inspection errors

In this constructed case, the requested result is a source-traceable account distinguishing rival explanations of recurring errors. An existing service Method compares readings with configured limits and reports exceptions; it cannot answer the new explanation question. A stipulated neighboring fault-investigation Method compares error and non-error cases under sufficiently similar conditions.

What blocks the comparison (§4.2)? Before anyone can compare errors under like conditions, the team must connect each inspection to its setup. That gives the team a more useful question than “Which diagnostic technology should we use?”

Timestamps alone leave the setup in doubt. The team uses equipment, shift and setup records to narrow the matches. Could changing the match turn a difference attributed to an inspected object into a difference between setups?

**Test the analogy (§4.2).** In the neighbouring practice, a change of setup can alter the reading while the object stays the same. Suppose the receiving instrument already cancels that effect before reporting. Check what would happen to the reported reading on changing only the setup. If the cancellation is exact, the proposed explanation by that route fails. Could the setup still change which limit gets applied? Check how the limit is selected before discarding the comparison.

Compare eligible error and non-error cases under the specialist Method. If at least one match has support and the conclusion survives every supported match, the team can report it with that qualification. If two matches lead to different conclusions, find the record that would distinguish them and check which alternatives would remain.

Obtain that record if permitted, timely and worth the work (§4.4). The team may already have another way to identify the setup. On the facts given the cause and the value of further recovery remain open.

#### C.39:5.2 - Preserve a performance's timing relation

“Improve the recording.” Which improvement would help (§4.1)? A workshop wants timing feedback. For this example it permits at most three milliseconds of movement–sound mismatch. If an available qualified recording Method already preserves that relation under these conditions, the workshop uses it and stops.

Suppose instead that the available picture and sound tracks have separate time readings. A supplied synchronization account aligns one event visible and audible in both tracks. The workshop follows that operation on the supplied marker readings:

| Marker | Picture time, ms | Sound time, ms |
| --- | --- | --- |
| Start | 0 | 40 |
| Middle | 10000 | 10042 |
| End | 20000 | 20045 |

Subtracting the initial 40 ms leaves mismatches of 0, 2 and 5 ms. Thus aligning the first event does not meet the stipulated limit at the last one.

The workshop first adjusts the constant shift using all three markers. Their offsets are 40, 42 and 45 ms; centering the smallest and largest gives 42.5 ms. Subtracting that shift leaves residuals of -2.5, -0.5 and 2.5 ms, each within the stipulated marker tolerance. A different constant shift therefore supplies a candidate correction without introducing a changing time correspondence.

The search returns that constant-shift candidate and the support question: does it preserve the required relation over the interval used for feedback, and can an available qualified editing operation apply it? A suitable calibration result or a narrower qualified interval can close the gap. Fitting the three markers does not establish adequacy between them or an achieved corrected recording. All numbers and professional inputs here are constructed, not device-performance evidence.

[C.39.RO §4.4](https://fpf.tools/C.39.RO:4.4) derives the smallest possible worst residual. Its §5.1 applies the calculation to these markers. For repeated use, [C.39.RO §4.5.1](https://fpf.tools/C.39.RO:4.5.1) treats a choice held over several positions.

#### C.39:5.3 - Build and change connected studio methods without a framework

Continue the constructed timing case. A studio practitioner must prepare a recording for two independently available methods: movement analysis needs at most 3 ms of movement–sound mismatch, and demonstration viewing permits 8 ms. A recording engineer separately supplies a justified bound: the relative offset stays within 40–45 ms throughout the relevant interval. A qualified editing operation can subtract a constant correction without adding timing distortion. These are independent professional premises; fitting three markers supplies neither.

**Construct the needed preparation.** Each receiver needs a recording qualified over the interval of use. Apply [C.39.RO §4.4](https://fpf.tools/C.39.RO:4.4) to the bounds L and U. Centering them by choosing c = (L + U)/2 gives the smallest worst error over that range, (U − L)/2. Here c = 42.5 ms and the bound is 2.5 ms, as at the markers in §5.2.

To turn that calculation into preparation, connect source tracks and corresponding marks to the offset calculation, use the separately supplied interval bound to qualify the correction beyond the marks, apply the qualified editing operation, and retain the recording's interval and timing qualification for its recipients. Over that interval, subtracting 42.5 ms from an offset in [40,45] leaves a residual in [−2.5,2.5]. The mathematical reasoning explains the bound; the engineer's premise and editing qualification supply the professional connection. Without either, return that missing basis rather than call the recording qualified.

Calculation precedes editing. During a preparation episode, it also constitutes part of the encompassing preparation being performed. The order and encompassing relation answer different questions. A reusable preparation can qualify as a composite Method under B.1.5 when its applicability, action, result and constituent conditions are established; a four-step label list alone does not establish this.

**Could two correct instructions spoil the edit (§§4.3, 4.3.1)?** Suppose two versions of the editor call their input *shift*, in milliseconds. One subtracts it from the sound times. The other adds it. Both can apply the commanded shift exactly over the whole interval. For an offset anywhere from 40 to 45 ms and a tolerance of 3 ms, the first needs a setting of at least 45 − 3 and at most 40 + 3. The second needs the opposite sign. The intervals [42, 43] and [−43, −42] do not overlap. No single number entered without knowing the version will guarantee the result in both.

Keep the measured offset distinct from the command. If the operator recognises the version in time and can choose the command, send the amount to subtract and let the operator enter 42.5 or −42.5 accordingly. This preserves both original conventions. If the choice has to be made at the sending end, obtain the version there in time or restrict the equipment. Continue with the original editor.

**Explain what a later practitioner does.** For these supplied premises, the instruction is: identify the receiving interval and tolerance; obtain corresponding offsets and the justified interval bound; calculate the centering correction and its bound; proceed only if the bound meets the receiving tolerance and the editing operation is qualified; apply that operation and return the corrected recording with the interval and qualification needed by its receivers. Missing correspondence, interval support or editing qualification returns that question. The general explanation tells the practitioner why these inputs are necessary and why the stop is there.

The conditional bound of 2.5 ms lies within the 3 ms tolerance for analysis and the 8 ms tolerance for viewing. Analysis can produce a movement judgement, and viewing can serve its different purpose. Their common input neither makes preparation a part of each receiving Method nor makes analysis and viewing one Method. Suppose either group can read the same immutable copy, even while the other is using it. Neither needs a finding from the other. With either group absent, the other can still work. If both need the only player for the whole of the same hour, each can still work alone, but the studio cannot offer them independent choice of that hour (§4.5). Preparing a later recording is another application; developing another preparation method is different work.

**Tighten the tolerance for analysis to 2 ms.** The old guarantee of at most 2.5 ms leaves open whether the actual error exceeded 2 ms. Return to the observations. The two measured offsets 40 and 45 already preclude meeting 2 ms with any constant correction: their separation is 5 ms, while two residuals bounded by 2 ms can span at most 4 ms. The calculation remains correct. Its result now rules out the analysis use under this correction family; repeating the preparation cannot remove that limit.

**Who could change the preparation?** Suppose the studio can replace the editing system that applies one shift with one that also accepts changes between any two successive markers. Both can apply 42.5 ms. For a tolerance of 2 ms in the analysis a developer can use the ordered offsets to devise a separate correction for each part. For example, at the three markers in order, subtract 41 ms at the first two and 45 ms at the third. The residuals are −1, +1 and 0 ms. C.39.RO §§4.5.1 and 5.1 derive where to divide a longer sequence and when one change cannot suffice.

Suppose the operator may run only approved instructions. Who can devise a new instruction and who may approve it? The recording engineer's old bound of 40–45 ms for the whole interval cannot establish a 2 ms residual in each part. Obtain bounds for the parts and establish what happens through the change. Qualify the proposed operation for this use (A.3.1.QM:4.1), then check the consequences of replacing the editing step within preparation (B.1.5.RS). Another acquisition method or an authorised change to the tolerance for analysis could reopen the choice.

The unchanged copy remains qualified for viewing at 8 ms. To find out what happened in the studio, follow the proposal into the approved instruction, the edit performed and the copy used for each purpose (A.15:4.2).

**Who devised the method?** The same edit could follow a template that specified the gap, a rule that the operator applied to ordered measurements or a proposal the operator developed and submitted for approval. Recover what was available before the first proposal. Who first used the extreme offsets to rule out every constant shift? Who proposed dividing the recording, and who derived the rule for placing the divisions? Follow the calculation into the first design it helped someone build or reject. An editing log alone may show only which shifts were applied. Who chose the question that led to this operation? Look before the comparison was suggested (§4.3.4.9). What would the next developer need to notice and make such a comparison independently (§4.3.3)?

This gives the studio an instruction conditional on calibration, equipment and authority. To claim better movement judgements or lower learning costs would take evidence from use.

**Which wait did we shorten (§4.3.3)?** Suppose the editor can prepare a change before approval but may apply it only while approval holds. Saving the message tells the editor which change was approved. If approval expires before the edit is ready, the editor must obtain fresh approval. If it lasts, advancing preparation can bring the edit forward only to the point when approval takes effect.

**When must the studio tell the editor which job to prepare (§4.3.3)?** For a new order the studio can call at any time from minute zero to select either of two edits. The chosen edit must start by minute 15. One person does all the preparation, one step at a time. Both edits require the same first four minutes of work. One then needs five minutes of its own, the other nine. From minute zero the editor may prepare both and pause or resume either at once without losing work. If the call comes at minute 12, three minutes remain. The editor must already have done the four common minutes and at least two and six on the branches. Those twelve minutes fit exactly. Each further minute of delay up to minute 15 adds one minute to each required branch and only one to the time available. The last possible call is at minute 12. Even half a minute later, thirteen minutes of work would have to fit into twelve and a half.

Now look at a movement the studio records. A player must wait for a cue to strike again. Can the hand recover before the cue? Suppose the player can begin to recover at once and the cue remains valid. When the cue comes during recovery the player can strike as soon as the hand recovers. If the cue determines how to prepare the hand, find which movement can begin only then. The delay after the cue depends on the work that still has to follow it.

#### C.39:5.4 - Obtain a usable way from a source discussion

**Start with the receiving work.** An author receives a discussion about taking the consequences of reasoning seriously in action. The needed result is an explainable way to examine a proposal and decide how to continue. The author starts with what the discussion makes possible, then asks what would make the proposed action appropriate and feasible. This example adapts the first section of A. Levenchuk's historical discussion *Method Council, 19 October 2022*, keeping its constructive proposal and the added receiving conditions distinguishable.

**Recover the positive construction.** The source describes a person proposing an unusual action, exposing it to reasoned objections, answering an objection or changing the proposal, and then acting when no further objection is found in the discussion. It also distinguishes deciding what is to be learned from designing how to teach it. Merely extracting the words “logic”, “criticism” and “action” would lose the revisable proposal and the connection to a next move. Treating the anecdotes as proof of a universally successful method would add support they do not supply.

The receiving author follows the proposed way on the present material: what would the next practitioner receive? The source supplies proposing, criticizing and revising. Suppose every objection has been answered. Try carrying it out with what the next practitioner will actually have. Look for the first step that they lack the means, time or authority to take.

**Construct the missing connection.** Keep the proposal and reasons for revising it. Establish who wants the result and what they would do with it. Try supplying exactly the proposed result. Trace what would still help or prevent them from using it. Connect each consequential claim to the grounds on which this use can rely through A.10. Obtain a separate assurance answer through B.3 only when that stronger claim is required. A critique can refute one reason, suggest an adaptation, or reveal an unanswered question; determine which it does before accepting or discarding the proposal.

When complete-enough alternatives are available, C.11 compares them on the same basis. Carry out any inquiry due in its own right. An optional inquiry is worth doing when the answer we could obtain, alone or with other findings, could change that choice or the grounds we owe and the gain would justify the effort. Use the available grounds when they suffice. Otherwise name the missing fact or resource and show how the decision still depends on it, even if finding out more would cost too much.

**Return a usable instruction.** State the proposed result and action, examine objections to the reasons for acting and revise what they defeat. Check what the receiving action needs, compare the available continuations and say what would change the choice. A proposal worth trying can still lack grounds for adoption.

In §5.3 the three measurements warrant residuals at the markers alone. Even unanimous acceptance of the calculation leaves a question about the intervals between them. The engineer’s calibration and the editing qualification supply the missing grounds for both uses.

**What did the author add?** The source supplies the opportunity for objection and revision. The receiving author requires positive grounds for each use and a comparison with alternatives. Whether anybody learnt or acted on the instruction remains open.

**Return after a change.** At 2 ms, the two extreme readings defeat the analysis proposal with any constant shift. Viewing at 8 ms remains qualified. Losing the common calibration would reopen both uses. In either event the proposal can be revised by the same method.


#### C.39:5.5 - Derive an operation from what would justify the result

**A shared operation (§4.3.4.16).** Two parts must match. Which choice or operation must be shared? Could separate operations meet the bound on the discrepancy?

**Example of deriving the operation.** A maker wants two lengths of ribbon to match within a tolerance. The finished lengths are the quantities to relate. Their common length is the free choice. Allow both a short pair and a long pair differing by more than the tolerance. Allowing each strip either length independently would also admit a short strip with a long one.

What change would preserve the match? Moving both cuts the same distance. Align the starting edges, hold the ribbons together without stretching them and cut across both at once. A drawing showing each strip’s start and cut could invite four separate settings. One start guide and one cut through both strips show how the method binds them. Watch the cut. If the strips slip despite correct alignment, improve the grip. Revising an accurate drawing cannot hold them together.

**Change the grounds while keeping the operation.** The maker could have started by looking for a common action or by bounding the difference between its effects. Suppose the cutter now feeds both strips under tension and the materials stretch differently. The first approach suggests aligning the strips at entry. The second suggests estimating the mismatch after release even with perfect alignment. With measurements of stretched and relaxed lengths, put them side by side. Otherwise try the feed on offcuts. Could I avoid the tension or allow for each material’s recovery?

First sketches can distinguish these approaches even if both lead to changing the feed. If a colleague has already asked me to bound the mismatch, my estimate tells you how I answer. To see whether I would think of asking, look before the suggestion, when I already knew about the tension and could still change the cut.

**Keep the choice and change the operation.** Now the strips are available only one at a time. What stays the same across separate cuts? Lock a stop at the chosen distance from the cutting line and place each strip against it in turn. The stop carries the choice from one use to the next. The common cut can no longer justify the match.

Apply §4.3.4.16 to the relaxed lengths. Allow for movement of the stop, placement, cutting and recovery. Even at perfect alignment, different rates of contraction can make the spread depend on the setting. Check the allowed range of lengths separately.

For a batch, compare the longest with the shortest. Comparing each with one sample could miss deviations of opposite signs. To rely on the method again, bound the spread over the intended conditions.

**Back to devising methods.** The common cut was both a starting operation and a reason to trust the match. Keeping it in every design would hide the separate cuts. Insisting on the original justification would reject them even if I could make them. Changing the way I generate methods and the way I judge them together opens a family I can build and justify. For a prediction about a habitual approach, look across tasks where the maker could vary the operation and its grounds separately. If the prediction matters and the evidence is inconclusive, try another such task.

**Turning a distinction into an action (§4.3.4.12).** What could first reveal a difference and then make a correction depend on it?

I need a two-sided sign on stage facing the right way. Its orientation is the difference I have to use. I know its location. I can turn it half a turn on stage or in the storage bay. Trips between them preserve orientation. My only camera, on stage, may stay dark. A turn exchanges the two possibilities. A trip only changes where I am in doubt. In darkness, no sequence of those moves can settle the matter from an unknown orientation.

What moves with the sign? Its mounting shaft. Fit a peg to pass on the left as the sign enters the bay facing the right way, on the right otherwise. To **inform a choice**, put a switch on each side to light the corresponding lamp. Bring the sign back and turn it if indicated. To **make the correction**, try a guide on the right that engages the peg, turns the shaft half a turn and releases it. A catch holds the sign for the return trip.

Check both orientations while you can see the sign. Do the lamps tell them apart? With the guide, does the peg pass freely on the left and complete the turn on the right? Will the sign stay put on its shaft on the way back? If starting in the bay, allow for taking it out first. With the lamps you may need three trips and a turn.

**What do I lose in the second design?** Both routes can produce the required orientation. Only the first supplies evidence of the orientation on entry. If I also have to report the original orientation, I could leave the sign unturned until the first entry, record which switch it trips and only then let the guide correct it. The guide brings the two possible orientations together (§4.3.4.4). Once both put the sign the right way round, looking at its face cannot tell me how it arrived. A record kept outside the apparatus can survive resetting it for the next trial (§4.3.4.3).

**Preparation or repair (§4.3.4.12).** How can a correction act just once when I cannot tell when to apply it?

**Example from computation.** I need to flip a data bit but preserve a working bit. Command A flips both. I can read neither. I can wire a pulse to flip the working bit at a chosen value of another bit. Which bit must take both values across A? Use the data bit. Set the pulse to fire on zero and call this command B. Send B, A, B. The two B commands encounter opposite values, so exactly one fires. It prepares the working bit if the data starts at zero and restores it afterwards otherwise.

No shorter fixed sequence of these commands works. It would need one A and its single opportunity for B would miss one initial value. Knowing the data bit in advance lets me omit the ineffective B. Requiring the original working bit after *every* command rules out A altogether.

**Back to the construction.** Can you change the sequence to suit a different control? Replace the data bit as control of B by a dial with an unknown initial position and period `k`. A still flips both bits and also advances the dial one place. B leaves the dial alone and flips only the working bit at one fixed position. Send B at each position. One B acts. To change the data bit and restore the working bit we need an odd number of A commands.

For odd `k`, repeat B then A a full cycle. For even `k`, omit the last A. We still visit every position but leave the dial one step short of returning. If the dial too must return, the number of A commands must be a multiple of `k`, impossible for even `k`. What must be restored for reuse can decide whether to change the sequence or invent another operation.

**Combining a bound and an alternative explanation (§4.3.4.16).** What can a total reveal about an individual decision?

**Example of reasoning without a record of individual actions.** The evidence consists of totals of favourable votes in groups. The same chair votes once in every group. Each other member also has one vote per group. Did the chair vote in favour at least once? All assignments of votes to people on each occasion are possible and can be combined freely across occasions. In a group of size `n`, at most `n − 1` can favour the motion without the chair. Unanimous support in any group settles the question. Zero support throughout also settles it. Otherwise the other voters can supply every favourable vote. Exchange the chair’s vote with a favourable one in any group with some support. The totals stay fixed and the answer changes. Freedom to vote anew justifies combining the assignments. If one vote binds several occasions, revisit that premise.

**What does “find” require?** Does the list give every available setting or just the ones already tried? Only the first list allows us to rule out every setting by checking its entries.

For example, in “find one setting that fits both observations”, each observation restricts a free setting to an interval. Intersect the intervals by taking the larger lower bound and the smaller upper bound. For closed intervals, a common setting exists exactly when those bounds meet or are in order and the interval between them contains a permitted, attainable setting. When every listed trial has failed, did the list exhaust the equipment’s settings or only the trials made so far?

**Back to the ways of thinking.** Choosing, deriving and trying can produce the same first moves. What happens after the familiar choices fail? Check what the writer meant by the list and what the performer did with it (§4.3.4). One may need help noticing the opportunity to devise a method, another practice with the operation itself. To distinguish them, look for an unaided attempt followed by work with the question supplied. Use unfamiliar work with the choice still open if earlier evidence cannot settle the training need.

#### C.39:5.6 - What must stay the same when we change a rule?

**How the repeated argument arises (§4.3.4.8).** The studio in §5.3 wants to find out which judgements would change if the tolerance fell from 3 ms to 2 ms. A reviewer has the size of the residual timing error at the same marker in two edits. Write the readings as `a` and `b` and the acceptance tests as `old` and `new`. The comparisons `(old(a), new(a))` and `(old(b), new(b))` keep both tests. Compare the arguments of `old` across the two expressions. That gives the ordered pair `(a, b)`. Comparing the arguments of `new` gives the same pair. So we use one variable in both places, `(old(x), new(x))`. Both tests need the same reading because we want the effect of changing the tolerance alone.

Suppose the old edit left 2.5 ms at the marker and a fresh edit leaves 1 ms. Testing the old edit against 3 ms and the fresh edit against 2 ms gives two passes. Reuse the old reading. The first test accepts it and the second rejects it. Reuse the fresh reading and both accept it. This answers the question at the marker. To judge the recording between markers we still need the grounds in §5.3.

**Can we wait for the new tolerance (§4.3.4.9)?** A second reviewer receives only the verdict for each edit under the old rule. Both passed. This reviewer has no other evidence about the readings. Swapping the two errors between edits is possible and leaves the report unchanged. Even on learning that the 2 ms rule applies, this reviewer cannot tell which edit passes.

If these are the only two possible rules, adding the verdict for each edit at 2 ms suffices. Now let the second reviewer choose any tolerance. For any two different possible errors on one edit the reviewer could set the tolerance between them. To leave that choice open, the record must distinguish all possible errors on each edit. To reproduce the edits or try another correction the reviewer would need more. Which materials and permissions must the studio preserve (§4.3.3)?

**Could one rule explain all the decisions (§§4.3.4, 4.3.4.8)?** In a different batch the only permitted limits are 2 and 3 ms. Each edit must pass exactly when its error is at most the applicable limit. One edit passed with 2.5 ms and another failed with 2.7 ms. Keep exactly the limits that explain every verdict checked so far. Both qualify at the start. Take an unchecked edit and remove every limit inconsistent with its verdict. That preserves the claim about the checked edits and leaves one fewer to check. Stop when the list is empty or the checks are complete. The pass leaves only 3 ms. The failure removes it. Either verdict alone could have followed a permitted rule.

**Could we reuse a pass (§4.3.4.9)?** Before delivery the studio must apply the latest limit on the job sheet, defaulting to 3 ms if the customer supplied none. Yesterday the reviewer found no limit and accepted the edit at 2.5 ms. Neither the edit nor the default has changed. Could a new entry impose 2 ms? Check the sheet again at release or arrange to receive every change in time to act. Keeping only the inputs that supplied the number 3 would miss the reason to reopen the verdict.

#### C.39:5.7 - Who may decide when to take a break?

At least one of three operators must remain on duty. Any one can cover the work. What can the manager promise about breaks during the same hour? Before the shift the manager must choose one of the agreed lists. Initially any list of up to two names is allowed. Each operator on it may independently take a break. Anyone else stays on duty.

**Which promise can we keep (§4.3.4.11)?** To accommodate any one request known before the names are fixed, two lists suffice. Let the first two operators take breaks under one list and the third under the other. No single list can offer a break to all three. To accommodate any two requests known by then, the manager needs all three pairs. Two different pairs together would give everyone the option.

If the manager must choose a list before learning who wants a break, no one list can keep either promise. Giving all three the choice could leave the post empty. If only one operator can cover a particular duty, check the qualifications before counting names. For a service obliged to respond to requests, [which calls could come together](https://fpf.tools/C.32.MWA.PP:4.7.3)?

**May we offer those lists?** Call the operators A, B and C. Suppose we only promise to accommodate a single request from A or B. If other breaks are welcome, one list AB serves both requests. But suppose any list offering a break to either must also offer one to C. List AB cannot be offered. Adding C could empty the post. Use AC when A asks, BC when B asks. Either request alone still has a solution. If the list must be chosen before we learn which request will come, we have lost the promise (§§4.3.4.11, 4.3.4.15).

**Which conflict came back (§4.3.4.14)?** Under the original terms only the demand for all three independent choices conflicts with coverage. Under the new rule AC cannot be extended. Restoring the choice for B brings back the conflict between A and B. The same conflict explains why BC cannot be extended.

**What does silence about C mean (§4.3.4.15)?** Under the new rule a request to let A choose a break can be met by offering AC if we are free to let C choose too. If C must stay on duty, offering AC leaves a forbidden choice. The request now fails even if C would usually stay. The manager can preserve the option for C to work through the hour. Only C can decide to take that option.

#### C.39:5.8 - Can preparation spare me a decision?

**Which mark should I send (§4.3.4.13)?** An inspector will get two of three possible readings and must identify the right one. Either reading in each possible pair could be right. I know only the right reading. The inspector has only the pair and my mark. If all pairs are possible I need three marks. If the only pairs are low with middle and middle with high, mark just whether the right answer is middle. The two extremes never have to be told apart on the same list.

**Keeping a comparison (§4.3.4.13).** I have two binary [source classifications](https://fpf.tools/NOT.5:4.5). Either value of the second is possible with either value of the first. For every pair, either classification may be shown again. I will know which one I see and have no further clue. To recover both, I need only a mark saying whether they agree. If they differ, the missing classification is the opposite of the one I see. If the clerk instead shows the first whenever the two agree and the second whenever they differ, the choice tells me whether they agree. I need no mark.

Suppose instead that I know only the first now and will receive the second later. I cannot yet record agreement. Even to decide just agreement I need to preserve the first classification.

**Changing the work the mark leaves to do (§4.3.4.13).** Suppose a part can face either way. I see which way it faces, fit one of two guides and close the housing. The guide is the preparation and its label the mark. When I come back I can see only that label and must choose which side to press. With guide A only a left press seats the part in the first orientation and only a right press in the second. With guide B only a right press works in the first orientation and only a left press in the second. If I always fit the same guide, its label leaves me unable to choose. Fit A in the first orientation and B in the second. Now a left press always works. I need both kinds of guide but can finish without reading the label.

**Which delay do we have to cover (§4.3.4.14)?** Suppose after preparation the same order will take one hour to finish if the first trial succeeds and three if a second trial is necessary. Both outcomes are possible. Three hours suffice and a promise to finish in less could fail. Now consider every order the workshop accepts. To tell what earlier notice of the order would save, compare what each available preparation would leave us to do for each order, including the trials it could still require.

Suppose these three hours are the least guarantee for order X after setting up the first bench. Order Y would need five hours there. Setting up the other bench leaves four hours for X and two for Y. These are the only preparations, all four budgets are exact and only one order will arrive. With notice before setup we can promise three hours from the end of setup. With notice only at the end we need four. The second bench covers both orders in that time. For a three-hour promise, the early message must distinguish X from Y. If one bench left at most three hours of work for either order, the distinction could wait (§4.3.4.14).

#### C.39:5.9 - When must the message change the requests?

**Before or after asking (§4.3.4.1)?** Knowing which of two reviewers has the deciding vote lets me ask just that reviewer. A bare yes or no then suffices. If they decide independently and I must choose whom to ask before I learn whose decision counts, either choice could leave me without the answer. Suppose instead I have already asked both and they disagree. Even a perfect record of their reasons might fit either assignment of authority. Was I relying on being able to infer authority from the reasons? I could ask who decides and keep both replies ready to use. If I also have to explain the vote, I still need the reasons.

**Whom can I rely on?** I have eight sources for a yes or no. Up to two may be unreliable. A colleague knows only which ones and can send one bit. Prepare two disjoint triples. Agree to indicate the first triple if it contains at most one unreliable source and the second otherwise. If the first contains two, the second contains none. Ask those three and take the majority. I can forget the bit once I have asked.

Could I ask the same three every time and use the bit to interpret the replies? Any one of the three could be the only reliable source asked. Two of those possibilities must share a bit. Give those two sources opposite replies and hold all three replies fixed. The same bit and replies would fit opposite correct answers. With four fixed requests the colleague can tell me whether the first source is reliable. If so I use its reply, otherwise the majority of the other three. If I retain only the fixed list and the replies I need five requests (§4.3.4.1).

**What was the agreement doing?** Keep the eight sources, the limit of two unreliable sources and the bit that lets me choose a batch. Now each source names one of three methods. In one job exactly one method works. In another, two work. Any singleton in the first job and any pair in the second are possible. If reliable sources must agree, the same replies and the same majority procedure with three requests could occur in both jobs.

Let reliable sources now recommend independently any suitable method. With just one suitable method they will still agree. Suppose instead that two methods work. Our colleague indicates the first triple and each reply names a different method. Take any pair of the methods as suitable. The two sources naming them could be reliable and the remaining source the only unreliable one. In each case the colleague would indicate the first triple. No method belongs to all three pairs. [C.29.1 §4.4.3](https://fpf.tools/C.29.1:4.4.3) rules out every three-request plan for this second job. Split the eight sources into two groups of four and ask the group identified as having at most one unreliable source. At least one reply repeats and at least one of its copies is reliable. This rule works for either job. To decide whether we can still promise to use only three requests, recover what the earlier agreement concealed (§4.3.4.1). [C.29.1 §5.5](https://fpf.tools/C.29.1:5.5) varies the agreement and finds how many sources must be available even if we ask only some of them.

**Could we change the question (§4.3.4.2)?** Keep the three distinct replies and the promise that exactly two methods work. Each pair of possible jobs shares a method. The three jobs together have none in common. Suppose I can make one further reliable test of my own. Does the first method work? If yes, use it. If no, either other method works. One test breaks the conflict. A yes still leaves two possibilities for the other suitable method. Telling the recipient both names could require a further test.

**Can we combine three partial methods (§4.3.4.6)?** Take one job for each of the three suitable pairs. Any two jobs share one suitable method. A procedure for those two can always propose it. Run all three procedures. Their proposals are always the three different methods in the same order. An agent seeing only these proposals would have to give the same answer on all three jobs. Each answer fails on one of them. If we could learn one unsuitable method we could take either of the others.

Could we build a rule for four proposals instead? The three jobs form a largest conflict that disappears on dropping any member. With at most one failure among four proposals we can take any repeated method. This tells us what to ask of the people designing the procedures. Running one of the original three twice could repeat the same failure. To give four constant proposals with no more than one failure on any job, each method could occur at most once, since some job excludes it. We still need to learn something about the job or obtain a procedure that can.

**What do I need to keep (§4.3.4.4)?** Go back to the four sources with at most one unreliable reply. Call the methods A, B and C. Suppose we keep the sorted list A, A, B, C. Reconstruct any order and the repeated method is still A. I can even read it directly. Now I must ask the first source on the roster to explain its own recommendation by sending back the name it gave. I have only the roster and sorted list. A, A, B, C and B, A, A, C would demand different messages. The same two methods A and B could work in both histories. Keep the first source’s reply before discarding the order. If instead I may ask any source who named A, I need to know how to reach at least one such source.

#### C.39:5.10 - Can we offer both routes through review?

A desk must finish each review and be ready for another (§4.3.4.17). A file starts with either a technical reviewer or a language reviewer. Either can finish the review. Each can also pass it to the other. A handover changes only who has the file. The desk sends all assignments through the same queue. The reviewer gets no indication whether this is the first assignment or a handover.

Allow the technical reviewer to pass the file and require the language reviewer to finish. Any file takes at most two moves. Reversing those permissions also works. Giving both reviewers both choices would let them pass a file back and forth forever. If the desk grants permission according to the reviewer’s name alone, it has to give up at least one direction of handover.

Which choice do we need to preserve? If either reviewer must be free to pass on a **new** file, mark a file on its first handover and require whoever receives a marked file to finish. Start each later review unmarked. The desk must be able to tell when to set the mark and the reviewer must see it before deciding.

**What if the mark can disappear?** Suppose the reviewers can recognise a file they have already passed on during this review. Let each pass it on at their own first encounter and require them to finish on seeing it again. By the third move a reviewer must have seen it before. Can we promise to finish by the second move instead? If an unmarked file on its first handover looks just like a new one to the next reviewer, leaving them free to pass a new file on also permits a second handover.

If neither reviewer can recognise even a return and each sees only the same unmarked file at every turn, both could keep passing it on. To preserve the first choice and promise completion, what else could the desk or the reviewer remember or change before the next assignment (§4.3.4.17)?

**Which changes would buy us both directions?** Keep the freedom to pass any new file. Nobody remembers earlier assignments. A device can mark a file as passed every time it changes hands. Call it the writer. New files are unmarked. Each reviewer needs a separate reader to see a mark. Without one the file looks new. If we install no writer or neither reader, the reviewers can pass the file back and forth forever. Fit the writer and just the language reviewer’s reader. Require that reviewer to finish on seeing a mark. Even a file passed by the language reviewer and then passed back must finish on the third move. The opposite installation works too. These are the two minimal repairs for eventual completion.

For completion within two moves, start with the technical reviewer. We need the writer and the language reviewer’s reader. Start with the language reviewer and we need the other reader. Combining the two starts requires all three changes. If a proposed further change clears marks on entry to the queue, after the writer has acted and before the next assignment, the repair depends on leaving that change out (§4.3.4.17).

**What must the next reviewer remember?** Consider a different agreement. Each request revises one file in one move. After signing off, the reviewer learns whether the next revision must use the same edition of a guide or switch to the other one. The next reviewer gets only our note and the file, which gives no clue. Everyone has both editions and knows which to use at the start. Either instruction can follow each revision. A single note value covers the start but cannot tell the next reviewer which guide to use. Two values suffice. Write the name of the guide just used or the other name according to the reply. If the note must leave before that reply and nobody at the next review will hear it, even a longer note cannot settle the choice.

#### C.39:5.11 - Which choices could have led here?

**Reconstructing an order or inventing one (§4.3.5)?** Recorded start times can settle which operation began first on one occasion. What would have prevented the other from starting first? A diagram shows one sequence. Is it required? Who drew it, and from what? When the diagram specifies dependencies, putting the same dependencies into a table can preserve every ordering constraint. If it records a single run instead, neither form of the record, on its own, establishes that those precedences are necessary.

**What will the next developer be able to reconsider?** A team admits a method for preparing an edition if and only if it passes all the checks still required. At first it requires three. Can it produce the text, the diagrams and the index? The trial stops at the first failure. The team may later drop the index or ask for the text alone. Try the checks in the order just given. Even a failure on the diagrams tells us that the text passed. A failure on the index tells us both earlier checks passed. Dropping the index would then suffice for admission (§4.3.5).

Now add another option. The team may drop the diagrams and keep the text and index. The two pairs cannot both come first. With no other evidence and independent freedom for each check to pass or fail, no single order guarantees both answers. Can we still use the first trial? If results are unchanged, test the index, diagrams and text in that order on a second run. The first run tells us about the text. If the text passed, we also learnt the result for diagrams. The second tells us about the index. Taken together the reports settle both questions even if neither run starts with the text and index in either order ([C.39.MC §4.4.1](https://fpf.tools/C.39.MC:4.4.1)).

**Try generating the orders.** Suppose you want every sequence in which you can perform a set of operations once each. The only restrictions say which operations have to precede which others. You could check each complete sequence. Or build the sequences one operation at a time. At each position try every operation still to come. If a required predecessor is missing from the list so far, appending it later cannot put it ahead of this operation. Rule out that choice here. Extend the list in each of the remaining ways. Both methods leave you to construct the sequences. Following a sequence someone gives you changes the task. Now lift one constraint, say that A must precede B. Every old order still works. There may have been none if the original constraints formed a cycle. If a cycle remains, no order works. Otherwise, to find the additional orders for distinct operations, return to each step where you set aside B solely because you had yet to perform A. Extend every such beginning that now qualifies, observing the other constraints. Or add the opposite constraint, B before A, to those that remain and generate the orders afresh. A cycle introduced by that reversal shows that the other constraints still force A to come first of the two.

**Could one history fit all the reports?** A test programme can add tests but never drop one. The first and last reports give complete lists. The first lists A alone. The next report gives only the count, two. The last lists B, C and D. Could the reports all be correct? The first two fit if the pair was A and B. The last two fit if the pair was B and C. Now follow the same programme from the start. Every pair still possible at the second report contains A. None can lead to that final set. Check the reports, the identity of the programme and the rule about dropping tests before relying on that history.

Suppose instead that the last report lists A, B and C. Now A and B could have been the pair. So could A and C. To find out which test joined A first, look for evidence that would differ between these histories. For instance, was the order of additions recorded?

Before discarding the intermediate report, go back to the question. “Two tests, one of them A” lets you detect the conflict in the first version. In the second version, even a correct reconstruction of one possible sequence leaves open what happened. In §4.3.5, apply the test for resuming from a summary to each question separately.

Now give me two records of the middle stage in the second version. A diagram names A and shows one other active test assigned to the east bench, without naming it. The equipment register lists a bench for every test, active or not. It assigns B to the east bench and C to the west. Does that identify the pair? If each active test has one bench, the labels refer to the same benches and both records describe the same assignments at the time of the report, the second test must be B. The register alone leaves open which tests were active. The diagram alone leaves B and C possible. If the register instead records a later allocation, C could have moved. Recover the assignments at the time before using the two accounts together (§4.3.5).

#### C.39:5.12 - Could the new report preserve every certain fact and still cost a choice?

**What can we still promise (§4.3.5)?** Exactly one of three machines has developed a fault. Any one of the three could be the faulty one. Our old test identifies one sound machine, either of the two that are sound. Our new test reports only that there is a fault. We have no other information. Neither test changes the machines.

For any two possible locations of the fault, the old test could name the remaining machine. A fact about the location that we could always establish with the old test must therefore have the same value for those two locations. This holds for every pair. The new test preserves every such fact.

Now we need to select one sound machine for a job that any sound machine can do. We used to be able to choose the machine the test named. With the new test whichever we choose could be faulty. Could a job with just two choices have exposed this loss? If each choice could fail, take one fault location defeating each. Some old reading fits both locations. On that reading the old test could never guarantee success on that job either. We needed three choices to expose the loss. Return to the test in §4.3.5 for fitting the new possibilities inside an old group. What if the old test takes the machine it names out of service? Its verdict is still accurate. The two machines left are each faulty in one of the two remaining cases. If we have to choose now, we have lost the guarantee despite the same information about the fault.

**May the operator learn which machine failed?** Keep all machines in service. Suppose the operator must be able to choose a sound one while leaving the exact location of the fault open. With the old test each reading leaves two possibilities. Now allow an extra reading explicitly naming the faulty machine. Every old reading remains possible as before. This leaves the same guarantees for choosing. On the extra reading the operator could act as after an old reading that fits that location. Yet the new reading can reveal a fact no old reading settled. Ignoring the name when deciding what to do comes too late.

Sending two old reports could also defeat that protection. If one identifies the first machine as sound and the other the second, together they locate the fault in the third. Before promising another test, check which pairs can occur. For a fixed fault, giving an old report and requiring the same answer on every repetition preserves the two possibilities if the timing and other observations give no extra clues (§4.3.5).

**What did a count preserve?** Two reports certify tests {A, B} and {B, C}. Both score two by count. Under inclusion their sets are incomparable. “By count the reports tie. For this job, compare the named tests with the ones the job needs.” If the job needs A and B, only the first report suffices. The counts alone leave that question open. For each report, ask whether it certifies both A and B. A reliable yes or no will do. The full lists are one way to find out. Whenever you return from a summary, check that it retained what your question now distinguishes.

**What can we combine?** A skill package covering two teams’ needs may include inseparable extras. Several minimal packages can remain without a least one. For an action requiring both teams’ consent, take only actions both allow. What if we have to choose a single configuration? A setting of a part occurs in just two configurations. Each passes only one of two checks, a different one each time. Both reports list that setting. Neither configuration with this setting qualifies. Retain the link to the configuration until the joint test (C.39.SA:4, B.5.MR:4.2, C.37.MM:4.2).

**What did we lose by going back?** Suppose we have ruled out a fault in the first machine. We need a machine that will work wherever the fault is. Only the first is guaranteed sound. If we go back from that machine to the locations where it works, we recover exactly the two remaining locations. Now take a job that only the first machine is equipped to do. Suppose we know that the fault is in the second. Even keeping **every** machine that will do this job still leaves us just the first. Going back from it would admit a fault in the third as well. Keep the evidence that ruled out the third if the next job could use that machine (§4.3.5).

**Could anyone force a failure?** Consider a job for which only the second and third machines are equipped. Exactly one of those two has failed. We must dispatch the job to one of them. If we learn which has failed before dispatch, use the other. Choosing blindly cannot guarantee success. For either dispatch I can describe a fault that defeats it.

Now start with both machines sound and let a tester disable exactly one for the trial. All four combinations of choices are possible. Neither participant has any clue to the other’s choice before committing. How could the tester guarantee failure? Disabling the second would miss a dispatch to the third and conversely. Each dispatch can be defeated, yet neither side can force its preferred outcome. Let the tester see the dispatch in time and the same two cases now give a way to force failure (§4.3.5).

#### C.39:5.13 - Have we changed the activity or the date?

“During the run the press applies the specified force. For the casing it is shaping, does that force yield the specified wall thickness? To improve how we set up the press, the process team is comparing force and thickness across runs. Back to this casing, what thickness did we measure?” The press can be operating, the casing taking shape and the team revising its method at the same time. The force reading alone leaves the last question open. “Later” would suggest a sequence that the change of question does not imply.

**Will we remember to return?** Before the first run on a new press, the team decides to review its setup method as soon as the first thickness measurement arrives. “Back to this casing” directs the reader to an individual part. The measurement can settle a question about that part and also prompt the review. It cannot by itself show how consistently the method works across runs. Who will see the measurement first? If someone else is to start the review, how will they receive the result in time and recover what the team decided to compare?

Now suppose the team never planned a review. A question arises later about the measurements it used to choose the settings. Which readings had reached the team by then? Which did it use? Look for evidence from that choice, such as the original calculation with its inputs. Recalculating with today’s data could yield the same settings. Apply §4.3.5 separately to recovering what happened earlier and noticing the occasion for a decision still to come.

**Which visits count?** A route can return to the same station. In the time order of visits the second visit follows the first. Two visits to a site could involve two deliveries or one returning. Recording the delivery identifier at every visit could settle the delivery count. To recover the sequence, keep the visits distinct even when the delivery is the same.

**Which restriction ends here?** “For each site, trace every outgoing delivery. For delayed deliveries only, find where the delay arose. Back at the same site, count all departures.” The return ends the restriction to delayed deliveries. The instruction to work site by site still holds. “Next, count departures” could carry the restriction into the count. In a table with one row per site and a column headed “All departures”, those labels already do both jobs. Return to the change of relation in §4.3.5. When do we follow a delivery and when do we stay at the site?

#### C.39:5.14 - Where would a reader miss the change?

**Choose the words for the relation (§4.3.5).** Read each instruction as far as the first change. What should we now do differently?

* **What the parts achieve together.** “Within this assembly …” follows composition. “At the receiving unit …” follows the handover. “Together they … because …” gives the effect and its grounds.
* **What can be inferred about the same subject.** “For the same system, now fixing …” names what the model settles. “Leaving … open again” releases it. Name the discipline or local assumptions when a change of level depends on them.
* **Which cases the account reaches.** “For this branch alone …” restricts the range. “On each remaining branch …” distributes the operation. “For the whole family …” calls for grounds covering the family, including any joint effects.
* **Where time goes in a flow.** “Following this unit …” and “At this site, across all units …” tell the reader what stays fixed.
* **What can happen next.** Compare “We need both inputs to start” with “We can start with one and need both for the final check.” “Either order works …” leaves a choice. “While both run …” needs separate grounds for overlap. “On this occasion …” selects a history.
* **What explains a result.** “What brought this about?”, “On what evidence?” and “To achieve what?” separate three readings of “why?”. “After …” gives temporal order. “Because …” needs grounds for the particular causal or evidential connection.

**Does the size of a shift tell us when to mark it?** A catalogue grades coverage by the set of named tests included in an account, ordered by set inclusion. A table compares the results in rows headed “A alone” and “All ten tests”. The headings show the jump, with no extra connective. Now suppose all labour records are available and each hour is charged once. Read “Nine tests are complete. Report the labour spent so far.” If hours have already been spent on the tenth, the sum for completed tests and the sum for all tests differ by those hours. Unless the scope is settled elsewhere, the instruction leaves both readings open. If the account covers only completed tests, say “For the nine completed tests, sum the hours charged to each.” If it covers all ten, say “Across all ten tests, include any hours already spent on the unfinished test.” The two sets can be adjacent in the inclusion order. Name the coverage where it first changes what to count. Conversely, “Forecast the labour for all ten tests” already identifies the coverage. If the remaining work is unknown, obtain a basis for estimating it. An extra marker cannot supply the estimate.

**Which methods can we reconsider?** Start with the set of possible situations and the set of methods we can guarantee. “We have narrowed what might be happening. Because we need a method that works in every remaining case, we can now reconsider methods ruled out only by the cases we excluded.” The words “in every” explain why the set of guaranteed methods can grow or stay the same as the set of situations shrinks. Shorten “works in every remaining case” to “works”. If the surrounding text still requires a guarantee over the remaining cases, it supplies the missing “every”. On its own, “works” could mean success in at least one case. Removing that case can lose the method (§4.3.5).

**What work can a single word do?** “For example” introduces an illustration. “Suppose” invites a temporary assumption, which could also open a case of a proof. “That is” offers a restatement. “Then” can put events in time or order a discussion. In the press inquiry, “Back to this casing” identifies the question we are resuming. “This also settles …” can point to a second use of the reading.

**Where did the writer make a choice?** A manual teaches how to assess whether several reports give independent support to one claim. It says, “Compare the reports. Trace both interviews back to the photographer.” Where did a photographer enter the inquiry? Even the assumption that the reports came from interviews was supplied by the writer. Two reports can agree word for word whether they depend on one observation or on separate observations. Comparing the statements leaves their dependence open. Follow the origin of each relevant statement instead.

> Start with the statement in each report. Does the reporter cite a record, give a first-hand account or refer to someone else? Follow the citation or ask where the statement came from. For an estimate or inference, recover the inputs and reasoning as well. Follow each route until you can say who or what supplied the evidence and how it reached the reporter, or identify the gap. Look for a common source of the agreement. For example, suppose two reporters interviewed the same photographer. Both get the time of the outage solely from that photographer’s single observation. For that timing claim there is one observation behind both reports. In another inquiry, trace each claim back far enough to tell which sources could account for the agreement. Do separate witnesses always give independent evidence of the time? Consider a counterexample. Two witnesses each saw the lights go out and both read the same faulty clock. There were two observations of the outage. The two reports of its time share a source of error. Check independence for the particular claim you need.

Here the same timing claim connects a comparison of statements to an investigation of their origins. A guide to assessing reports owes the reader that change of operation. If your actual assignment is to check two known interviews with that photographer, go straight to the records. The same words now identify the work at hand. In §4.3.5 try the command on a different assignment. At which word would the reader need a way to find something the author has supplied?

