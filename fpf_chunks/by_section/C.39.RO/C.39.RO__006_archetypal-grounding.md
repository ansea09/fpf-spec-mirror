---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__006_archetypal-grounding.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:5 — Archetypal Grounding"
line_start: 91697
line_end: 91759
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

The receiving use needs that construction for any nonempty finite set of marker offsets, expressed in one common unit and reference. Let m be the smallest offset and M the largest. Construct:

- correction c = (m + M)/2;
- largest residual magnitude r = (M - m)/2.

Every marker offset lies between m and M, so subtracting c leaves each residual between -r and +r. Any constant correction leaves the two extreme residuals separated by M - m. At least one therefore has magnitude at least (M - m)/2. The proposed correction attains that lower bound: it minimizes the largest residual magnitude at these markers.

The reusable operation takes the marker offsets and returns c and r.

For tolerance T ≥ 0 all constant corrections from M − T through m + T work, and only those. If r exceeds T, none do. Otherwise check that the editor can actually apply a value in this interval. At T = 2.5 ms the three markers require exactly 42.5 ms. With whole milliseconds the best available shifts of 42 and 43 leave 3 ms. One marker gives r = 0, attainable if its shift is available. An empty set supplies no extremes.

Now add a marker with offset 48 milliseconds. The operation gives c = 44 and r = 4. For a tolerance of 3 milliseconds, every constant correction fails. The two extreme offsets differ by 8 milliseconds, while two residuals each within 3 could differ by at most 6.

That pair rules out every constant shift. What if the editing system can change the correction between markers? Keep the marker tolerance. Try using the midpoint rule separately on consecutive groups of markers. The new question is where to divide the sequence.

**Derive the fewest changes at the markers.** For offset x the allowable interval runs from x − T to x + T. Use §4.5.1 with the gaps where the editor can switch. Track the extreme offsets as you add blocks. With any real shift available, the group works exactly while their difference stays within 2T. Use its midpoint. With restricted settings, keep a shift you can apply inside the intersection.

For 40, 42, 45 and 48 ms in order with T = 3 ms and free switching at every gap, the first three admit 42.5 ms. Adding 48 makes the range too wide even though every adjacent pair fits. Use 48 ms for the last marker. One switch suffices.

**What can the next developer recover from a refusal?** Now allow any shift and at most one switch in total, at a gap of your choice. The developer must specify the gap and both corrections in advance. Consider three possible recordings at T = 2 ms. All three have the same sorted offsets. In each, the first and last markers alone prove that no single shift works.

| Offsets in time order (ms) | What the developer can establish |
| --- | --- |
| 40, 40, 45, 42, 45 | Markers 2 and 3 force a change after marker 2. Use 40 ms and then 43.5 ms. |
| 40, 42, 40, 45, 45 | Markers 3 and 4 force a change after marker 3. Use 41 ms and then 45 ms. |
| 40, 45, 42, 40, 45 | Changes are needed between markers 1 and 2, somewhere between 2 and 4, and between 4 and 5. Changing after markers 1, 3 and 4 suffices. |

The editing system can execute either of the first two plans. No single gap works for both recordings. Recovering the order before the deadline enables the choice. In the third job even perfect information leaves the developer two changes short. It lets the developer justify a request for a different operation. In all three jobs the earlier refusal remains sound.

This settles the marker question. For the whole recording establish the bounds between markers, where the edit can take effect and how each join affects timing (C.39:5.3). A join that changes later feasibility or a goal of minimizing unequal switching costs requires a fresh argument.

#### C.39.RO:5.2 - Turn a partition construction into an allocation operation

For a workshop with only pairwise conflicts and two sessions, make each activity a vertex and each conflict an edge. Use B.5:5.1. The two colours assign sessions. An odd cycle cannot alternate between two sessions, so it explains a refusal. This works for any finite set of activities under those conditions. Check capacity or precedence separately if required.

For example, conflicts AB, BC and CD admit {A,C} and {B,D}. Add AC and the triangle A–B–C–A rules out two sessions. The organizer could change a conflict, rearrange activities or obtain another session.

Now suppose the original conflicts were just AB and CD. The same allocation works initially. AC can now be met by exchanging the sessions for C and D together. In general each connected component can switch independently. A new conflict between components needs a switch on exactly one of them if the activities originally shared a session. If they were already apart, use the original. Within a component the original path settles the question.

Suppose we expect one new conflict. We have yet to learn which, and the recipient may only select finished allocations. First rule out any possible conflict within a component that would close an odd cycle. If one can arise, no stock of two-session allocations covers it. For conflicts between components use §4.6 with one row per component. Join two rows if a possible conflict could force the components to switch differently. For each column, exchange sessions throughout every component marked 1.

**What if a conflict can disappear?** With AB, BC and CD, dropping BC frees us to separate A and C. Had AD also been required, A and C would still have to sit opposite D. Both originals admit the same allocation with one connected component. Keep the underlying conflicts or a way to recover the new components if such revisions matter.

**Which grouping operation carries over?** Return to the third recording in §5.1, still at T = 2 ms. With free grouping, the two 40s could share a correction and the two 45s could share another. The 42 could go with either pair. Two groups suffice. In time order, the same incompatibilities require four consecutive groups. Before reusing a partition, recover which members may be brought together and what it takes to move from one group to the next.

#### C.39.RO:5.3 - Retain a physical condition when reusing a dispensing operation

A dispenser supplied 50 millilitres during a 2.5-second open interval. A proposed reusable operation would dispense a requested volume V by opening for V/20 seconds.

A subject model can justify that operation under a constant flow of 20 millilitres per second over the chosen interval, with the opening and closing effects already accounted for. Under that model, a request for 80 millilitres gives 4 seconds.

Suppose the receiving setup instead has a stated constant flow of 10 millilitres per second. Keeping the old four-second action would supply 40 millilitres. Exposing flow q as an input repairs the construction to duration V/q, for positive q under the stated constant-flow conditions; 80 millilitres then takes 8 seconds.

When flow changes during discharge, V/q with an unqualified constant no longer supplies the volume-duration relation. C.16.MR can construct the measurement relation, and A.3.3.TR can supply the changing-state account. The useful outcome here may be the identified missing relation and continued use of the earlier operation where its original conditions hold.

The numerical cases instantiate supplied models. The single 50-millilitre observation supports that observed outcome; a repeatability claim for the real apparatus needs its corresponding physical basis.

