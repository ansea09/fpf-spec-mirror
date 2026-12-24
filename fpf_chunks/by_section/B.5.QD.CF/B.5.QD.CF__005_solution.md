---
chunk_kind: "child"
pattern_id: "B.5.QD.CF"
pattern_title: "Reformulate a Problem by Examining Its Conflicting Assumptions"
section_id: "B.5.QD.CF:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD.CF/B.5.QD.CF__005_solution.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "B.5.QD.CF — Reformulate a Problem by Examining Its Conflicting Assumptions"
  - "B.5.QD.CF:4 — Solution"
line_start: 52893
line_end: 52960
dependencies:
  - "B.1.5.EW"
  - "B.5.FM"
  - "B.5.QD"
  - "B.5.RA"
  - "B.5.TC"
  - "C.11.DUA"
  - "C.40.CD"
keywords:
---

### B.5.QD.CF:4 - Solution

**Recover the need and the conflict → expose the premises producing it → examine an assumed necessity or shared condition → construct another question or way → return to the retained requirements.**

Enter at the unresolved step. A short explanation beside the model can carry the result.

#### B.5.QD.CF:4.1 - State what must be obtained and where the conflict arises

Say what result is needed, for whom or for what later operation, and under which conditions. Separate that result from the proposed means of obtaining it. Keep a requirement that the work cannot change visible throughout the attempt.

What conflicts? Two statements may contradict each other, two operations may compete for the same resource at the same time, or participants may disagree about a premise or a priority. A trade-off can permit both outcomes to some degree. Recover the conflict that matters for the construction.

Identify the participants and conditions shared by the conflicting statements. Does “the setting” mean the same setting in the same operating condition? Does “available” refer to immediate access or access after a permitted delay? B.5.FM helps construct a missing distinction; B.5.TC compares different accounts when their questions or output meanings are unsettled.

#### B.5.QD.CF:4.2 - Recover the inference and the status of its premises

Work backward from the conflict to the statements that produce it. Use B.5.RA if the argument needs reconstruction. Keep their different roles understandable: what the work requests, what was observed, what the model assumes, and which proposed operation is supposed to supply a result.

Pay attention to necessity. “To obtain A, D is necessary” means A implies D. “Doing D under conditions K obtains A” is a sufficiency claim. Success with D alone supplies no argument that every way of obtaining A requires D. The question may be whether another operation E obtains A while avoiding the condition that obstructs the other requirement.

A small set of jointly conflicting statements is often sufficient. For a finite constraint account, one can hold the requirements fixed and examine what happens when one assumption is omitted. A remaining solution identifies a candidate assumption to examine; it does not establish that the assumption is false or dispensable in the intended work.

Find a minimal conflicting set only when the smaller explanation changes the task. “Subset-minimal” means that removing any member of that set removes its inconsistency. It does not mean that the set is the smallest possible, that repairing it is cheapest, or that no other conflict remains outside it.

#### B.5.QD.CF:4.3 - Turn the consequential premise into a constructive question

Choose a premise whose change could matter and whose status is open to examination. Work the corresponding question:

- **An assumed necessary means creates the conflict.** What operation could obtain the needed outcome without that means? Follow the result that the means supplied; use C.39 to find or develop a replacement operation.
- **One value is imposed across different conditions.** Do the requirements concern distinguishable participants, times or situations? If so, what construction permits the required values in those conditions? If they concern the same participant and condition, a second name supplies no new possibility.
- **A restriction belongs to the representation or construction.** What relation must a different representation or construction preserve, and how could it satisfy the retained requirements? B.5.FM constructs the relation; B.5.RR carries its change through the affected reasoning.

These are common entries. State what would answer the selected question: an alternative operation, a condition-dependent construction, a counterexample to necessity, or a derivation of impossibility.

A tentative assumption change lets you explore that question. Keep the conclusion conditional until the replacement premise or operation has the support its use needs. Reconsider a requirement explicitly when that is the selected change; a convenient answer to the changed requirement leaves the original one open.

**Which decisions must we allow to differ?** Suppose every required result must stand. List the decisions and mark where the current design requires the same answer for two of them. Call that requirement a tie. Keep the compulsory ties with the other fixed requirements. Which optional ties could you release? Removing this tie alone neither requires different answers nor guarantees that equal ones meet the remaining demands.

* Find a group of ties that would make the requirements impossible even if you released all other optional ties. Every successful design must use different answers across at least one tie in that group. Keep the argument that shows why. Failure of one proposed design alone gives no such group.
* Select ties to release so that your selection includes at least one from each group found so far. One release can serve several groups. Try constructing a design under all the requirements and all remaining ties.
* If you can prove that no such design exists, the remaining ties themselves form another conflicting group. Narrow it if a shorter explanation helps. Reconsider the selection across **all** the groups. You may want to restore an earlier tie and release a different one. If even releasing every optional tie leaves the requirements impossible, examine the fixed premises or the available operations. If you simply ran out of time, the construction remains open.

When you need the fewest releases, choose a smallest selection covering the known groups each time. Its size is a lower bound because every solution must cover those groups. As soon as you construct a design with that allowance, you have attained the bound. Each new group rules out the selection just tested. With finitely many ties and a decisive feasibility test, the process ends. Finding a smallest selection can itself be costly. For one satisfactory design, stop with the first one that works.

Use this argument only while each release adds freedom under the same requirements and operations. If providing a second control consumes power, include that limit and the use of power in the construction from the outset. If you change the available controls, revisit the arguments that depended on them.

#### B.5.QD.CF:4.4 - Construct a small answer and return it to the whole need

Return the change to the complete need. Show how the **same arrangement** meets all retained requirements together. Reuse grounds that still apply. An archive that reproduces a calculation may violate a deletion requirement. A switch between feasible settings may take too long.

**When must the choices separate?** If a signal will tell you which result is needed, work back to the time you can use it (C.27.RTA:4.4). For each possible message, find the states from which you could still finish in time. What can you prepare without that message?

Suppose one controller starts in a known state. Its actions have known deterministic effects. The possible messages are fixed. Nothing distinguishes the cases before the appointed time. Include in the state everything needed to continue. What states can you reach by then? Keep only those from which you could finish after **any** of the messages. Keep the earlier obligations in force. Find a way to reach one such state, then attach a continuation for each message. If some cases still look alike, one continuation rule must work throughout the group. Include silence when the signal can fail. If what you can learn depends on the preparation, repeat the comparison with the observations each preparation allows.

Distinguish compatibility, an operation that could realize it, and an achieved result. A mathematical witness can settle a design question. Deploying that design requires the physical or organizational means to realize it. A proof of impossibility can settle feasibility. If a working arrangement was commissioned, the proof explains why it cannot be supplied under those conditions. Only the holder of that choice can revise the obligation or accept the finding in its place.

#### B.5.QD.CF:4.5 - Continue at the missing contribution, or use the answer

Use a sufficient answer. Otherwise identify what remains and what an attainable contribution could change. B.5.QD develops the question. C.40.CD develops the question and a way together. An inquiry can open further constructions even before an application is known.

Start with available arguments, results and specialist contributions. Compare the likely gain from further work with its cost, including any retrofit, new capability and work displaced. Use C.11.DUA for the worth of seeking more evidence.

One contributor may recover the disputed necessity, another construct a replacement, and another interpret it. Pass on the retained requirements and what each result establishes. In §5.1 the shorter notice suffices only if the device may move before the signal. If a design Method calls for this examination as a submethod, check what its result supplies to the next design decision. B.1.5 identifies prescribed submethods. For the actual design work use B.1.5.EW. Who derived the switching rule? Who built it into the controller? Which signal did the controller use? A designer can use an earlier analysis without performing it again.

#### B.5.QD.CF:4.6 - Separate recognition from assurance

An asserted conflict and a premise worth examining can be enough to start. An implication needs a valid argument, a construction its subject grounds, and a change of requirement an actual decision by someone authorized to make it. Reopen affected inferences when requirements, premises, operations or use change. Retain independent results.

