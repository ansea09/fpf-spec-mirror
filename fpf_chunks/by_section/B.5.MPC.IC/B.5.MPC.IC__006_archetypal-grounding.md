---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:5 — Archetypal Grounding"
line_start: 54023
line_end: 54060
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:5 - Archetypal Grounding

#### B.5.MPC.IC:5.1 - A stage has to advance ten divisions

A technician prepares the moving stage of a microscope. Count from the position at the beginning of preparation. The stage must advance ten divisions in all, including any movement while preparing it. Each division corresponds to the same travel. Suppose both forms of command work exactly, the instrument observes the stage just before execution, and there is no further motion except the command.

Each job comes with one of two preparations. In the first, the scale zero is at the original start and the stage may already have advanced zero, one or two divisions. In the second, the stage is clamped at the start and the scale may have been reset so that the start reads zero, one or two. The clamp can be released without moving the stage. Neither preparation changes the spacing of the divisions. The technician knows which preparation was used and can read the scale. The operator sees only the agreed signal. How much must it say?

Here `v = 0`. The row tells us the count `x` for the original position on the scale now in use. The column tells us the movement `u` already made. Each occupied cell shows **target / increment**. A dash marks an impossible combination. Apply §4.4.1 to the occupied cells.

| Start on this scale | Moved 0 | Moved 1 | Moved 2 |
|---|---:|---:|---:|
| 0 | 10 / 10 | 10 / 9 | 10 / 8 |
| 1 | 11 / 10 | — | — |
| 2 | 12 / 10 | — | — |

A report of the current position alone can fail. Reading 2 can mean the end of the first row or the foot of the first column. Even with a choice of form, neither target nor increment works for both.

* **Set the mode before preparation.** Either mode needs three signals. In target mode send the original position’s count on the scale now in use. In increment mode send the movement so far.
* **Let the signal determine the mode.** Send “set 10” for the first preparation and “add 10” for the second. Either works in their common cell. The two cells giving current position 2 have neither row nor column in common, so one signal cannot suffice. The technician need only report the preparation.
* **Leave both modes open to the operator.** All five cells give different pairs of settings. The technician can identify the cell from the preparation and the reading. Send its index.

Suppose the technician knows only the preparation and the operator still gets only the signal. Two signals still solve the middle job. No increase in the number of signals will let the operator demand either mode: the technician would have to supply three different increments on the same information in the first preparation, or three different targets in the second.

**Would one signal suffice for a less exact move?** Keep the two preparations. The operator still gets only the agreed signal. Allow nine to eleven divisions, inclusive, and let the signal specify the mode and setting. Setting 11 gives a move of 11, 10 or 9 as the original position on the current scale runs from 0 to 2. One signal suffices. It cannot give a positive margin: with whole divisions only a move of ten would do, and we have shown why one instruction cannot always give ten. The two signals selecting the mode restore a full division of margin, the most the tolerance allows (§4.3).

**Should we buy the second mode?** If nine to eleven still suffices, setting 11 in target mode already saves the reading. **Require exactly ten divisions again.** Suppose we can prescribe the instruction. We have a drive that accepts only targets. We cannot change the preparations. Each job must start and end in target mode. For the first preparation, set 10 without taking a reading. On a clamped job the only way to learn the starting count is to read the scale. The three possible counts require three different targets, so we must pay for that reading on every such job. We could buy an increment mode, switch to it on clamped jobs and add 10 on release. Suppose both plans can send the signals they need at the same cost and meet the deadlines. Each reading costs €5, switching including the return to target mode costs €2 and adding the mode costs €30 for the term. Other costs agree. Only the jobs prepared with the clamp save a reading. Ten such jobs would pay for the mode. At €4 for both switches together we save €1 per job and need thirty. With fifteen such jobs the new mode therefore saves €15 at the first price and loses €15 at the second, with the same two signals. At €4 for each switch the pair costs €8. The purchase can never pay for itself by avoiding €5 readings. If someone can pass on the starting count for free, or the reading is required anyway, there is no reading cost left to save. Reconsider the purchase under §4.6 whenever the best use of the existing drive changes.

#### B.5.MPC.IC:5.2 - Could we stop counting the people coming in?

A gallery attendant has to bring the number of visitors in the room to 30 for a demonstration. At the start there are 24. A colleague has already admitted a party of four to the passage. They will all enter by the start of the demonstration. The attendant can admit people from another queue. There are enough volunteers, no departures and no other arrivals. We can keep both queues waiting while counting.

Suppose the attendant has to stop admitting from the second queue at a **specified room count**. If all four have arrived before the count and we hold the passage closed while admitting, stop at 30. If none has arrived, stop at 26 and let all four enter. A party divided between the room and the passage requires a setting in between. The final room count is the setting plus the number still to arrive. Can someone tell the attendant that number in time and hold it fixed?

Instead give the attendant two tickets for the second queue. Admit one person per ticket and collect the ticket. Now the total will be `24 + 4 + 2` however the groups interleave. The [balance](https://fpf.tools/C.29.BB:4.3) rests on the commitment of all four to enter and on exclusive use of the tickets. A count of four invitations would not suffice.

Now suppose the gallery adds a rule for admission during setup. At most 29 visitors may be inside until the demonstrator takes up a post. Even two valid tickets could let the thirtieth person in too early. Hold back the second ticket until the post is occupied. This works if the demonstrator arrives in time to complete admission and the attendant can tell when to release the ticket. If a different helper brings each ticket, who knows which one to hold? Return to §4.1 before allowing the attendants to act independently.

