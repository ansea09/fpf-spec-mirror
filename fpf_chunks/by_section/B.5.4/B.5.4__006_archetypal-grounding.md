---
chunk_kind: "child"
pattern_id: "B.5.4"
pattern_title: "Recognize a Concept in a Situation"
section_id: "B.5.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.4/B.5.4__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.4 — Recognize a Concept in a Situation"
  - "B.5.4:5 — Archetypal Grounding"
line_start: 57431
line_end: 57454
dependencies:
  - "A.7.1"
  - "B.5"
  - "C.29"
  - "C.3"
keywords:
---

### B.5.4:5 - Archetypal Grounding

#### B.5.4:5.1 - Glare from water

You want to reduce the reflected glare in a photograph of water using a polarizing filter. What could make the filter transmit less of the light from the bright patch? The filter distinguishes polarization directions. To find the polarization of the reflected light, trace the light reaching the camera back to that patch. The reflection rule uses the incident direction and the orientation of the reflecting surface there. Identify the air–water interface and draw its local normal. At normal incidence the ray lies along the normal and gives no unique plane for orienting the filter. At oblique incidence, the incident ray and the normal determine the plane of incidence. For specular reflection in this case, if the incident ray is unknown, use the normal and the line from the patch to the camera to find that plane. For that reflection, look for the light source on the opposite side of the normal at the same angle to it. If you can locate the source independently, check whether light from it would reflect toward the camera at that patch. Otherwise keep the source direction as a prediction.

For unpolarized illumination of a smooth dielectric interface at Brewster incidence, reflected light is polarized perpendicular to that plane. To minimize the reflection from that patch, turn the camera filter’s pass axis perpendicular to the reflected polarization. If the axis is unmarked, hold the view and exposure fixed and rotate the filter to seek the least glare from that patch under steady illumination. For the polarization of the reflected light see [Feynman, I.33, §33-4](https://www.feynmanlectures.caltech.edu/I_33.html#Ch33-S4).

The interpretation tells you what to adjust. A changed viewing direction can change the angle of incidence. Ripples change local normals, so a single planar sketch may need several patches. Inspect a changed view and determine whether the proposed adjustment follows.

#### B.5.4:5.2 - Recognize a conflict relation before colouring a graph

A laboratory must place three tests in two simultaneous-run slots. Its operating conditions say that A and B need the same exclusive fixture throughout a run; B and C need the same exclusive power unit; A and C can run together. There are no other constraints in this constructed case.

Represent tests by vertices and a pairwise inability to share a slot by an edge. The operating conditions imply edges AB and BC. The construction in [B.5:5.1][fpf-b5-5-1-ref] produces slots {A,C} and \{B\}; reading the result back means that neither exclusive resource is double-booked.

If A and C also need the same observer throughout and the observer can attend only one test at a time, add AC. The triangle needs three slots.

**Would a second fixture let A and B run together?** Return to the original graph. Yes, if the fixture was their only conflict and both tests can use the new arrangement. Suppose instead that, in addition to the fixture, A and B both need the same observer throughout their runs, and that observer can supervise only one test at a time. C needs no observer. We would have drawn exactly the same graph. Now the second fixture leaves AB in place.

For one independent removal, keep the sole cause of each edge or mark it “several”. The second fixture can remove the edge only when the conflict it resolves was the only one (§4).

**Where does the graph fail?** Now let the only constraint be one 5 A supply. Each test draws 2 A. Every pair fits. The empty graph misses the overload when all three run. Keep the currents and the capacity constraint for each slot.

