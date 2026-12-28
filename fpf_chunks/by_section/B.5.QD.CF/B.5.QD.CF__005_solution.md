---
chunk_kind: "child"
pattern_id: "B.5.QD.CF"
pattern_title: "Reformulate a Problem by Examining Its Conflicting Assumptions"
section_id: "B.5.QD.CF:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD.CF/B.5.QD.CF__005_solution.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "B.5.QD.CF — Reformulate a Problem by Examining Its Conflicting Assumptions"
  - "B.5.QD.CF:4 — Solution"
line_start: 56059
line_end: 56138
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

**A mantra for working through a conflict.** *Which results do I need together? What can I get separately? Which combination fails, even if every pair works? What made me think I had to do it that way? Who needs which effect, where and when? What could I let vary? What will do the separating, switching or sharing? Can I deliver all the results together under the original conditions?*

Enter at the unresolved step. A short explanation beside the model can carry the result.

#### B.5.QD.CF:4.1 - State what must be obtained and where the conflict arises

Say what result is needed, for whom or for what later operation, and under which conditions. Separate that result from the proposed means of obtaining it. Keep a requirement that the work cannot change visible throughout the attempt.

What conflicts? Two statements may contradict each other, two operations may compete for the same resource at the same time, or participants may disagree about a premise or a priority. A trade-off can permit both outcomes to some degree. Recover the conflict that matters for the construction.

Identify the participants and conditions shared by the conflicting statements. Does “the setting” mean the same setting in the same operating condition? Does “available” refer to immediate access or access after a permitted delay? B.5.FM helps construct a missing distinction; B.5.TC compares different accounts when their questions or output meanings are unsettled.

#### B.5.QD.CF:4.2 - Recover the inference and the status of its premises

Work backward from the conflict to the statements that produce it. Use B.5.RA if the argument needs reconstruction. Keep their different roles understandable: what the work requests, what was observed, what the model assumes, and which proposed operation is supposed to supply a result.

Pay attention to necessity. “To obtain A, D is necessary” means A implies D. “Doing D under conditions K obtains A” is a sufficiency claim. Success with D alone supplies no argument that every way of obtaining A requires D. The question may be whether another operation E obtains A while avoiding the condition that obstructs the other requirement.

Work back from the incompatible consequences. Which statements supplied each premise? With finitely many constraints, hold the requirements fixed and try dropping an assumption. A solution to the remaining constraints shows that dropping it would remove the conflict in this account. What would let you replace that assumption in the work itself? Several assumptions may have to change together (§4.3).

Look for a minimal conflicting set when asked for one or when the smaller explanation would help you find or justify a change. “Subset-minimal” means that removing any member of that set removes its inconsistency. It does not mean that the set is the smallest possible, that repairing it is cheapest, or that no other conflict remains outside it.

#### B.5.QD.CF:4.3 - Turn the consequential premise into a constructive question

Choose a premise whose change could matter and whose status is open to examination. Work the corresponding question:

- **An assumed necessary means creates the conflict.** Find the first step that actually uses the means. What does it take from it? If you can, compare work in which the means was absent. How far did the work get? [Look for a different way to provide that contribution](https://fpf.tools/C.39:4.3). For a replacement, [match an available effect to what the next operation needs](https://fpf.tools/C.39.INV:4.3).
- **One value is imposed across different conditions.** Do the requirements concern distinguishable participants, times or situations? If so, what construction permits the required values in those conditions? If they concern the same participant and condition, a second name supplies no new possibility.
- **A restriction belongs to the representation or construction.** Describe the two uses without the name of the object said to serve both. Which relationships have to remain? B.5.FM constructs the relation. B.5.RR carries its change through the affected reasoning.

**How could I build the difference?** Take a combination that fails. What can you do for each demand on its own? Where you lack a way, try designing it with the other demands temporarily set aside. If that fails, start with that missing means. Otherwise combine the demands until the first loss. Trace each effect to the operation that needs it. Where does a shared decision, part or resource force the loss? Try changing how the effects reach their uses.

* **At different times.** Work back from the second use through the switch and any recovery. Is the first use over by the time the switch must start? Where the order varies, find an event that could start the switch in time. Include who can notice and act on it.
* **At different places or for different recipients.** Where do the paths from a shared source divide? Try changing one path after that point. If changing the source will destroy what the other use needs, obtain that contribution before the change and carry it separately (§5.2). Can a copy serve, or does the work require the original?
* **In the whole and its parts.** Must every part do both jobs? Try giving different parts different jobs. Trace each result the whole must supply to the parts able to supply it. When responsibility changes, what must the next part have before the first can stop? Work back through the transfer. Check what can still be supplied during it, including any contribution that only the departing part can make ([§5.4](https://fpf.tools/B.5.QD.CF:5.4)).

A difference in the description can suggest a place to intervene. Put the proposed change back into the work. Who makes the copy, switches settings or takes over? What else do they need then? Return to all the demands, including conflicts that arise only when three or more act together. If the same object really must have incompatible properties in the same respect at the same time, dividing the description cannot help. Return to the supposed necessity of each property or explain what the fixed requirements rule out.

These are common entries. State what would answer the selected question: an alternative operation, a condition-dependent construction, a counterexample to necessity, or a derivation of impossibility.

A tentative assumption change lets you explore that question. Keep the conclusion conditional until the replacement premise or operation has the support its use needs. Reconsider a requirement explicitly when that is the selected change; a convenient answer to the changed requirement leaves the original one open.

**Which decisions must we allow to differ?** Suppose every required result must stand. List the decisions and mark where the current design requires the same answer for two of them. Call that requirement a tie. Keep the compulsory ties with the other fixed requirements. Which optional ties could you release? Removing this tie alone neither requires different answers nor guarantees that equal ones meet the remaining demands.

* Find a group of ties that would make the requirements impossible even if you released all other optional ties. Every successful design must use different answers across at least one tie in that group. Keep the argument that shows why. Failure of one proposed design alone gives no such group.
* Select ties to release so that your selection includes at least one from each group found so far. One release can serve several groups. Try constructing a design under all the requirements and all remaining ties.
* If you can prove that no such design exists, the remaining ties themselves form another conflicting group. Narrow it if a shorter explanation helps. Reconsider the selection across **all** the groups. You may want to restore an earlier tie and release a different one. If even releasing every optional tie leaves the requirements impossible, examine the fixed premises or the available operations. If you simply ran out of time, the construction remains open.

For the fewest releases, find a smallest selection covering the known groups. Pick an uncovered group and branch on releasing each of its ties in turn. Each covering selection must include at least one such choice. Continue on the groups still uncovered. Once you have a cover, skip branches already as large as that cover if you only need one smallest cover. A new conflict can make a different choice preferable, so reconsider all the groups together.

The smallest cover gives a lower bound on the number of releases in any successful design. A design that works with that allowance attains the bound. Each new conflict rules out the selection just tested. With finitely many ties and a decisive feasibility test the process ends. For one adequate design stop as soon as it works.

Use this argument only while each release adds freedom under the same requirements and operations. Include limits on providing and exercising that freedom from the outset. If enabling different answers consumes scarce means, compare whole designs, including what each must provide even when it gives equal answers ([§5.1](https://fpf.tools/B.5.QD.CF:5.1)). A design can then become infeasible on releasing more ties. If the available operations change, revisit the arguments that depended on them.

#### B.5.QD.CF:4.4 - Construct a small answer and return it to the whole need

Return the change to the complete need. Show how the **same arrangement** meets all retained requirements together. Which newly enabled action would defeat another requirement? Check what must persist, what must cease to be available and what must still be possible during the change. Reuse grounds that still apply ([§5.2](https://fpf.tools/B.5.QD.CF:5.2)).

**When must the choices separate?** Follow each proposed commitment to the choices it would leave open. If it would foreclose a required response, [return that consequence to the planner](https://fpf.tools/C.43:4.1.1). When a later signal will tell you which result is needed, work back from the time the result is due. Include receiving, interpreting and acting on the signal (C.27.RTA:4.4).

Suppose one controller starts in a known state, actions have known deterministic effects and the possible messages are fixed. Include absence of a signal as an observation whenever delivery by the decision time can fail. Suppose the controller can first distinguish cases at the appointed observation time. At that proposed observation time, find which states the controller can reach while meeting the earlier obligations. Include in each state everything the continuation depends on. For each message, work back to the states from which one permitted response can finish in time **in every case giving that message**. Keep only reachable states that pass for every message. Before the signal the same preparation must serve them all. Conversely, reach any such state and attach a continuation for each message ([§5.1](https://fpf.tools/B.5.QD.CF:5.1)).

If the same information can arrive earlier and be held unused without changing the available actions, means or obligations, any such earlier arrival also works. On a finite calendar find the last workable time by moving back from the deadline. If the message itself changes what is permitted, derive the reachable states anew for each timing. When preparation changes what can be learned, use the messages it leaves possible, including silence. One continuation rule must still work for all cases left indistinguishable by the same message.

Distinguish compatibility, an operation that could realize it, and an achieved result. A mathematical witness can settle a design question. Deploying that design requires the physical or organizational means to realize it. A proof of impossibility can settle feasibility. If a working arrangement was commissioned, the proof explains why it cannot be supplied under those conditions. Only the holder of that choice can revise the obligation or accept the finding in its place.

#### B.5.QD.CF:4.5 - Continue at the missing contribution, or use the answer

Use a sufficient answer. Otherwise identify what remains and what an attainable contribution could change. B.5.QD develops the question. C.40.CD develops the question and a way together. An inquiry can open further constructions even before an application is known.

Start with available arguments, results and specialist contributions. Compare the likely gain from further work with its cost, including any retrofit, new capability and work displaced. Use C.11.DUA for the worth of seeking more evidence.

A contributor may recover the disputed necessity, construct a replacement or decide whether the replacement meets the need. Pass on the retained requirements and the grounds for the answer. B.1.5 identifies prescribed submethods. B.1.5.EW helps establish who actually performed the work. A designer can use an earlier analysis without performing it again.

#### B.5.QD.CF:4.6 - Separate recognition from assurance

An asserted conflict and a premise worth examining can be enough to start. An implication needs a valid argument, a construction its subject grounds, and a change of requirement an actual decision by someone authorized to make it. Reopen affected inferences when requirements, premises, operations or use change. Retain independent results.

