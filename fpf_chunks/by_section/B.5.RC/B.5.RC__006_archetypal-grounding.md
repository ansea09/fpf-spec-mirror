---
chunk_kind: "child"
pattern_id: "B.5.RC"
pattern_title: "Recover a Construction from Its Description"
section_id: "B.5.RC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.RC/B.5.RC__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.5.RC — Recover a Construction from Its Description"
  - "B.5.RC:5 — Archetypal Grounding"
line_start: 55002
line_end: 55041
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

The reader recovers three operations: draw a circle with the given centre and radius; select a common point of the two circles; join two given points by a segment. Finding the third vertex requires both circles. Joining two points by a segment requires both points at once. Drawing the first segment leaves its endpoints available (§4.3). The final triangle requires that vertex together with A and B. The two circles share the segment length AB as radius.

For a small case, place A at (0,0) and B at (2,0). The circles have equations x²+y²=4 and (x−2)²+y²=4. Subtracting gives x=1, and substitution gives y²=3. Thus the two common points are (1,√3) and (1,−√3). Selecting C=(1,√3) supplies the vertex above AB. Joining A to C and B to C completes the construction.

The property follows from how C was obtained: AC and BC are radii of circles of radius AB, so AC=BC=AB. The coordinate calculation also supplies the intersection in the Euclidean-plane account used for this case. A description formulated under a different set of construction rules must obtain that intersection under those rules.

To see why the same two-circle construction works for any two distinct endpoints in the Euclidean plane, use their midpoint as origin and AB as the horizontal axis. For a side of length d, the circle equations give a horizontal coordinate of zero and a vertical coordinate of either √3 d/2 or −√3 d/2. Both points are at distance d from each endpoint. Either point answers an order for one triangle. An order for every possible third vertex needs both, and the circle equations give only those two. Coincident endpoints cannot be the side of a nondegenerate triangle.

**Who chooses the vertex in this example?** A geometry service receives the two endpoints and returns either third vertex C. We need both. Calling twice can give C twice. Both vertices lie on the perpendicular bisector of AB, equally far from its midpoint M on opposite sides. Continue CM past M by the same length. The other vertex is `2M − C`. One reply and the midpoint suffice.

Suppose the recipient keeps each answer but has no construction operations beyond asking for another vertex. If the service must give different answers on successive calls for this side, having one answer puts us one call from completion. From the start, two calls suffice and one cannot. If the service may keep repeating its answer, having one answer still allows a return to the same situation. No number of calls suffices for a guarantee (§4.4.1).

Restore the geometric operations. What if the recipient gets only the coordinates of C? Compare the side from (0,0) to (2,0) with that from (0,2√3) to (2,2√3). Either can yield (1,√3). The missing vertices are (1,−√3) and (1,3√3) respectively. The recipient cannot always recover the pair. Any information that does suffice with C must also let the recipient recover M, the midpoint of that pair.

Change what the sender may ask (§4.4.1). Both parties know the two possible sides, but only the sender knows which one the order concerns. The service’s reply is the only communication to the recipient. The sender may now ask about a translated side. Leave the first side alone and move the second four units to the right. Either answer for the first has x = 1 and either answer for the second has x = 5. The recipient sees only the reply. For x = 5, shift it back four units. The original side is now known in either case. Use its midpoint to recover the other vertex. This construction relies on knowing the two possibilities and agreeing on the requests in advance.

**Now return to sending the original endpoints.** The recipient now retains the midpoint M and receives C for that original side. Allow any two distinct endpoints and require the vertex on the left going from A to B. Reverse A and B. The service may send the same C, and M stays fixed. The required vertex switches. Even the complete pair loses the direction we now need.

One additional yes or no suffices, even if recorded before calling. With shared oriented axes and exact comparisons, turn the arrow AB a quarter turn to the left. Does it point up, or right if horizontal? Save that answer. The two arrows from M to the possible vertices point in opposite directions. Exactly one matches the saved answer. Use C if MC matches and `2M − C` otherwise.

**Back to the method.** A change that defeats recovery can suggest the operation to add. Here reversing the input shows what must be distinguished. Reversing the arrow from the midpoint constructs the other answer. The service decides which vertex we see. The retained direction lets us choose which vertex we use (§4.4.1).

#### B.5.RC:5.2 - Recovering a display-stand assembly design

A team receives a drawing of a display stand and a base, upright and panel. The organizer wants a stand made to the drawing and asks whether its complete packed kit meets a 10 kg carrying limit. The drawing shows how to join the upright to the base and attach the panel to the mounted upright. Each operation requires matching fittings.

Work back from the mounted panel. It requires a compatible panel and an upright already connected to the base. Work forward on the supplied parts. The base and upright fit, but the supplied panel has a different fitting. That prevents assembly with this set. If the drawing specifies a particular panel, obtain the matching specified part. If the organizer permits alternatives, a compatible panel or an adapter may also be considered. Two panels can fit the same upright yet put different loads on its base. An adapter adds a part and a joint. Check each changed connection. Trace the load from the panel through the proposed joints to the base. Compare the load at each with what it can carry in that arrangement. Check any separate limits in the drawing as well.

Suppose the specified panel arrives and its fittings match. The team can now give the assembly sequence. For the carrying decision, identify everything that must travel together. Suppose the verified upper bounds for the base, upright, replacement panel, fittings and case sum to 9.5 kg and cover the complete kit. This shows before packing that the kit is within the 10 kg limit, even if the exact packed mass is unknown. A request confined to how the parts connect can end with the sequence. Delivery of an assembled stand still requires someone to assemble and deliver it.

**Change the supply agreement.** The organizer now accepts either of two panels. The supplier sends one. The crew must pack the adapters before learning which panel will arrive. Either panel fits with a universal adapter. Each also fits with its own dedicated adapter. These are the only ways to fit the parts. Assume every fitting combination of panel and adapter keeps the loads within the limits at the joints and base, all kits under consideration meet the carrying limit, and the crew can recognize the panel before fitting.

For each panel, either the universal adapter or its own adapter suffices. Combining the lists for both panels gives two ways to pack with nothing to spare. Take the universal adapter alone or both dedicated adapters (§§4.3, 4.4.1). Now suppose the crew must permanently fit exactly one adapter before seeing the panel. Packing both dedicated adapters no longer solves the problem. Only the universal one can be fitted in advance with a guarantee of success.

