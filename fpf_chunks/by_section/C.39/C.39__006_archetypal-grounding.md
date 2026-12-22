---
chunk_kind: "child"
pattern_id: "C.39"
pattern_title: "Find and Develop a Way to Obtain a Result"
section_id: "C.39:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39/C.39__006_archetypal-grounding.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.39 — Find and Develop a Way to Obtain a Result"
  - "C.39:5 — Archetypal Grounding"
line_start: 89966
line_end: 90094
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

Following that Method on the permitted local records reveals that timestamps alone do not establish a shared setup. The team proposes connecting cases to equipment, shift and setup records before comparing them. This could prevent a setup difference from being attributed to the inspected object. The connecting inference fails if the relevant setup cannot be recovered.

The resulting candidate is: recover setup-linked cases, compare eligible error/non-error cases under the specialist Method, and return what the comparison supports and leaves unresolved. Result checking can use an existing qualified operation. The remaining question is whether the permitted records can recover enough comparable setups.

The comparison identifies the next question and why its answer matters to the explanation. If the team can recover the links within the permitted effort and the resulting comparison would distinguish the explanations, it has grounds to pursue that inquiry. Where recovery would take weeks or a different available record already provides the needed link, compare those continuations before committing the work. On the facts given, the cause of the errors and the value of investing in recovery remain open. Any subsequent investigation still requires permitted access and a capable performer.

#### C.39:5.2 - Preserve a performance's timing relation

A workshop wants to use a recording for timing feedback. Its constructed acceptance condition permits at most three milliseconds of movement–sound mismatch. If an available qualified recording Method already preserves that relation under these conditions, the workshop uses it and stops.

Suppose instead that the available picture and sound tracks have separate time readings. A supplied synchronization account aligns one event visible and audible in both tracks. The workshop follows that operation on the supplied marker readings:

| Marker | Picture time, ms | Sound time, ms |
| --- | --- | --- |
| Start | 0 | 40 |
| Middle | 10000 | 10042 |
| End | 20000 | 20045 |

Subtracting the initial 40 ms leaves mismatches of 0, 2 and 5 ms. Thus aligning the first event does not meet the stipulated limit at the last one.

The workshop first adjusts the constant shift using all three markers. Their offsets are 40, 42 and 45 ms; centering the smallest and largest gives 42.5 ms. Subtracting that shift leaves residuals of -2.5, -0.5 and 2.5 ms, each within the stipulated marker tolerance. A different constant shift therefore supplies a candidate correction without introducing a changing time correspondence.

The search returns that constant-shift candidate and the support question: does it preserve the required relation over the interval used for feedback, and can an available qualified editing operation apply it? A suitable calibration result or a narrower qualified interval can close the gap. Fitting the three markers does not establish adequacy between them or an achieved corrected recording. All numbers and professional inputs here are constructed, not device-performance evidence.

For repeated correction work, C.39.RO:5.1 develops this case into an operation on any nonempty finite set of marker offsets. It derives the correction and the smallest achievable worst residual, so a tighter tolerance can return an impossibility result and prompt a different correction method.

#### C.39:5.3 - Build and change connected studio methods without a framework

Continue the constructed timing case. A studio practitioner must prepare a recording for two independently available methods: movement analysis needs at most 3 ms of movement–sound mismatch, and demonstration viewing permits 8 ms. A recording engineer separately supplies a justified bound: the relative offset stays within 40–45 ms throughout the relevant interval. A qualified editing operation can subtract a constant correction without adding timing distortion. These are independent professional premises; fitting three markers supplies neither.

**Construct the needed preparation.** Work backward from what each receiver needs: a recording with a timing qualification for its interval, not merely a correction number. The marker offsets 40, 42 and 45 ms from section 5.2 suggest a constant correction. With smallest and largest offsets L and U, any constant c has a worst endpoint residual at least (U − L)/2. Choosing c = (L + U)/2 attains that bound. Here c = 42.5 ms and the bound is 2.5 ms. C.39.RO:5.1 develops the reusable calculation and its retained assumptions.

To turn that calculation into preparation, connect source tracks and corresponding marks to the offset calculation, use the separately supplied interval bound to qualify the correction beyond the marks, apply the qualified editing operation, and retain the recording's interval and timing qualification for its recipients. Over that interval, subtracting 42.5 ms from an offset in [40,45] leaves a residual in [−2.5,2.5]. The mathematical reasoning explains the bound; the engineer's premise and editing qualification supply the professional connection. Without either, return that missing basis rather than call the recording qualified.

Calculation precedes editing. During a preparation episode, it also constitutes part of the encompassing preparation being performed. The order and encompassing relation answer different questions. A reusable preparation can qualify as a composite Method under B.1.5 when its applicability, action, result and constituent conditions are established; a four-step label list alone does not establish this.

**Explain what a later practitioner does.** For these supplied premises, the instruction is: identify the receiving interval and tolerance; obtain corresponding offsets and the justified interval bound; calculate the centering correction and its bound; proceed only if the bound meets the receiving tolerance and the editing operation is qualified; apply that operation and return the corrected recording with the interval and qualification needed by its receivers. Missing correspondence, interval support or editing qualification returns that question. The general explanation tells the practitioner why these inputs are necessary and why the stop is there.

The conditional bound of 2.5 ms lies within the 3 ms tolerance for analysis and the 8 ms tolerance for viewing. Analysis can produce a movement judgement, and viewing can serve its different purpose. Their common input neither makes preparation a part of each receiving Method nor makes analysis and viewing one Method. They may use the same immutable recording independently under the stated access and resource conditions. Preparing a later recording is another application; developing another preparation method is different work.

**Tighten the tolerance for analysis to 2 ms.** The old guarantee of at most 2.5 ms leaves open whether the actual error exceeded 2 ms. Return to the observations. The two measured offsets 40 and 45 already preclude meeting 2 ms with any constant correction: their separation is 5 ms, while two residuals bounded by 2 ms can span at most 4 ms. The calculation remains correct. Its result now rules out the analysis use under this correction family; repeating the preparation cannot remove that limit.

**Who could change the preparation?** Suppose the studio can replace the editing system that applies one shift with one that also accepts changes between any two successive markers. Both can apply 42.5 ms. For the tighter analysis requirement a developer can use the ordered offsets to devise a separate correction for each part. For example, at the three markers in order, subtract 41 ms at the first two and 45 ms at the third. The residuals are −1, +1 and 0 ms. C.39.RO:5.1 derives where to divide a longer sequence and when one change cannot suffice.

Suppose the operator may run only approved instructions. Who can devise a new instruction and who may approve it? The recording engineer's old bound of 40–45 ms for the whole interval cannot establish a 2 ms residual in each part. Obtain bounds for the parts and establish what happens through the change. Qualify the proposed operation for this use (A.3.1.QM:4.1), then check the consequences of replacing the editing step within preparation (B.1.5.RS). Another acquisition method or an authorized revision of the requirement could reopen the choice.

The unchanged copy remains qualified for viewing at 8 ms. To find out what happened in the studio, follow the proposal into the approved instruction, the edit performed and the copy used for each purpose (A.15:4.2).

**Who devised the method?** The same edit could follow a template that specified the gap, a rule that the operator applied to ordered measurements or a proposal the operator developed and submitted for approval. Recover what was available before the first proposal. Who first used the extreme offsets to rule out every constant shift? Who proposed dividing the recording, and who derived the rule for placing the divisions? Follow the calculation into the first design it helped someone build or reject. An editing log alone may show only which shifts were applied. For the same inquiry in your own work, see “Who chose the question that led to this operation?” in §4.3.4.

The practitioner has obtained a conditional preparation, explicit joins to two receiving uses, an executable instruction subject to named professional prerequisites, and a selective return after change. No FPF/DPF publication or pattern form was needed. The example establishes neither improved movement judgements nor low learning cost nor the prevalence of this studio difficulty; those empirical claims require other evidence.

#### C.39:5.4 - Obtain a usable way from a source discussion

**Start with the receiving work.** An author receives a discussion about taking the consequences of reasoning seriously in action. The needed result is an explainable way to examine a proposal and decide how to continue. The author starts with what the discussion makes possible, then asks what would make the proposed action appropriate and feasible. This example adapts the first section of A. Levenchuk's historical discussion *Method Council, 19 October 2022*, keeping its constructive proposal and the added receiving conditions distinguishable.

**Recover the positive construction.** The source describes a person proposing an unusual action, exposing it to reasoned objections, answering an objection or changing the proposal, and then acting when no further objection is found in the discussion. It also distinguishes deciding what is to be learned from designing how to teach it. Merely extracting the words “logic”, “criticism” and “action” would lose the revisable proposal and the connection to a next move. Treating the anecdotes as proof of a universally successful method would add support they do not supply.

The receiving author follows the proposed way on the present material: what would the next practitioner receive? The source supplies proposing, criticizing and revising. Suppose every objection has been answered. What does carrying out the proposal still depend on, and which of those conditions can the next practitioner rely on?

**Construct the missing connection.** Keep the proposal and reasons for revising it. Name the result wanted from the proposed action and recover the conditions on which its usefulness depends. Connect each consequential claim to the grounds on which this use can rely through A.10. Obtain a separate assurance answer through B.3 only when that stronger claim is required. A critique can refute one reason, suggest an adaptation, or reveal an unanswered question; determine which it does before accepting or discarding the proposal.

When complete-enough alternatives are available, C.11 compares them on the same basis. An available next inquiry is worth doing when its attainable answer could change that choice and warrants its burden. Otherwise choose under the adequate current basis or name the condition that remains unresolved. An absent indispensable condition does not become satisfied because inquiry is costly.

**Return a usable instruction.** For this use the author can now say: state the proposed result and action; expose the reasons that matter; examine substantive objections and revise the affected proposal or reason; establish the receiving action's necessary conditions; compare the available continuations; return the selected continuation with its grounds and the condition that would change it. A sufficiently qualified existing proposal can go directly to use. If the useful result is only a proposal worth testing, keep that narrower conclusion rather than claim completed performance.

**Apply the instruction to a receiving proposal.** Use the studio proposal in section 5.3: prepare one recording by subtracting a constant correction, then use it for movement analysis and demonstration viewing. Recover the two required results and their 3 ms and 8 ms tolerances. The independently supplied interval bound and qualified editing operation support a worst residual of 2.5 ms after the 42.5 ms correction. These are the grounds for using that preparation for both uses within their respective tolerances. If the interval basis is unavailable, the same three marker readings justify only their local residuals; the next useful inquiry concerns the interval, and “nobody objected” cannot fill it. This applies the source-inspired proposal–criticism–revision connection while the established mathematical and professional suppliers provide the receiving grounds.

The author has constructed an instruction and shown its conditional application. This does not show that a person has learned the method, that the recording was prepared, or that every proposal needs a formal assurance case. A content review asks whether the source contribution and added connection are faithfully and sufficiently explained; a claim of benefit in another practice needs its own evidence.

**Change one receiving condition.** Tighten movement analysis to 2 ms as in section 5.3. The 2.5 ms bound remains correct, but it no longer supports that use; the 5 ms span of the marker offsets rules out meeting 2 ms with any constant correction. Reopen the analysis proposal and develop another warranted preparation or explain why the method cannot yet supply a recording within the new tolerance. Viewing at 8 ms remains qualified under its unchanged conditions. The proposal–criticism–revision Method also remains available for examining the replacement. If a changed calibration instead undermined the shared interval bound, reconsider both receiving uses that relied on it. Whether the uses are independent depends on what each relies on, not on their different names.


#### C.39:5.5 - Derive an operation from what would justify the result

**From a required relation to a shared operation (§4.3.4).** If two parts can each take the same two values farther apart than their permitted mismatch, choosing independently can spoil the match. Choose what they share first. To change the method, ask whether it is the *choice* that must be common, the *operation* that makes it effective or only a bound on how far its effects can diverge.

**Example of deriving the operation.** A maker wants two lengths of ribbon to match within a tolerance. The finished lengths are the quantities to relate. Their common length is the free choice. Allow both a short pair and a long pair differing by more than the tolerance. Allowing each strip either length independently would also admit a short strip with a long one.

What change would preserve the match? Moving both cuts the same distance. Align the starting edges, hold the ribbons together without stretching them and cut across both at once. A drawing showing each strip’s start and cut could invite four separate settings. One start guide and one cut through both strips show how the method binds them. Watch the cut. If the strips slip despite correct alignment, improve the grip. Revising an accurate drawing cannot hold them together.

**Change the grounds while keeping the operation.** The maker could have started by looking for a common action or by bounding the difference between its effects. Suppose the cutter now feeds both strips under tension and the materials stretch differently. The first approach suggests aligning the strips at entry. The second suggests estimating the mismatch after release even with perfect alignment. With measurements of stretched and relaxed lengths, put them side by side. Otherwise try the feed on offcuts. Could I avoid the tension or allow for each material’s recovery?

First sketches can distinguish these approaches even if both lead to changing the feed. If a colleague has already asked me to bound the mismatch, my estimate tells you how I answer. To see whether I would think of asking, look before the suggestion, when I already knew about the tension and could still change the cut.

**Keep the choice and change the operation.** Now the strips are available only one at a time. What stays the same across separate cuts? Lock a stop at the chosen distance from the cutting line and place each strip against it in turn. The stop carries the choice from one use to the next. The common cut can no longer justify the match.

Write each relaxed length as the setting plus its deviation. Include movement of the stop, placement, cutting and recovery. The setting cancels in the difference, as does any deviation common to both. Bounding each absolute deviation by half the tolerance suffices. Larger deviations can also work if their spread stays within tolerance. The spread can itself depend on the setting, as when each material contracts by a different fraction. Check the allowed range of lengths separately.

**What can I now ask?** The same argument covers any number of strips. The greatest pairwise difference is the longest length minus the shortest. Comparing each with one sample can miss deviations in opposite directions. Checking the extremes settles the question for the measured strips. To rely on the method again, bound the spread it can produce over the intended range.

**Back to devising methods.** The common cut was both a starting operation and a reason to trust the match. Keeping it in every design would hide the separate cuts. Insisting on the original justification would reject them even if I could make them. Changing the way I generate methods and the way I judge them together opens a family I can build and justify. To predict a habitual approach, try varying the operation and its grounds separately in another task.

**An example of turning a distinction into an action.** A difference that tells a performer what to do can also make the subject respond differently to a single operation. To derive both designs, locate something that changes with the difference. Use it to distinguish the cases, then ask whether it could bring about the required change itself.

I need a two-sided sign on stage facing the right way. Its orientation is the difference I have to use. I know its location. I can turn it half a turn on stage or in the storage bay. Trips between them preserve orientation. My only camera, on stage, may stay dark. A turn exchanges the two possibilities. A trip only changes where I am in doubt. In darkness, no sequence of those moves can settle the matter from an unknown orientation.

What moves with the sign? Its mounting shaft. Fit a peg to pass on the left as the sign enters the bay facing the right way, on the right otherwise. To **inform a choice**, put a switch on each side to light the corresponding lamp. Bring the sign back and turn it if indicated. To **make the correction**, try a guide on the right that engages the peg, turns the shaft half a turn and releases it. A catch holds the sign for the return trip.

Check both orientations while you can see the sign. Do the lamps tell them apart? With the guide, does the peg pass freely on the left and complete the turn on the right? Will the sign stay put on its shaft on the way back? If starting in the bay, allow for taking it out first. With the lamps you may need three trips and a turn.

**What do I lose in the second design?** Both routes can produce the required orientation. Only the first supplies evidence of the orientation on entry. If I also have to report the original orientation, I could leave the sign unturned until the first entry, record which switch it trips and only then let the guide correct it.

**How to use a predictable change for preparation or repair.** If a main operation brings a useful effect and an unwanted one, find an action that cancels the latter. Can you make it act exactly once, even if you cannot tell when to apply it? Look for a property whose successive values include a chosen value exactly once. Make the action respond to that value. Check that an early action survives the main operation in the way required and that intermediate states are usable.

**Example from computation.** I need to flip a data bit but preserve a working bit. Command A flips both. I can read neither. I can wire a pulse to flip the working bit at a chosen value of another bit. Which bit must take both values across A? Use the data bit. Set the pulse to fire on zero and call this command B. Send B, A, B. The two B commands encounter opposite values, so exactly one fires. It prepares the working bit if the data starts at zero and restores it afterwards otherwise.

No shorter fixed sequence of these commands works. It would need one A and its single opportunity for B would miss one initial value. Knowing the data bit in advance lets me omit the ineffective B. Requiring the original working bit after *every* command rules out A altogether.

**Back to the construction.** Can you change the sequence to suit a different control? Replace the data bit as control of B by a dial with an unknown initial position and period `k`. A still flips both bits and also advances the dial one place. B leaves the dial alone and flips only the working bit at one fixed position. Send B at each position. One B acts. To change the data bit and restore the working bit we need an odd number of A commands.

For odd `k`, repeat B then A a full cycle. For even `k`, omit the last A. We still visit every position but leave the dial one step short of returning. If the dial too must return, the number of A commands must be a multiple of `k`, impossible for even `k`. What must be restored for reuse can decide whether to change the sequence or invent another operation.

**How to combine a bound and an alternative explanation (§4.3.4).** To infer whether something occurred, derive the extreme observation possible in its absence. Beyond that limit you have an answer. Inside the limit, try to construct both histories with the same evidence. The bound tells you where to try. Rival histories establish which answers the evidence still leaves open.

**Example of reasoning without a record of individual actions.** The evidence consists of totals of favourable votes in groups. The same chair votes once in every group. Each other member also has one vote per group. Did the chair vote in favour at least once? All assignments of votes to people on each occasion are possible and can be combined freely across occasions. In a group of size `n`, at most `n − 1` can favour the motion without the chair. Unanimous support in any group settles the question. Zero support throughout also settles it. Otherwise the other voters can supply every favourable vote. Exchange the chair’s vote with a favourable one in any group with some support. The totals stay fixed and the answer changes. Freedom to vote anew justifies combining the assignments. If one vote binds several occasions, revisit that premise.

**What do I expect a performer to infer from “find”?** In selecting from a list I can rule out all the *listed* proposals. To exclude every possible solution I need grounds that the list covers them. If it records only previous attempts, go back to what constrains the proposals and try to construct another. Ask what the equipment permits and what the task allows before drawing either conclusion.

For example, in “find one setting that fits both observations”, each observation restricts a free setting to an interval. Intersect the intervals by taking the larger lower bound and the smaller upper bound. For closed intervals, a common setting exists exactly when those bounds meet or are in order and the interval between them contains a permitted, attainable setting. When every listed trial has failed, did the list exhaust the equipment’s settings or only the trials made so far?

**Back to the ways of thinking.** Choosing, deriving and trying can produce the same first moves. What happens after the familiar choices fail? Check what the writer meant by the list and what the performer did with it (§4.3.4). One may need help noticing the opportunity to devise a method, another practice with the operation itself. Look again on unfamiliar work while the choice is still open.

