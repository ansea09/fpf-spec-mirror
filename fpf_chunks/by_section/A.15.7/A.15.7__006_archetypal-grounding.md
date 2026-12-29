---
chunk_kind: "child"
pattern_id: "A.15.7"
pattern_title: "Situation-Responsive Work Steering and Next-Action Selection"
section_id: "A.15.7:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.7/A.15.7__006_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.15.7 — Situation-Responsive Work Steering and Next-Action Selection"
  - "A.15.7:5 — Archetypal Grounding"
line_start: 36745
line_end: 36798
dependencies:
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.15.6"
  - "A.19"
  - "A.3.1"
  - "B.1.5"
  - "C.11"
  - "C.18"
  - "C.24"
  - "F.6"
  - "G.11"
keywords:
---

### A.15.7:5 - Archetypal Grounding

#### A.15.7:5.1 - DJ performance

The DJ is already performing. Follow the choice of the next track to distinguish a method for steering ongoing work from the particular action selected as the music and crowd change.

In this constructed case, assume the full A.15.1:4.1 admission basis is independently established for one performance from 20:00 to 21:00 UTC on 20 July 2026, including that occurrence's A.1:4.2 common construction. Its complete history satisfies the declared local containment predicate's boundary, window and applicability conditions for the admitted System `EventService-1`. The independently identified performer System is the DJ. The local `SetPerformerRole` criterion requires control over track selection and transition; the observed behavior satisfies it independently of the Work label. The declared `SetPerformanceAssignment` species assigns that kind when event designation and control of the set's playback obtain. Both stipulated facts establish `RA-DJ-Set1` for the stated set and window.

The performance history shows the DJ following the independently identified `EventPerformanceMethod-1`. With admission established, identify `SetWork-1 : U.Work` and assert its grounded domain-Method enactment and containing-System relation. No assignment-bound attribution is requested.

The DJ is already performing under that Method. The current track is ending, the DJ hears that room response has fallen, one promised genre constraint applies, and three known tracks fit the remaining time. In this set the promised dance genre must continue through the transition. One track would change genre. Of the two tracks in that genre, one opens without a beat. The other opens with the four-beat pulse the DJ can still hear the dancers clapping. In the headphones the next downbeats align. The DJ chooses the track with that pulse and will hold the current loop if the decks drift apart before the change.

The genre condition eliminates one track. The crowd cue and the check in the headphones give the DJ a reason for this choice between the two eligible tracks. Losing alignment changes the next action. The described selection, cue check and stop condition supply the separate basis for saying this Work also enacts the steering Method. The performance history supplies its domain-Method enactment; neither claim follows merely from the other. The playlist supplies the available material; the performance and selection facts above ground the two enactment claims.

For a short answer under §4.4, call the track with the matching beat B. “Choose track B. It keeps the promised genre and its beat matches the dancers’ pulse. If the decks drift apart before the change, hold the loop.”

#### A.15.7:5.2 - Social dance or jazz

During one performance, a participant recognizes a familiar phrase ending and chooses a contribution that fits the domain Method and the other participants' current response. A quick forecast is enough because the contribution is reversible and the next cue arrives while the participant can still correct it. If several materially different contributions need comparison, the chooser forms a current option set and opens `C.11`; otherwise no formal comparison record is needed.

The performers, deciding System, musical or movement material, interaction, Methods, and Work occurrence remain distinct. “Improvisation” is a retrieval word here, not a universal Method or permission for random variation.

#### A.15.7:5.3 - Case handling and stale information

A worker is performing one case-handling Work occurrence under a domain Method. A displayed case state predates newly filed evidence. The new evidence changes a fact consumed by the displayed state, so the worker refreshes that affected claim before relying on it. If refresh is unavailable, the worker uses the declared safe fallback or stops. The case file conveys the claims used by the worker; any authority or performed-Work claim keeps its own grounds.

The worker also uses an identified procedure whose version and applicability remain unchanged. The displayed copy has no separate expiry field, and this use requires none. The worker retains that procedure while refreshing the case-state claim affected by the new evidence. The result names the next action and its limits, with no separate certificate for retaining the unaffected procedure.

If the organization's admitted case-handling Method already includes this steering Method, state that composition separately. Do not infer it from the case model or a repeated workflow label.

#### A.15.7:5.4 - AI recommendation

An AI system proposes an inspection action. A sensor condition has changed since the model's last input. The deciding System can refresh the input and check the proposal against the current Method and safety constraints, use a safe fallback or stop. Keep the model and proposal distinct from the Systems using them. Identify who proposed, decided and acted, even if one System did all three. A confidence score establishes neither those roles nor current validity, capability or authority.

#### A.15.7:5.5 - Can we remove a service nobody books?

**Example of a list that guides the choice.** An automatic dispatcher must book one service per parcel before collection. Parcels go east or west. Only the offers reveal the district. The booking service always lists A and B in that order at fixed rates. Of those two carriers, only A delivers on time in the east district and only B in the west. Every eastern parcel also gets a courier offer. No western parcel does. The dispatcher books A when the courier appears and B otherwise.

During a shift the service announces it will hide the courier offer because nobody books it. Both carriers remain available. Can dispatch continue as before? Compare an eastern parcel booked with A and a western one booked with B. The dispatcher would now see identical lists and book B for both. No rule for choosing A or B from those lists alone can guarantee timely delivery.

The supervisor can ask the service to keep the offer visible until a replacement works. For example, naming the district instead of listing the courier would let the dispatcher reproduce the old choices. Its present rule would still book B for both. A developer can change it to choose A for east and B for west by district. If only timely delivery matters, the supervisor could arrange for one carrier serving both districts in time.

**Suppose the dispatch rules change again.** Only A and B are available. The service knows the district and parcel size. Only A delivers on time for eastern parcels and small western ones. Only B does for large western ones. All three cases occur. The dispatcher relies on the service’s message alone. Any reliable code can be agreed in time. Booking takes two values, one per carrier. To report the district too, the dispatcher must distinguish three combinations, east with A, west with A and west with B. If a separate label already gives the district alone, two values again suffice. Both are needed in the west.

What if the dispatcher sees only the parcel size in addition to the message? Suppose every size can go to either district. For small parcels the booking is A in both districts, but the district still has to be reported. For large parcels knowing the district also settles the booking. The service can send the district in both cases. Two values suffice and one cannot do the job. If instead the sender learns only which carrier would be on time, even a full report from that sender fails. With a small parcel and the answer A the dispatcher still cannot report the district (§4.2, step 4).

A booking history may show which carrier was booked each time. Who selected the carrier, using which inputs and which rule? Who placed the order? To investigate who recognized that the offer revealed the district, compare the developer’s original assignment and the material available then with the first proposed rule. The assignment itself might have supplied the clue. If only the installed rule survives, its origin may remain open (FPF.Reference §4).

**Back to your decision.** What can the chooser still work out after the change? What will the chooser actually do with the new information? If you need to know who devised the replacement, recover what each participant had already been given before they proposed it.

#### A.15.7:5.6 - When must the dispatcher learn which reviewer to book?

A disputed reading came from one of two labs. Only the originating lab’s reviewer can check the record in time, and only with a booking. The dispatcher may book one reviewer. If both reviewers are available for booking and the dispatcher learns the origin in time to book the right one, one booking suffices. If either lab could be the origin and the dispatcher has no way to tell which until after booking closes, neither single reservation guarantees review. Seek earlier notice or permission to book both. Even with both booked, allow time to route and complete the review once the origin is known. If neither arrangement works, reconsider the promise. Return to §4.2, step 6, when either the booking deadline or the means of finding the origin changes.

