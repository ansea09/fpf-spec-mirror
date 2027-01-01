---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:5 — Archetypal Grounding"
line_start: 102082
line_end: 102153
dependencies:
  - "A.3.1"
  - "A.3.2"
  - "B.5.QD"
  - "B.5.RC"
  - "B.5.RR"
  - "B.5.TU"
  - "C.39"
  - "C.40"
keywords:
---

### C.39.RO:5 - Archetypal Grounding

#### C.39.RO:5.1 - Generalize a timing correction and obtain an impossibility result

A recording has picture-to-sound offsets of 40, 42 and 45 milliseconds at three matching markers. The available correction subtracts one constant from the sound times. Centering the extreme offsets gives 42.5 milliseconds and residuals -2.5, -0.5 and +2.5 milliseconds.

Apply §4.4 with the measured offsets as the values. Here m = 40 and M = 45 ms. The editor subtracts the chosen setting from each offset, so the largest residual magnitude is the worst absolute error.

The midpoint correction c = (m + M)/2 gives a largest residual magnitude r = (M − m)/2.

The two extreme residuals are 5 ms apart at every constant setting. Centering them attains the minimum of 2.5 ms.

With the same units and time reference we can repeat the calculation whenever we have marker offsets.

At T = 2.5 ms the common interval in §4.4 contains just 42.5 ms. With whole milliseconds the nearest available shifts of 42 and 43 leave 3 ms. One marker gives r = 0 if its shift is available. An empty set supplies no extremes.

Now add a marker with offset 48 milliseconds. Keeping 42.5 leaves a residual of 5.5 there. Repeating the operation on the new extremes gives c = 44 and r = 4. For a tolerance of 3 milliseconds, every constant correction fails. The two extreme offsets differ by 8 milliseconds, while two residuals each within 3 could differ by at most 6.

That pair rules out every constant shift. What if the editing system can change the correction between markers? Keep the marker tolerance. Try using the midpoint rule separately on consecutive groups of markers. The new question is where to divide the sequence.

**Derive the fewest changes at the markers.** For offset x the allowable interval runs from x − T to x + T. Use §4.5.1 with the gaps where the editor can switch. Track the extreme offsets as you add blocks. With any real shift available, the group works exactly while their difference stays within 2T. Use the midpoint of the two extreme offsets. With restricted settings, keep a shift you can apply inside the intersection.

For 40, 42, 45 and 48 ms in order with T = 3 ms and free switching at every gap, the first three admit 42.5 ms. Adding 48 makes the range too wide even though every adjacent pair fits. Use 48 ms for the last marker. One switch suffices.

**Which changes are still possible (§4.5.1)?** Suppose the editor can select among presets. At three consecutive markers the acceptable presets are {a}, {a, b}, {b}. Only the first gap permits a change. Keeping a as long as possible would leave no way to reach b. Joining the last two positions first gives a, b, b.

Now allow presets A, B and C with different effects at different markers. Suppose the acceptable sets are `{A,B}, {B,C}, {A,C}`. Every pair has a common preset. With the second gap available, use B, B, A. With only the first, use A, C, C. With neither, no preset works throughout. Could these be the acceptable sets for constant shifts under a single absolute-error tolerance? No ordering of A, B and C makes all three sets intervals. The pair containing both extremes would have to include the middle shift too.

**What can the next developer recover from a refusal?** Now allow any shift and at most one switch in total, at a gap of your choice. The developer must specify the gap and both corrections in advance. Consider three possible recordings at T = 2 ms. All three have the same sorted offsets. In each, the first and last markers alone prove that no single shift works.

| Offsets in time order (ms) | What the developer can establish |
| --- | --- |
| 40, 40, 45, 42, 45 | Markers 2 and 3 force a change after marker 2. Use 40 ms and then 43.5 ms. |
| 40, 42, 40, 45, 45 | Markers 3 and 4 force a change after marker 3. Use 41 ms and then 45 ms. |
| 40, 45, 42, 40, 45 | Changes are needed between markers 1 and 2, somewhere between 2 and 4, and between 4 and 5. Changing after markers 1, 3 and 4 suffices. |

The first two plans each use one change but require different gaps. To provide just one gap, distinguish the recordings before fixing it. Now arrange two opportunities in advance, letting the editor decide as the edit proceeds which one to use. Still allow at most one actual change. For either of the first two jobs start at 40 ms. Suppose the editor knows the job is one of these two and can read the original offset at marker 2 in time to switch just after it. A reading of 40 ms identifies the first recording and 42 ms the second. Switch to 43.5 ms after marker 2 in the first case and after marker 3 in the second. We need to distinguish them by the first of those opportunities because the allowed shifts at marker 3 are disjoint. Even with all four gaps available, the one-change limit leaves the developer two changes short on the third job. Ask for more adjustments or another operation. In all three the earlier refusal of a constant shift remains sound.

This settles the marker question. For the whole recording establish the bounds between markers, where the edit can take effect and how each join affects timing (C.39:5.3). A join that changes later feasibility or a goal of minimizing unequal switching costs requires a fresh argument.

#### C.39.RO:5.2 - Turn a partition construction into an allocation operation

A workshop has two sessions. The only constraint is that conflicting activities must go in different sessions. Make each activity a vertex and each conflict an edge. Use B.5:5.1. The two colours assign sessions. An odd cycle cannot alternate between two sessions, so it explains a refusal. This works for any finite set of activities under those conditions. If capacity or precedence matters too, find one assignment meeting those conditions and the conflicts together.

For example, conflicts AB, BC and CD admit {A,C} and {B,D}. Add AC and the triangle A–B–C–A rules out two sessions. The organizer could change a conflict, rearrange activities or obtain another session.

Now suppose the original conflicts were just AB and CD. The same allocation works initially. AC can now be met by exchanging the sessions for C and D together. In general each connected component can switch independently. A new conflict between components needs a switch on exactly one of them if the activities originally shared a session. If they were already apart, use the original. Within a component the original path settles the question.

Suppose we expect one new conflict. The recipient will learn which one before selecting a finished allocation, after the time for preparing new ones. First rule out any possible conflict within a component that would close an odd cycle. If one can arise, no stock of two-session allocations covers it. For conflicts between components use §4.6 with one row per component. Join two rows if a possible conflict could force the components to switch differently. For each column, exchange sessions throughout every component marked 1.

**Can the same catalogue meet two demands at once (§4.6)?** Start with one comparison at a time. In a test procedure a writer and its matching reader can both use absolute values or both use offsets from a known limit. A test calls for different conventions on two specified pairs. We learn which two before selecting the procedure. Give four such pairs the rows `00, 01, 10, 11`. Each column specifies one procedure. All pairs start with absolute values. A 1 switches both members of that pair to offsets. Switching just the writer would leave its reader treating an offset as an absolute value. Each two rows differ in some column. If approval instead allows switching just one writer and its reader per procedure, two procedures would leave two rows untouched. Three switches in three separate procedures, one for each of the first three rows, suffice.

**What if a change can spread in only one direction (§4.6)?** Suppose instead that switching a pair to offsets requires every later pair to use offsets too. Earlier pairs can still use absolute values. The original columns `0011` and `0101` would distinguish all four pairs, but the second violates the rule. Assume all procedures obeying this rule work and can be approved together. The three columns `0111`, `0011` and `0001` are permitted and sufficient. The first alone separates neighbours one and two, the second alone separates two and three, and the third alone separates three and four. No two permitted columns can cover all three comparisons.

Return to the original two columns and allow free switching again. Now require the first row to differ from both the second and the third in the same procedure. Each column meets just one of those demands. A further procedure switching just the first writer and reader meets both.

**Does the recipient have to know the pair?** Suppose the report says only “first with second or first with third”. Switching just the first pair of devices works whichever comparison was requested. The two columns we started with both fail as instructions for this report. Now let the same report also allow a comparison of the second with the third. Each request still involves just two rows. The three possible comparisons make a triangle. No assignment of two conventions separates all three. More ready-made procedures cannot help until the recipient learns more or the order changes (§4.6).

**What if a conflict can disappear?** With AB, BC and CD, dropping BC frees us to separate A and C. Had AD also been required, A and C would still have to sit opposite D. Both originals admit the same allocation with one connected component. Keep the underlying conflicts or a way to recover the new components if such revisions matter.

**Which grouping operation carries over?** Return to the third recording in §5.1, still at T = 2 ms. With free grouping, the two 40s could share a correction and the two 45s could share another. The 42 could go with either pair. Two groups suffice. In time order, the same incompatibilities require four consecutive groups. Before reusing a partition, recover which members may be brought together and what it takes to move from one group to the next.

#### C.39.RO:5.3 - Retain a physical condition when reusing a dispensing operation

A dispenser delivered 50 millilitres in 2.5 seconds. Should we change all its opening times? That observation alone says what happened once. Suppose instead we have grounds for steady flow of 20 millilitres per second, allowing for opening and closing. For a request of 80 millilitres, open for 4 seconds.

At a new steady rate of 10 that would deliver 40. Doubling the time for the next attempt repairs the setting and spoils the old one if applied there too. Work back from the volume to the choice of duration (§4.3). Use the rate of the setup as an input. At steady positive rate q deliver V by opening for V/q seconds, here 8. Obtain the rate in time to set the duration.

Suppose the new display shows “10”. Is this the measured flow or the rate requested from the pump? On this model it is the request. The display can read 10 while the actual steady flow is 20. Eight seconds would then dispense 160 millilitres. Check the flow independently before choosing a duration. For example, if a trial is permitted, measure the delivered volume over a known time under the intended operating conditions. Divide the volume by that time to obtain the average rate. Check whether this average applies for the proposed duration, allowing for opening and closing. If the flow is a steady 10 millilitres per second but the valve can stay open for only 6 seconds, one opening can deliver at most 60 millilitres. To obtain 80 with two openings, check that the valve can reopen and the flow resumes as expected. Allow for both openings and the pause in the delivery time. Check whether the recipient can use what arrives, in one portion or two. Check separately whether any applicable rules or terms of the order restrict the number of openings or how the volume must be delivered (§4.5).

These predictions need physical grounds for reuse. When flow varies during discharge, retain the steady rule where it applies and develop the missing relation elsewhere (C.16.MR for measurement, A.3.3.TR for changing state).

