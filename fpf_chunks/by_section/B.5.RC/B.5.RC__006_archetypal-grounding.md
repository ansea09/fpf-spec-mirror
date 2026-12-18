---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__006_archetypal-grounding.md"
commit_sha: "67309ac30d90ed0d9e525a61580df609ea57032f"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:5 — Archetypal Grounding"
line_start: 51484
line_end: 51513
dependencies:
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "C.29.1"
  - "C.29.2"
  - "C.39"
keywords:
---

### B.5.RC:5 - Archetypal Grounding

#### B.5.RC:5.1 - Recovering an equilateral-triangle construction

A reader has two distinct points A and B in the Euclidean plane and needs an equilateral triangle on side AB. The description says to draw two circles, each centred at an endpoint and passing through the other endpoint, and use an intersection as the third vertex.

The reader recovers three operations: draw a circle with the given centre and radius; select a common point of the two circles; join two given points by a segment. The third vertex requires both circles. The final triangle requires that vertex together with A and B. The two circles share the segment length AB as radius.

For a small case, place A at (0,0) and B at (2,0). The circles have equations x²+y²=4 and (x−2)²+y²=4. Subtracting gives x=1, and substitution gives y²=3. Thus the two common points are (1,√3) and (1,−√3). Selecting C=(1,√3) supplies the vertex above AB. Joining A to C and B to C completes the construction.

The property follows from how C was obtained: AC and BC are radii of circles of radius AB, so AC=BC=AB. The coordinate calculation also supplies the intersection in the Euclidean-plane account used for this case. A description formulated under a different set of construction rules must obtain that intersection under those rules.

To see why the same two-circle construction works for any two distinct endpoints in the Euclidean plane, use their midpoint as origin and AB as the horizontal axis. For a side of length d, the circle equations give a horizontal coordinate of zero and a vertical coordinate of either √3 d/2 or −√3 d/2. Both points are at distance d from each endpoint. Either point answers an order for one triangle. An order for every possible third vertex needs both, and the circle equations give only those two. Coincident endpoints cannot be the side of a nondegenerate triangle.

The Euclidean account supplies the circle and segment operations and their justification.

**Variation on the triangle example. Who chooses the vertex?** Suppose a geometry service takes the two endpoints and returns either possible third vertex C. We now want both vertices. Calling twice can give us C twice. What does C tell us about the other point? Both points lie on the perpendicular bisector of AB, equally far from the midpoint M and on opposite sides of it. So continue the segment CM past M by the same length. In coordinates the other vertex is 2M − C. With this operation available, one reply and the midpoint suffice.

Could the recipient do this with the returned point alone? For a counterexample, compare the side from (0,0) to (2,0) with the side from (0,2√3) to (2,2√3). The service may return (1,√3) for either. The missing vertex is (1,−√3) for the first and (1,3√3) for the second. A recipient who receives only the point cannot always return the correct pair. The midpoint can be recovered from the pair itself. Given C, any information that lets us construct the pair must therefore let us recover M as well.

**Back to the construction.** To find what to keep, try working backward from a completed result. What could you recover from it that the intermediary might have discarded? Check both that the recipient can recover it and that it suffices for the remaining operations. Here the midpoint passes both tests together with C. For a single vertex either reply was enough.

#### B.5.RC:5.2 - Recovering a display-stand assembly design

A team receives a drawing of a display stand and a base, upright and panel. The organizer wants a stand made to the drawing and asks whether its complete packed kit meets a 10 kg carrying limit. The drawing shows how to join the upright to the base and attach the panel to the mounted upright. Each operation requires matching fittings.

Work back from the mounted panel. It requires a compatible panel and an upright already connected to the base. Work forward on the supplied parts. The base and upright fit, but the supplied panel has a different fitting. That prevents assembly with this set. If the drawing specifies a particular panel, obtain the matching specified part. If the organizer permits alternatives, a compatible panel or an adapter may also be considered. An adapter adds a part and a joint. Check each changed connection and any load requirement it affects under the proposed arrangement.

Suppose the specified panel arrives and its fittings match. The team can now give the assembly sequence. For the carrying decision, identify everything that must travel together. Suppose the verified upper bounds for the base, upright, replacement panel, fittings and case sum to 9.5 kg and cover the complete kit. This establishes the mass requirement before packing, even if the exact packed mass is unknown. A request confined to how the parts connect can end with the sequence. Delivery of an assembled stand still requires someone to assemble and deliver it.

