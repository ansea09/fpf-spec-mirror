---
chunk_kind: "child"
pattern_id: "B.1.5.RS"
pattern_title: "Evaluate a Method Replacement in Its Encompassing Uses"
section_id: "B.1.5.RS:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.RS/B.1.5.RS__006_archetypal-grounding.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "B.1.5.RS — Evaluate a Method Replacement in Its Encompassing Uses"
  - "B.1.5.RS:5 — Archetypal Grounding"
line_start: 45903
line_end: 45940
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

Keep the stable Method or try a compound key of priority and arrival. The latter changes the operation. Compare its behavior and cost before use.

#### B.1.5.RS:5.2 - A bounded estimate and a threshold decision

A constituent estimates a quantity with absolute error at most 2. A receiving whole can establish a strict ordering between two alternatives when their estimated values differ by more than 4 and both estimates satisfy that bound.

Another whole must decide whether the quantity exceeds 100. At an estimate of 99 the error bound alone gives the enclosing interval [97, 101]. It leaves the decision open. A separate bound on admissible values may settle the threshold even without a more accurate estimate. At an estimate of 95, the same error bound puts the whole interval below 100 and can settle that decision.

The change from “estimate the quantity” to “support this decision” makes the scope of replacement explicit. The threshold is stipulated in this constructed example; the pattern does not supply a rule for choosing it.

#### B.1.5.RS:5.3 - A quicker observation during coordinated work

A group performs a movement sequence in response to a leader. A proposed observation Method uses occasional snapshots rather than continuous observation. It can suffice for an exercise in holding a static pose, but miss the cue that starts a coordinated transition.

Recover the timing needed by the encompassing sequence. If an allowed cue can arrive and its response window can close between successive snapshots, the snapshots alone cannot guarantee a timely response. Known synchronization or another timely source may still guarantee it. Keep more frequent observation, redesign the cue so it remains available, or change the coordinated sequence. Each proposal has a different burden and requires its bounded comparison.

#### B.1.5.RS:5.4 - Can a faster report spoil a correct decision?

For example, a print shop inspects every proof before ten. At ten the automatic controller must start the press if the current proof passed and hold it if it failed. It reads one input at that instant, either the current verdict or a blank. For each of the three possible inputs it always issues the same command, start or hold. Under the old delivery method every pass arrived before ten and every failure later. The logs show starts on passes and holds on blanks, with both inputs observed. Exactly two rules fit every entry. One starts on any verdict. The other starts only on a pass.

The proposed method delivers every verdict before ten. The controller could now decide by the verdict. Can the shop leave its rule unchanged? The new input is a timely failure. In a rehearsal with the press disconnected and the same decision logic, supply that input and inspect the command. The first rule starts the press, the second holds it. Another timely pass would leave both predictions intact.

Suppose instead that the shop can adapt the input but cannot inspect or test the controller. The input may stay blank when there is no permission to start. Pass a positive verdict through and leave the input blank on failure. Both rules now work. Keep the actual verdict and time in the inspection record. If the controller itself has to display every verdict as soon as it arrives, this adapter fails that second use.

Now allow either verdict to arrive late, with no earlier clue to the outcome. A blank would require a start in one case and a hold in the other. Even rewriting the rule could not guarantee both.

A successor who inherits only “all failed proofs were held” may repeat every recorded test without ever trying the new input. Preserve what the recipient could observe at commitment, what made other inputs impossible and what was learned later. When that earlier restriction changes, try to generate a case it used to exclude (C.40 §4.2).

