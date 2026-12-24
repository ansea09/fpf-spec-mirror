---
chunk_kind: "child"
pattern_id: "B.5.4"
pattern_title: "Recognize a Concept in a Situation"
section_id: "B.5.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.4/B.5.4__006_archetypal-grounding.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "B.5.4 — Recognize a Concept in a Situation"
  - "B.5.4:5 — Archetypal Grounding"
line_start: 54020
line_end: 54043
dependencies:
  - "A.7.1"
  - "B.5"
  - "C.29"
  - "C.3"
keywords:
---

### B.5.4:5 - Archetypal Grounding

#### B.5.4:5.1 - Glare from water

You want to reduce the reflected glare in a photograph of water using a polarizing filter. What could make the filter transmit less of the light from the bright patch? The filter distinguishes polarization directions. To find the polarization of the reflected light, trace the light reaching the camera back to that patch. The reflection rule uses the incident direction and the orientation of the reflecting surface there. Identify the air–water interface, draw its local normal and use the incoming ray and that normal to locate the incidence plane. Check the direction from the patch to the camera against the reflected ray.

For unpolarized illumination of a smooth dielectric interface at Brewster incidence, reflected light is polarized perpendicular to that plane. To minimize the reflection from that patch, turn the camera filter’s pass axis perpendicular to the reflected polarization. This is the domain relation supplied by [Feynman, I.33, §33-4](https://www.feynmanlectures.caltech.edu/I_33.html#Ch33-S4).

The interpretation tells you what to adjust. Moving the viewpoint changes incidence; ripples change local normals, so a single planar sketch may need several patches. Inspect a changed view and determine whether the proposed adjustment follows.

#### B.5.4:5.2 - Recognize a conflict relation before colouring a graph

A laboratory must place three tests in two simultaneous-run slots. Its operating conditions say that A and B need the same exclusive fixture throughout a run; B and C need the same exclusive power unit; A and C can run together. There are no other constraints in this constructed case.

Represent tests by vertices and a pairwise inability to share a slot by an edge. The operating conditions imply edges AB and BC. The construction in [B.5:5.1][fpf-b5-5-1-ref] produces slots {A,C} and \{B\}; reading the result back means that neither exclusive resource is double-booked.

If A and C also need the same observer throughout and the observer can attend only one test at a time, add AC. The triangle needs three slots.

**Would a second fixture let A and B run together?** Return to the original graph. Yes, if the fixture was their only conflict and both tests can use the new arrangement. Suppose instead an observer has to supervise A and B one at a time. C needs no observer. We would have drawn exactly the same graph. Now the second fixture leaves AB in place.

What must we learn while we can still inspect the laboratory? Each cause is a failed condition for sharing a slot. If any one cause can be removed independently without other effects, mark the edge with its sole cause or “several”. For up to `k` removals in any combination with no other effects, apply [C.29.1 §4.4.2](https://fpf.tools/C.29.1:4.4.2). At `k + 1` distinct causes mark “survives”. With fewer, keep the complete set. The edge disappears exactly when all its causes go. To distinguish two such sets remove the smaller, or either in a tie.

**Where does the graph fail?** Now let the only constraint be one 5 A supply. Each test draws 2 A. Every pair fits. The empty graph misses the overload when all three run. Keep the currents and the capacity constraint for each slot.

