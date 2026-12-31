---
chunk_kind: "child"
pattern_id: "C.40.LG"
pattern_title: "Establish What Learning Would Add"
section_id: "C.40.LG:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40.LG/C.40.LG__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.40.LG — Establish What Learning Would Add"
  - "C.40.LG:5 — Archetypal Grounding"
line_start: 108769
line_end: 108792
dependencies:
  - "C.40"
  - "C.40.JD"
keywords:
---

### C.40.LG:5 - Archetypal Grounding

#### C.40.LG:5.1 - Does a second print shop have to learn the correction?

A designer sends artwork for a label. One shop prints it a millimetre to the left, another a millimetre to the right. In this example each offset is stable over the run. The only adjustment is to move the artwork. The mark has to land within a quarter of a millimetre of its target.

The first shop's corrected file puts the mark two millimetres out at the second shop. Sending the rule “shift by the opposite of the measured offset” leaves a local measurement to make. With an accurate trial sheet and enough stock to print again, the shop can apply that rule to every layout in the run. It has acquired the local value. There is no need to discover the correction law again.

Now take a new installation. Either offset is possible and only one sheet remains for the order. Using it to discover the offset would leave none for delivery. Can the operator recover the signed offset from a previous sheet on the same press under the same conditions? Suppose the first attempt used unadjusted artwork. A report that it missed by one millimetre hides the direction. Either setting could give that report, yet their allowable corrections are disjoint. With no other clue, the operator cannot guarantee the order. A retained sheet showing the printed mark and its target can settle the choice if we know the adjustment already applied to its artwork. Subtract that signed adjustment from the printed error to recover the press offset. Establish that the setting still holds. Teaching the calculation cannot replace the missing observation. Return to §4.3 for a different design or §4.4 for what to preserve before the trial.

#### C.40.LG:5.2 - Did the program infer the relation?

A program takes records of the shapes and loads of tested brackets and chooses the next shape to test. One version infers the relation between shape and load afresh from those records on every job. Another looks up the choice prepared for each possible record. For the agreed finite list of records both make the same choices. To decide what to pay for, look at what happens when a new record arrives. Inspect how the program uses it. Does the record enter a calculation, select an answer or cause someone else to prepare a new answer? Trace the work of acquiring and using the relation on both sides of delivery (§4.1).

Suppose the program must retest the shape with the lower recorded failure load. There are two shapes and two distinct loads. Keep the starting state and two separately sorted lists fixed. Exchange only the links between shapes and loads. The required choice reverses. A rule seeing only the two lists cannot guarantee both answers: it has no grounds for choosing differently. Two correct guesses would not establish use of the links.

**Would using the links show that the program learnt the relation?** Even a newly received record may be in a table of complete records. To distinguish lookup from inference here, examine the operations used. For transfer, find a further job whose answer was not shown. Derive how a change in the demonstrated relation would change the required choice there (§4.3). Use existing decisions or, if needed, obtain the program’s response. Even correct choices can agree with a prepared table.

#### C.40.LG:5.3 - What would pay for training?

At the second print shop each new setup can shift the mark one millimetre in either direction. The setting holds for that run alone. The operator keeps one proof from the new setup but cannot yet tell the direction from it. A supplier offers training in reading the proof, an instrument that displays the signed offset and extended support. Only the service staff, the trained operator or the instrument can determine the direction. The service would answer too late. Either local reading would be accurate and timely. The operator already knows how to correct a known offset. Without the instrument the shop needs training. With it the shop can decline training. Dropping both leaves no timely reading (§4.6).

Now the supplier offers a faster service that reads the proof in time, for a fixed fee per call. One call covers the whole run. Suppose training costs as much as ten such calls. Comparing training with the new service alone and with no other cost difference, ten calls avoided recover the cost and eleven give a saving. Count only runs where training saves the call. If the same call must go ahead to approve the colour and costs just as much, there is no saving. If the trained operator leaves, which calls could the remaining staff still avoid (§4.6)?

