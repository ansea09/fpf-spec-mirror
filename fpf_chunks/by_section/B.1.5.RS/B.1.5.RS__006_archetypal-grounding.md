---
chunk_kind: "child"
pattern_id: "B.1.5.RS"
pattern_title: "Evaluate a Method Replacement in Its Encompassing Uses"
section_id: "B.1.5.RS:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.RS/B.1.5.RS__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.5.RS — Evaluate a Method Replacement in Its Encompassing Uses"
  - "B.1.5.RS:5 — Archetypal Grounding"
line_start: 49150
line_end: 49207
dependencies:
  - "A.3.1"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.11.DUA"
  - "C.29"
keywords:
---

### B.1.5.RS:5 - Archetypal Grounding

#### B.1.5.RS:5.1 - Faster ordering in two encompassing uses

A team proposes replacing a stable sorting Method with a faster one that need not preserve the input order of equal keys.

One whole counts records at each key. Internal order among equal keys leaves those counts unchanged. Check the remaining input and performance conditions.

Another whole orders requests by arrival and then stably sorts by priority. The second sort must preserve arrival order at equal priority. One permitted reversal of two such requests with different arrival times defeats the guarantee. The implementation might pass every random benchmark.

Keep the stable sort or try one sort on a compound key. Compare priority first, breaking ties by position in the original arrival sequence. Given that sequence, this puts each request where the two sorts would put it. Using timestamps alone to break ties could leave the order of two equal-priority requests open if they share a timestamp. Does the encompassing method allow any way to produce the required order, or does it call for the two specified operations? In the latter case adopting the single sort would change the method even if every request kept the same position. Compare the cost of obtaining the positions as well as the cost of sorting.

Now suppose both implementations meet every result and timing requirement, including the time to obtain the positions. If both the method and the agreement leave the choice to the service, it may use the faster implementation throughout. If the agreement gives each caller the choice, withdrawing the two sorts breaks the agreement even if the ordered requests remain the same. To leave that choice open, can the service keep both implementations available and preserve the arrival sequence until the caller decides (§4.1)?

#### B.1.5.RS:5.2 - A bounded estimate and a threshold decision

A constituent estimates a quantity with absolute error at most 2. A receiving whole can establish a strict ordering between two alternatives when their estimated values differ by more than 4 and both estimates satisfy that bound.

Another whole must decide whether the quantity exceeds 100. At an estimate of 99 the error bound alone gives the enclosing interval [97, 101]. It leaves the decision open. A separate bound on admissible values may settle the threshold even without a more accurate estimate. At an estimate of 95, the same error bound puts the whole interval below 100 and can settle that decision.

The change from “estimate the quantity” to “support this decision” makes the scope of replacement explicit. The threshold is stipulated in this constructed example; the pattern does not supply a rule for choosing it. Return to §4.3 to decide how much accuracy the next use requires.

#### B.1.5.RS:5.3 - A quicker observation during coordinated work

Could snapshots replace continuous observation as a group responds to its leader? A snapshot can show the pose at the instant of capture. Establishing that the group held it throughout the interval requires further grounds.

Could a cue appear and its response window close between snapshots? For the proposed schedule, identify what the participant must decide at each opportunity, including whether to wait. Which possible courses could give the participant the same snapshots and timing information by then? What response, including any permitted wait, could still work in time on every one of those courses? If none works throughout, those observations alone cannot guarantee coordination. Two possible courses requiring incompatible responses suffice to show this, but even if every pair admits a response the whole group may admit none. Check that the participants can carry out their choices together (§4.3). A difference visible only after the window closes may still explain a failure. Check for synchronization or another timely source. Try a shorter interval or revise the sequence. Extending the cue can help only if a snapshot can still reveal it in time. For each replacement, check both what the participants could coordinate in time and what the observations would still establish about their performance (§4.3).

Suppose either way of observing the group gives the evidence needed. Recording snapshots saves one minute in isolation. But continuous recording leaves the camera ready for the next test, saving five minutes of setup there. With the tests back to back and no other change, switching to snapshots costs four minutes overall. If the next test uses another camera either way, the one-minute saving remains. Which test must follow (§4.3)?

#### B.1.5.RS:5.4 - Can a faster report spoil a correct decision?

For example, a print shop inspects every proof before ten. At ten the automatic controller must start the press if the current proof passed and hold it if it failed. It reads one input at that instant, either the current verdict or a blank. For each of the three possible inputs it always issues the same command, start or hold. Under the old delivery method every pass arrived before ten and every failure later. The logs show starts on passes and holds on blanks, with both inputs observed. Exactly two rules fit every entry. One starts on any verdict. The other starts only on a pass.

The proposed method delivers every verdict before ten. The controller could now decide by the verdict. Can the shop leave its rule unchanged? The new input is a timely failure. The first rule starts the press on that input, the second holds it. The record alone therefore gives no guarantee for the unchanged controller. If we need to know which rule is active, check its instructions or a record of its response to a timely failure. If still needed, supply that input in a rehearsal with the press disconnected and the same decision logic, and inspect the command. Another timely pass would leave both predictions intact.

Suppose instead that the shop can adapt the input but cannot inspect or test the controller. The input may stay blank when there is no permission to start. Pass a positive verdict through and leave the input blank on failure. Both rules now work. Keep the actual verdict and time in the inspection record. If the controller itself has to display every verdict as soon as it arrives, this adapter fails that second use.

Now allow either verdict to arrive late, with no earlier clue to the outcome. A blank would require a start in one case and a hold in the other. Even rewriting the rule could not guarantee both.

A successor who inherits only “all failed proofs were held” may repeat every recorded test without ever trying the new input. Preserve what the recipient could observe at commitment, what made other inputs impossible and what was learned later. When that earlier restriction changes, try to generate a case it used to exclude (C.40 §4.2).

**Must the adapter send different messages (§4.3)?** Suppose instead that the controller starts a check on receiving a completion notice and reads the verdict directly from the inspection record. One notice can serve both results if that record already holds the current verdict and the controller acts on it correctly. If the same notice and an empty record at ten are possible on both a pass and a failure, with no other clue, the notice alone cannot tell it which command to issue.

#### B.1.5.RS:5.5 - Which parent can we keep when the reports arrive in a different order?

A developer will use one candidate method as the parent of the next proposal. Rank four candidates A, B, C, D from best to worst. Choose after two reports. B must arrive before A and D, and C before A. B has two required successors, so it is certain by two. A has two required predecessors, so it cannot arrive before three. B wins.

Now remove just the requirement that B precede D. The latest B and earliest A now both have position three, in different orders. No fixed count guarantees B. In the order C, D, B, A the first two give C. In B, C, A, D the first three give A. Yet choosing at two if B is present and at three otherwise guarantees B. Since B still precedes A, we can stop as soon as B is present at an allowed count (§4.3).

Could two observers of the same stream have found C best at two and A best at three? No. If C won at two, C and D arrived first. B must then arrive before A, leaving A fourth. To check several claims about one stream, use B.1.4 §2.1.

**Could the stop itself guide a second participant (§4.3)?** Keep the ranking. Suppose only B, C, A, D and C, B, D, A can occur. The developer sees the names and may stop at two or three. Only a colleague can choose the parent. The colleague knows the two possible orders and sees the count at the stop, but has to choose by position without seeing the names or learning anything else about the order. As before, the choice must be the highest ranked candidate then present, and we want to keep B.

Stopping at two whenever B is present would always stop at two. B could be first or second. Instead stop at two if B came first, at three otherwise. In the second order A is still absent at three. The colleague takes the first report at two and the second at three. Now admit C, B, A, D as well. In this order and in B, C, A, D we must stop at two to keep B. No choice of position on that signal can work in both. The colleague needs another distinction or the team must change the arrangement.

**When does the order affect the ranking itself?** Consider three reports. X must precede B and always beats B. A beats X if it arrives last and loses to X otherwise. After two reports X must be present. If A is present then, it cannot be last and X beats it. X therefore wins at two. Treating an early A and its best result as independently available would have ruled out this guarantee (§4.3).

