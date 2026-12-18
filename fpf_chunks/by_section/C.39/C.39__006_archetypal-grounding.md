---
chunk_kind: "child"
pattern_id: "C.39"
pattern_title: "Find and Develop a Way to Obtain a Result"
section_id: "C.39:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39/C.39__006_archetypal-grounding.md"
commit_sha: "61422ebbcebd40e5d5b9b37b3e800fb8c12d4802"
heading_path:
  - "C.39 — Find and Develop a Way to Obtain a Result"
  - "C.39:5 — Archetypal Grounding"
line_start: 89365
line_end: 89520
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

**Example of building a relation into an action.** A maker wants two lengths of ribbon to match within a small tolerance. Their common length can be anywhere in a much wider interval. A small error in either of two separate cuts can spoil the match. What change would leave it intact? Moving both cuts the same distance. That suggests a single operation that moves both cut positions together. Align the starting edges, hold the ribbons together without stretching them and cut across both at once. The common start and common cut secure the match to the accuracy of alignment, holding and cutting. Leave room for error at both ends of the allowed interval. If one ribbon contracts on release, compare the relaxed lengths and reconsider how to hold or compensate for the stretch.

**Why link the cuts?** Suppose the maker wants to allow both a short pair and a long pair. The two lengths differ by more than the matching tolerance. Any rule that allows each strip its two lengths independently also allows a short strip with a long one. If the maker needs only one pair of a preset length, separate cuts to a sufficiently tight tolerance could do. To let the length vary freely from pair to pair, the maker can leave the choice open and link the cuts.

**The same example, from the description to the work.** The maker describes the method in words and then draws it. A drawing with a start line and a cut line for each strip could invite four independent settings. A single start guide for both strips and one cut through both convey what the method relies on. Watch the maker use the guide. If one strip slips, the drawing can be accurate and the work can still miss the tolerance. Changing the drawing helps someone recover the method. Keeping the strips aligned during the cut calls for a way of holding them together.

**What carries over.** Ask what the method secures by construction, how its representation communicates that choice and what the performer has to maintain during the work. A failure at any of these points can spoil the same result. To choose a repair, establish where the relation was lost.

**Example of predicting what I will try and deciding how to prepare.** Two ways of devising methods could have led me to the common cut. Do I usually look first for an operation that will act on both strips together? Or do I start by working out how far apart the finished lengths could be?

I need a change that leaves the common cut available but puts my reason for trusting it in doubt. Suppose the new cutter feeds both strips under tension, and the materials stretch differently. On the first account I would try to align the strips as they enter the cutter. On the second I would estimate the mismatch after release even with perfect alignment. My first sketches and trials could help distinguish these accounts even if both led me to change the feed.

**What if the question came with the job?** Suppose a colleague has already asked me to bound the mismatch after release. My estimate now tells you how I answer that question. To see whether I would think of asking it, look for an earlier occasion when I knew about the tension, had yet to choose a cut and had received no such suggestion.

**How the same comparison helps me prepare.** When choosing where to align the strips, I can ask *when will the lengths be compared?* For a match after release, I need to allow for how the materials recover. If I have the measurements, I can put the stretched and relaxed lengths side by side in my sketch. Otherwise I could try the feed on offcuts. If the difference would spoil the match, could I change the feed to support the strips without tension or work out a separate allowance for each?

**What carries over.** Vary what makes your usual operation reliable while leaving it available. Use that change to predict what you will notice and to decide what you want to be able to tell in time to reconsider.

**Example of a choice that shapes both invention and judgement.** Suppose the maker has tried several ways to hold the ribbons. All rely on cutting both at once. Now the first strip has to leave before the second arrives. The maker’s table already has a stop that locks at a chosen distance from the cutting line.

The common cut helped the maker match the finished lengths. What could stay the same across two separate cuts? The distance from the stop to the cutting line. Lock the stop, place each strip against it in turn and cut at the same setting. The old argument about moving both cuts together leaves open how well this will work.

How far can each relaxed length depart from that setting? Allow for movement of the stop, placement, cutting and changes on release. If each departure is at most half the matching tolerance, even errors in opposite directions leave the lengths within tolerance of one another. If that bound is too hard to meet, how far apart can the two errors be? A shift common to both cancels in the difference. It still matters for keeping both lengths inside the allowed interval.

**What carries over.** The common cut was both the starting point for every design and the maker’s reason to trust the match. Accepting only designs justified by a common cut would rule out separate cuts before the maker even checked the errors. A new argument about errors would leave the maker just as stuck if every design still called for cutting both at once. The change in delivery gave the maker a reason to revisit both choices. The equipment was there all along.

**Example of choosing how to reason before choosing a setting.** Suppose the maker wants any two strips in a batch to match. Leave the stop setting open. Express each strip’s relaxed length as the stop setting plus its deviation from that setting. Subtract one length from another. The common setting cancels, as does any change in deviation common to both strips. How far apart can the deviations be at each setting? For example, suppose one strip contracts by 1% of the cut length on release and another by 2%. If both cuts follow the setting exactly, doubling it doubles the mismatch. Does that ever put the pair outside tolerance? If every pair stays within tolerance throughout the available range, the maker can choose the setting on other grounds, including how long the strips need to be.

**Which checks could the maker leave out?** Suppose the maker allows a difference of at most 2 mm between any two relaxed lengths. Each strip is within 2 mm of a sample strip. One could be 2 mm shorter than the sample and another 2 mm longer. They would be 4 mm apart. The maker needs to know how far apart any two lengths can be. For an existing batch with known lengths, compare the longest with the shortest. Every other pair differs by at most that much.

**What carries over.** By leaving a choice open you can discover which effects cancel and which still need investigation. Ask what would make a decision fail even after all your proposed checks passed. That failure can tell you what to compare instead. Here the maker can check a batch by its extremes. To rely on the cutting method for future batches, the maker still needs grounds for bounding the spread of the lengths it will produce.

**Example of inventing an operation from a recurring difficulty.** I need to present a two-sided sign with a specified face towards the audience. Before the curtain rises I can move the sign between the stage and a storage bay, and I can turn it half a turn at either end. I know where the sign is. My only view of its face comes from a camera on stage. It sometimes gives a clear view but can remain dark throughout the preparation. Moving the sign between the two places preserves its orientation.

With a clear view I know whether to turn the sign. What could keep me from finishing on time? I could still be in doubt on stage or in doubt in the bay. A half turn exchanges the two possible orientations. A trip changes where I am in doubt. Every action can leave me in one of these two situations, however often I try.

**Where could I end the uncertainty?** Suppose I have room to change the mechanism in the bay. What moves with the sign as it turns? Its mounting shaft. I could fit a peg to the shaft so that it passes on the left as the sign enters the bay with the required face towards the audience. With the other face towards the audience it passes on the right. Put a switch on each side and have the peg light the corresponding lamp. Whichever lamp lights, I know how to finish. Return the sign to the stage and give it a half turn there if needed.

**Could the trip itself put the sign the right way round?** The two starting orientations call for different turns but the same final orientation. Where could I apply a force in one case only? The peg passes on the right only when the sign needs turning. Try a guide there that engages the peg, turns the shaft half a turn and releases it as the sign seats in the bay. A catch holds the sign in the desired position for the return trip. With either design, check the mounting while you can see the sign. Try both orientations. Does each lamp identify the face correctly? With the guide fitted instead, does the peg pass freely on the left and complete the turn on the right? Check that the sign keeps its orientation on the trip back. If the sign starts in the bay, allow for taking it out first. With the lamps, I may need time for three trips and a half turn.

**What carries over.** Work back from what you need to achieve after an action. The same difference can guide a choice or produce the desired change directly. Check which facts you will still need afterwards. For example, if I also have to report the original orientation, I could record which switch the peg trips on first entry before the guide turns the sign. For that to work I would leave the sign unturned until then.

**Example of designing an action that can serve as preparation or repair.** I want to flip a data bit and restore a second bit, the work bit, to its starting value. I cannot read either bit. My only command A flips both. If I use A once, a second flip of the work bit alone would restore it. The hardware lets me add a pulse that flips the work bit at just one setting of a control bit and does nothing at the other setting. I can send the pulse at either setting. How could I make sure it takes effect exactly once?

Try sending the pulse once before A and once after. What changes predictably between those two occasions? A flips the data bit. Use that bit as the control. If the pulse acts at zero, it must do nothing at one. Check the other starting value. It calls for the very same setting. I wire the new command B to flip the work bit when the data bit is zero. B leaves the data bit alone.

* If the data bit starts at zero, B can prepare the work bit. A then restores it. A final B has no effect.
* If it starts at one, the first B has no effect. A flips both bits. Now B repairs the work bit.

I can always send **B then A then B**. With these two commands I need all three sends for a fixed sequence. To flip the data bit in two sends I would have to use A once. The one remaining B would miss one of the two starting values whichever order I chose. Knowing the starting data bit would let me choose between **B then A** and **A then B** and save one send. If another operation needs the original work bit after **every** command, I cannot use A at all. Starting with the original value, each use of A would change it. I could change the equipment or check whether the other operation can wait.

**Variation on the example.** Suppose the only control available for B is a dial with three positions. A still flips both bits and also advances the dial from 1 to 2, 2 to 3 or 3 to 1. B flips the work bit at one position of my choice, fixed when I build the tool. It leaves the dial and the data bit alone. I cannot see the starting position, which could be any of the three. If I wire B to act at 1, a turn from 2 to 3 defeats B, A, B. Whichever position I choose, one possible turn misses it.

How can I make sure B gets its chance? Take the dial through a full turn, sending B once at each position. Exactly one B will take effect. Three repetitions of **B then A** give me three flips of the data bit and four flips of the work bit. The data bit changes, the work bit returns to its original value and the dial comes back to where it started.

**Back to method design.** You can use a predictable change in one property to control the effect of another action. An apparent need to change the tool can disappear when you vary the sequence. To invent the action, derive the response you need before looking for something that could produce it. Writing out the changes side by side may help you notice the property. Did you use the property to devise the operation, or did you first try sequences and then use the property to explain a success? To investigate a change of paradigm, follow what you try and how you justify your choices while the answer is still open on other tasks too.

**Example of varying an explanation while preserving the evidence.** In two groups of three voters, the same chair took part in both votes. The other voters were different. Each person could vote either way, independently of the other voters and of any previous vote. Both groups recorded two votes in favour. Did the chair vote in favour at least once?

You can reason this out without writing anything down. The totals are the observations to preserve. Whose votes they count is open. First give both favourable votes in each group to the other voters. Now exchange the chair’s vote with one favourable vote in just one group. Both histories fit the observations, and the answer changes.

**Another way to reason in the same example.** Suppose you want a method for any number of such groups of any size, each including the chair. What is the greatest support a group can record if the chair never votes in favour? One less than its size. If any group voted unanimously in favour, the chair voted in favour at least once. If no one voted in favour in any group, the chair never did. In every other case the remaining voters can supply all the favourable votes in every group, and there is at least one vote to exchange with the chair’s. Freedom to vote anew makes these assignments possible together. If one vote binds several occasions, check that freedom again.

**What carries over.** One method constructs rival accounts for a given report. The other derives a limit under one answer, then uses the rival accounts to establish exactly where the evidence runs out. The second line of reasoning tells you where to use the first. Finding both on this task gives you two methods to try elsewhere. To tell whether someone habitually generates methods in either way, you would need to see how they tackle other questions while the choice is open.

**Example of a choice left open by a few words.** In my notebook I wrote “Find one setting that fits both observations.” The only values listed are 2 and 4. According to the instrument model, exactly the settings from 1 through 3 agree with the first observation and those from 3 through 5 with the second.

What did I mean by *find*? If 2 and 4 are the only settings the instrument offers, the list is complete. Neither fits both observations. If I listed only the settings tried so far and am free to choose any setting from 1 through 5, I can derive a new candidate. To fit the second observation I need at least 3. To fit the first I need at most 3. The common value 3 fits both.

**What did I take for granted when writing the note?** I could check how I obtained the list. Did I copy every setting from the instrument or just the entries in a trial log? What did the performer do with the note?

Suppose the instrument takes any value from 1 through 5 and the task lets the performer choose any of them. The performer knows both facts. Will they treat the list as exhaustive or simply check familiar choices first? The two tests could be identical. Once both fail, the first approach leads to stopping. The second leaves room to derive a new setting. A task confined to the two listed settings would give the performer a reason to stop either way.

**Back to the method.** Under what circumstances does the familiar operation settle the question? One successful test can establish that a suitable choice exists. To rule out every choice by testing a list, first establish that the list covers them all. That gives me an occasion to reconsider, just before I conclude that nothing works. In my notes I can distinguish the settings I tried, the ones the instrument offers and the ones the task allows. If I already recognize the need to devise another candidate but cannot derive it, I can practise combining bounds. To see which change helps, try the same reasoning on unfamiliar work.

