---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:4 — Solution"
line_start: 54490
line_end: 54595
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:4 - Solution

**What must happen, and by when? → What can each command still do? → Which situations could give us the same indication? → Who can choose the form of command, and when? → What must the instrument tell us? → Can we still obtain, send and use it? → What will show what actually happened?**

#### B.5.MPC.IC:4.1 - Work back from the physical effect

Identify the original reference, what counts as completion and the range of acceptable results. Which limits also hold on the way? Does the result have to last? Follow any earlier instructions that could still take effect. Two actions can commute in their final effect and pass through different intermediate states ([C.43.CT §4.4](https://fpf.tools/C.43.CT:4.4)). Section 5.2 tests a limit along the way.

Try an existing arrangement if you have one. Otherwise start with one permitted situation. Work back from the required effect to a setting the device accepts. Vary the conditions within the job’s limits. If the command works throughout, check what further choices or observations you owe. Where it can fail, try another command or trace the difference to a quantity an instrument could detect in time to act. Establish what the instrument responds to, when it responds and which indications it can give, including errors and a missed reading. Use the [measurement relation](https://fpf.tools/C.16.MR:4). Include the effects of the observation itself. Who gets to see the reading, what else do they know and what can they still change by then?

For each situation work back from the required effect through the physical operation to the settings that the device accepts. Include units, range, rounding, timing, reference changes and any restrictions on use. With an uncertain response keep a setting for a guarantee only if **every** response it can produce achieves the intended effect within the stated limits. If the setting changes the possible responses, use its own continuations. For a limit on risk rather than a guarantee, [compare the chances and consequences](https://fpf.tools/C.43:4.4) under each proposed rule.

#### B.5.MPC.IC:4.2 - Decide when the form of command may change

For a guarantee, take the situations that the operator could still face on **one and the same information**, including what the operator knows about the job. Within each form of command keep the settings that work throughout this group. Compare what remains for different groups.

* **Fix the form before the report.** Keep a form only if it leaves a setting in every group still possible when we commit. We may use different settings on different reports.
* **Choose the form on receipt.** In each group select a form with a working setting there. The form can vary from group to group.
* **Leave the operator free to choose a form.** In each group supply a setting for each form we promise. If the operator may also choose the setting, check every setting on offer.

At each choice one answer must serve all situations the decision maker still cannot tell apart. A missing setting therefore defeats that choice. Conversely these instructions suffice for one decision if we can put them into effect together, the report reaches the operator in time and the choices in different groups are independent. One arrangement must actually provide the modes on offer. A switch can take time or change the reference. Include that operation before comparing commands. If committing to a form changes what can be observed, determine the possible readings and settings anew for each commitment.

**Who sets the value?** If one agent selects the mode and another sets the value, what can each tell and [who can issue or override the order](https://fpf.tools/A.13:4.1)? Group the cases by what the first agent can tell in time. Where the designer can prescribe a choice, try a mode for each group that is available throughout it. Where the first agent is free to choose, include all promised options together. Follow each through the equipment and the messages. A switch may take effect late. If the choice of mode itself is promised, check that it takes effect too. Group all the resulting situations by what the second agent can tell in time. Include the mode only if that agent can establish it. Keep the inputs the second agent can give that work throughout the group under the mode in force in each case. The same input can have different effects in different modes. An empty list defeats that choice or offer because every input can fail in some case in the group. If choices across groups are independent and the agent can select and apply a surviving input for each group in time, every case is covered. Otherwise check the [joint restrictions](https://fpf.tools/C.32.LCA:4.4) too. Where the designer can choose, try another rule for selecting the mode. To rule out the division, exclude every allowed assignment. The same test applies within one organisation. When one controller makes both decisions, check what it retains from the first.

**Which reports could we replace with the same signal?** Hold the other information, timing and means of acting fixed. For each report list the commands that work throughout its group. If the signal no longer tells the operator which of these reports occurred, the commands that remain are exactly the intersection of the lists. A command missing from one list can fail when that report occurs. A command on every list works regardless of which report occurred. If the operator must remain free to choose the form, look for each promised form **after** intersecting the lists. A form available on every report separately may have no single setting that survives. Where the test fails, which cases must the instrument or another source still separate in time? Section 5.1 shows what the sender must still be able to distinguish. Receiving several readings together is a different change. Keep only situations that could give the whole set of readings and find the commands that work throughout those situations. A combination ruled out by the model needs no command in the plan. If it occurs, check the readings and the model (C.16.IR §4.4) before relying on either.

If a command must go out before the last reading, apply the same test to what can be done now. Keep an early move only if the remaining work is possible after each outcome with the information then available. Check for [commitments shared by several decisions](https://fpf.tools/C.43:4.3).

#### B.5.MPC.IC:4.3 - Which indications can share a signal?

Separate what the instrument can tell from what it passes on. Start with one final command, a fixed physical arrangement and a finite choice of instructions. Suppose the sender can assign any reliable signal to each possible reading, the operator gets only that signal and the assignment changes nothing else. Count different signals, including any meaning assigned to silence at a known time.

For each reading, which instructions work in all situations that could give it? An instruction names a form and a setting, or one setting for each form the operator may choose. Before counting signals, check that the appropriate entry can be used for each form. If the form remains hidden from the agent entering the value, [check for a common input](https://fpf.tools/B.5.MPC.IC:4.2). The sender cannot base the signal on an unobserved fact, even if it would be easy to act on that fact.

For each instruction list the readings it serves. Select enough lists to cover every possible reading. **Each selected instruction needs just one signal.** Agree on its meaning in advance and send the signal of a selected list containing the actual reading. Conversely every successful scheme using only the signal tells the operator what to do for each signal, so its instructions must cover the readings. The fewest lists covering them give the fewest signals. If the form must be fixed first, solve separately for each possible form and compare.

For a small problem take a reading still uncovered. Try each instruction serving it, dropping all readings that instruction serves. Continue until all are covered or a reading has no instruction. Compare the completed choices. Any cover must have taken at least one of the alternatives at each such step. A set of readings no two of which can share an instruction gives a lower bound. Matching it suffices. Pairwise compatibility alone need not give one instruction common to the whole group.

**How much margin would another signal buy?** Suppose we need to stay within a closed tolerance and prefer more room for error. With a finite nonempty set of readings and instructions, find for each feasible pair the margin we can guarantee. Use the least distance, on a common scale, to a tolerance boundary over all compatible effects, including every choice we owe the operator. Use the greatest lower bound if there is no least distance. Compare margins only among instructions that still meet the other terms of the job, including any limits during execution, deadlines or prior commitments about who chooses the form of command.

For a proposed margin keep a reading on an instruction’s list only if the pair guarantees at least that margin. Can we still cover the readings with the available signals? If even zero fails, we cannot promise the tolerance. Otherwise try the distinct margins in decreasing order. The first one we can cover is best: the guarantee of any assignment is the smallest margin among its assigned pairs. Adding a signal helps precisely if it permits a cover at a higher margin. Even with a distinct signal for every reading we cannot exceed the best margin at the most restrictive reading. To preserve the best result **at each reading**, retain only instructions attaining that reading’s own maximum and cover again. Respect any prior commitment to a form throughout (§5.1).

**What if the operator will know more?** Give each signal the meaning of a [rule for using that later information](https://fpf.tools/C.39:4.3.4.13). For each later fact choose an instruction that works whenever that fact and the signal can occur together. Cover the sender’s possible readings with these rules. Keep earlier commitments the same across the later facts they precede.

Suppose the operator will know the required move when choosing the setting. If the sender knows it before reporting, we can reuse signals for different moves. With free independent assignments the largest of the separate minima suffices and the most demanding move needs that many. If we must fix one form before learning the move, find that largest minimum **for each fixed form**, then compare the forms. Choosing the better form separately for each move could leave us with no single mode to install. If the sender must report before learning the move, each signal needs a rule for all moves still possible with it.

If some signals cannot be given or might arrive alike, follow the proposed assignment through the actual channel. At each received indication repeat §4.2 with everything that can produce it. When changing the report also changes preparation or timing, [compare the resulting arrangements](https://fpf.tools/C.32.LCA:4.4) afresh.

#### B.5.MPC.IC:4.4 - Should we set a position or add a movement?

For each form, establish what remains of earlier changes. A target replaces their effect on the quantity it sets only if the operator can reach it. An increment adds to the value then present. Trace later changes and any limits along the way for both.

Suppose a device executes one command exactly once and without error: it reaches the absolute position `q` or adds the increment `c`. Use integer counts on one axis without wraparound. Both operations finish in time. Apply the limits below to the net movement from the specified start to the specified deadline. With a known distance `h > 0` per count and inclusive limits `L` and `H`, round `L/h` up to `m` and `H/h` down to `n`, leaving integers unchanged. If `m > n`, no whole count will do.

For each possible history express the original start as `x` counts from the zero used for execution. Let `u` be the signed movement already made when the new command acts and `v` the further movement after it finishes up to the deadline. Assume no other movement during execution. Neither the possible histories nor their timing depends on the choice of command here.

* **Set the position.** The device ends at `q + v`. Subtract the start. To have `m ≤ q − x + v ≤ n`, set `q` between `m + X` and `n + X`, where `X = x − v`.
* **Add a movement.** The total is `u + c + v`. Choose `c` between `m − U` and `n − U`, where `U = u + v`.

Keep the contributions of **one history** together before taking extremes. For bounded counts still possible on the operator’s information, intersect the intervals. The largest lower limit and smallest upper limit give

* `m + max(X) ≤ q ≤ n + min(X)`;
* `m − min(U) ≤ c ≤ n − max(U)`.

Check for an executable command in each interval you need. With unrestricted integer settings a spread of at most `n − m` in the relevant quantity is necessary and sufficient. For a variable scale or a restricted range, recover the allowed settings in each situation first. If the command affects what else can happen, start again from §4.1.

**Would an exact position reading settle the choice?** If we know the position `y = x + u` from which the device will act, then `X + U = y`. Setting `q = y + c` gives the same endpoint as adding `c`. We still have to find one of them. Knowing the sum need not tell us either term. Moreover a command that fits as a target might not fit as an increment. Check the time available for conversion and execution and any limits on the way.

A delayed instruction to add a known amount can be part of `u` or of `v`. If it will act once by the deadline either way, moving that contribution from one to the other leaves `U` unchanged. The absolute command replaces the earlier position, so only the part **after** the setting still adds to the endpoint. If the earlier instruction can itself set a position, follow [both orders](https://fpf.tools/C.43.CT:4.4) instead of counting it as an addition. Section 5.2 compares the two forms when the order is unknown.

##### B.5.MPC.IC:4.4.1 - What does the freedom to choose cost in signals?

Require the same exact move of `k` counts throughout. Suppose a finite nonempty set of pairs `(X,U)` remains possible. The sender can determine the pair when reporting. The operator knows `k` and has no other clue to the pair. Use the free assignment of §4.3. All settings needed below are available, in time and on either route.

Make a table with one row for each possible `X` and one column for each possible `U`. Mark just the pairs that can occur. Across a row one setting `q = k + X` works. Down a column one increment `c = k − U` works. With the same required move throughout, no target serves two rows and no increment serves two columns.

* **Fix the form first.** To set positions we need one signal per occupied row. To issue increments we need one per occupied column. We can choose the smaller number if either commitment is open to us.
* **Let the signal select the form.** Cover the marks with as few rows and columns together as possible. Each signal can direct one target or one increment and so can cover at most one such line. Conversely give each selected line a signal and send either one where two cross.
* **Leave both forms to the operator.** The signal must supply both the row and the column. A separate signal for each occupied cell is necessary and sufficient when the setting for the chosen form can be applied. Suppose instead that one agent picks the mode freely and another must enter a number without learning which mode will apply. Even knowing the cell, that agent needs the same number to work both ways (§4.2). Here `q − c = X + U = (x − v) + (u + v) = x + u`. The same number works in that cell exactly when the count just before execution is zero.

For the middle choice try a row or a column through any uncovered mark and continue as in §4.3. Marked cells in distinct rows **and** distinct columns require different signals. If you find as many such cells as lines in your cover, you have proved the minimum. For a large table use [bipartite matching](https://math.mit.edu/~goemans/18433S07/matching-notes.pdf#page=2). A mark joins a row to a column. A matching selects marks with neither end in common. By Kőnig’s theorem a maximum matching has as many marks as a minimum cover has lines. Given a maximum matching, start from the unmatched rows. Follow marks outside the matching from rows to columns and matched marks back to rows until no further line is reached. Take all unreached rows and reached columns. Every mark from a reached row leads to a reached column. For a matched row, its matched column is the one from which we reached it. Each reached column brings its matched row with it if it has one. A reached unmatched column would give a path on which swapping matched and unmatched marks increases the matching. Thus each selected line meets a different matched mark and all marks are covered. Compare the three choices on the same observations in §5.1.

**What can the sender establish?** Even a sender with the raw readings may have no way to anticipate a later movement. Group the cells by the readings that could actually reach the sender. Still assume the operator has only the signal to go on. For each reading crossing rows, a position setting is out. If it crosses columns too, no command works. If it lies in one column but crosses rows, we have to take that column. Likewise take each forced row. For the middle choice, cover the remaining single cells that still need an instruction. This works because every reading spanning several cells has already forced its only line. For a nonzero tolerance a command can serve several rows or columns. Use the intervals in §4.4 and cover readings with the instructions they actually admit.

#### B.5.MPC.IC:4.5 - Where must a calibration display change?

A calibration service can measure the effect of one step before learning which move the operator will need. A code can tell the operator which command to use for each move. How few codes can we offer?

Suppose the service knows the exact value of one parameter on a bounded closed range, every target is possible throughout and each usable command works on a single closed interval for its target. Take finite lists of targets and commands. A rule covers the intersection of its commands’ intervals. To minimize the number of reliable signals, cover the range with as few such intervals as possible. Any successful scheme covers it. Conversely the reporter can send the signal for any selected interval containing the parameter.

Start at the left end. Among intervals containing it, choose one reaching furthest right. Continue from the end reached until the range is covered. Replacing a shorter extension by this one preserves everything still needed to its right ([C.29.1 §4.4.2, “How few records suffice?”](https://fpf.tools/C.29.1:4.4.2)). With finitely many closed intervals, reaching further without a gap requires an interval containing the end reached. If none covers the start or none extends a still incomplete cover, the guarantee fails. If the commands can be chosen independently, take the furthest reach from that point for each target. The shortest of those reaches is both attainable and the limit for a single signal. If choices constrain one another, compare only feasible combinations. [B.5.MPC §5.1](https://fpf.tools/B.5.MPC:5.1) works through the cover and the display test.

**Can the instrument make the switch?** Suppose the selected rules cover successive closed intervals, and two neighbours overlap on `[L,R]`. If every reading error from `−e` to `e` is possible, which true values can give a reading at the switch `t`? For an interior switch with the full error range, the values run from `t − e` to `t + e`. Readings on either side can come arbitrarily close to the same extremes. Both rules must cover that whole interval. Hence `L + e ≤ t ≤ R − e`. Either rule works at the switch. For a rounded display put an actual boundary there. Choose the boundaries together in order. Near a range limit or with restricted errors, use the actual compatible values for each reading. Failure to place the switches rules out that arrangement. To exclude every choice based on the display and target, find a displayed value and target for which no command works throughout.

To design the codes with reading error already known, try covering the possible **readings** instead of the true values. For each reading use only commands that work over the whole range of true values it admits. If these new ranges of suitable readings for the rules are closed intervals, the same argument applies. With a stepped display and finitely many ordered readings, take the first uncovered reading and extend as far as possible, provided each rule serves consecutive readings. If a rule can serve two readings but not one in between, return to §4.3.

#### B.5.MPC.IC:4.6 - Can we rely on the result?

Follow the proposed instructions forward. Work back from the required effect to times when the operator can still act, then through decoding, communication and measurement. Recompute the remaining movement at those times. A longer measurement may reduce reading error but leave too little time to issue a correction.

What would we still have to observe to establish delivery, the order of events or the reason for a failure? An indication sufficient for choosing the command can omit the very distinction needed for that other purpose. Before removing a reading, [check who else uses it](https://fpf.tools/MMP.22:4.4). If two histories would give the same final reading, [look for a trace](https://fpf.tools/B.5.MPC.R:4.3) before they become indistinguishable.

Stop when a feasible arrangement meets the commission. To recommend one, compare the cost and time of measuring, communicating, keeping command forms available and executing them against the alternatives. If all fail, use the incompatible demands to decide what to change. A smaller stock of signals alone need not save a single operation or shorten the response time.

**What could we afford to pay for another mode?** Compare two workable plans for the same jobs, deadlines and rights. Before crediting a purchase, ask how much work we could already dispense with using the present equipment. Against the best such plan, which observations would actually disappear? Suppose the extra mode costs `F` to provide for the period. On each of `N` occasions it would save an observation costing `a` and require switches costing `b` altogether, including any return to the original mode. If all other costs agree and these costs add, we can pay at most `N(a − b)` without losing money on the change. For `a > b` the fewest such uses needed to recover `F` is `F/(a − b)` rounded up to a whole number. If `a ≤ b`, no number of uses recovers a positive `F`. The saving must cover `F` even at the least favourable possible use if we promise no loss. Count any time spent switching against the deadline on each occasion. If costs are shared or the jobs change, [compare the whole alternatives](https://fpf.tools/C.11.CRC:4.2). Section 5.1 shows when the purchase changes which observations we can dispense with.

