---
chunk_kind: "child"
pattern_id: "A.15.7"
pattern_title: "Situation-Responsive Work Steering and Next-Action Selection"
section_id: "A.15.7:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.7/A.15.7__006_archetypal-grounding.md"
commit_sha: "4d7650afcd350a22dce87d42393b9429ebf96001"
heading_path:
  - "A.15.7 — Situation-Responsive Work Steering and Next-Action Selection"
  - "A.15.7:5 — Archetypal Grounding"
line_start: 34420
line_end: 34463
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

#### A.15.7:5.2 - Social dance or jazz

During one performance, a participant recognizes a familiar phrase ending and chooses a contribution that fits the domain Method and the other participants' current response. A quick forecast is enough because the contribution is reversible and the next cue arrives immediately. If several materially different contributions need comparison, the chooser forms a current option set and opens `C.11`; otherwise no formal comparison record is needed.

The performers, deciding System, musical or movement material, interaction, Methods, and Work occurrence remain distinct. “Improvisation” is a retrieval word here, not a universal Method or permission for random variation.

#### A.15.7:5.3 - Case handling and stale information

A worker is performing one case-handling Work occurrence under a domain Method. A displayed case state predates newly filed evidence. The new evidence changes a fact consumed by the displayed state, so the worker refreshes that affected claim before relying on it. If refresh is unavailable, the worker uses the declared safe fallback or stops. The case file conveys the claims used by the worker; any authority or performed-Work claim keeps its own grounds.

The worker also uses an identified procedure whose version and applicability remain unchanged. The displayed copy has no separate expiry field, and this use requires none. The worker retains that procedure while refreshing the case-state claim affected by the new evidence. The result names the next action and its limits, with no separate certificate for retaining the unaffected procedure.

If the organization's admitted case-handling Method already includes this steering Method, state that composition separately. Do not infer it from the case model or a repeated workflow label.

#### A.15.7:5.4 - AI recommendation

An AI system using a model proposes the next inspection action, but a sensor condition changed after the model's input window closed. The model and recommendation remain separate from the deciding and performing Systems. The responsible deciding System refreshes the input, tests the recommendation under the current Method and safety constraints, uses a safe fallback, or stops. A confident score establishes neither currentness, authority, capability, nor the action.

#### A.15.7:5.5 - Can we remove a service nobody books?

**Example of a list that guides the choice.** An automatic dispatcher must book one service per parcel before collection. Each parcel goes to the east or the west district. All the dispatcher knows about the destination comes from the complete list of offers it gets before booking. The booking service lists carriers A and B in that order at fixed rates for every parcel. Of these two, only A delivers on time in the east and only B in the west. The service adds a courier option for every eastern parcel and for no others. The dispatcher books A when the courier appears and B otherwise.

During a shift the booking service announces it will hide the courier offer because nobody books that service. Can dispatch continue as before? Compare an eastern parcel for which the dispatcher booked A with a western parcel for which it booked B. Both bookings remain possible. With the shorter list, the dispatcher would book B for both. Even a new rule for choosing between A and B could not guarantee timely delivery. The dispatcher would have exactly the same information in both cases.

The shift supervisor can ask the service to keep the offer visible while a developer prepares a replacement. For example, the service could drop the courier offer and include the district in every reply before booking. That would give the dispatcher enough information to repeat the old choices. Its present rule would still send both parcels by B. The developer can change it to select A for the east and B for the west using the district directly. If only timely delivery matters, the supervisor could instead arrange for one carrier that delivers on time in both districts and use it for every parcel.

A booking history may show which carrier was booked each time. Who selected the carrier, using which inputs and which rule? Who placed the order? To investigate who recognized that the offer revealed the district, compare the developer’s original assignment and the material available then with the first proposed rule. The assignment itself might have supplied the clue. If only the installed rule survives, its origin may remain open (FPF.Reference §4).

**Back to your decision.** What can the chooser still work out after the change? What will the chooser actually do with the new information? If you need to know who devised the replacement, recover what each participant had already been given before they proposed it.

