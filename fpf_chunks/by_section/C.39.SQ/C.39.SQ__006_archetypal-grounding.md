---
chunk_kind: "child"
pattern_id: "C.39.SQ"
pattern_title: "Evaluate and Improve a Synthesis"
section_id: "C.39.SQ:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.SQ/C.39.SQ__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.39.SQ — Evaluate and Improve a Synthesis"
  - "C.39.SQ:5 — Archetypal Grounding"
line_start: 99693
line_end: 99753
dependencies:
  - "A.19.ECS"
  - "C.16"
  - "C.39.SMS"
  - "E.22"
  - "E.23"
  - "E.7"
  - "F.0.2"
keywords:
---

### C.39.SQ:5 - Archetypal Grounding

#### C.39.SQ:5.1 - Which origins can we forget?

Two teachers offer one explanation in place of two. A surveying class works with exact signed rises between successive points. A music class works with signed intervals in semitones between successive notes in a fixed tuning. Neither class needs the whole of the other's discipline. Both need to know which comparisons they can still make without the original readings, and what to recover if one link goes missing.

An early note says, “A sequence of changes preserves the shape. Pick any starting value and add the changes.” It even reconstructs both worked examples from the first value written above each one. What is “shape”? Which comparisons survive? Both examples can still succeed if the teachers have silently supplied the missing origin.

**Derive the test from the job.** Allow any finite line of positions, with exact integer values in the agreed unit of each class, signed differences along the line and any specified absolute values. The only constraints are those given; assume they are consistent. Can we recover a difference we need, even between non-neighbours? Can we recover an individual value? If not, what additional reading would suffice? These questions also make sense for a method which never reconstructs the full line.

**Try a revision.** Keep adjacent positions connected wherever their difference is known. Within a connected stretch, adding the signed changes from one position to another gives the difference: every intermediate value enters once with each sign and cancels. Reverse the sign when walking backwards. One known value therefore fixes every value in its stretch. Without one, shifting the whole stretch by the same integer preserves every observation. With no other constraints, we can shift each unanchored stretch independently.

So the difference is determined **within a stretch or between two stretches each with a known value**. In any other cross-stretch comparison we can shift a free end by moving its stretch. That changes the answer without changing the data. Find a known value in each required free stretch to recover absolute values. If all we need is a difference across a gap, one signed difference linking the two stretches suffices; no absolute reading is needed.

**Return to the practices.** In the first class one surveyed elevation fixes the elevations along its traverse. In the second, knowing the pitch of one note fixes the pitches in a connected phrase. Two separated phrases can each keep all their intervals and be moved in pitch independently. A key change can preserve a tune's intervals and still put it out of a singer's range. The interval argument by itself gives no absolute range. If the class records only pitch classes modulo twelve, an octave displacement of a single note preserves those observations. Even with a starting pitch we cannot infer all the pitches. The integer-interval interpretation failed locally. There is no reason to withdraw the elevation result.

**Could we just say “use the appropriate distance”?** On the traverse the horizontal separation and the length of the path can both be known without settling which point is higher. Even unsigned changes in height lose the direction of each rise or fall. The requested comparison is a difference in elevation. That is why the first class needs signed changes in that quantity (§4.2).

#### C.39.SQ:5.2 - Which judgement changes?

Here the two teachers' stated methods are the source basis. The gain sought is one explanation that could replace two classroom derivations, not a discovery about the professions. Suppose the teachers previously taught separate cancellation and free-shift arguments. If they already used this common proof, the revision may restore an omission in the note but earns no new economy over their joint practice.

* **Early note.** On the declared task, the joint derivation merits 2. It supplies a means to produce one realization on an unbroken line with no fixed value. With a value fixed, an arbitrary start can violate the assignment. The note gives no rule for deciding which requested answers are forced. If it also derived necessity and sufficiency on an unbroken line, that would be 3: the promised disconnected case would remain. If only “shape” and the two completed examples remained, a promise of shared reasoning would merit 1. Separate solutions offered as the entire synthesis with no common contribution would merit 0.
* **Revision.** Both classes can recover their derivations, including the gap. Arbitrary shifts prove the limits for every permitted input. Joint derivation and warrant reach 4. “Known value in this stretch” tells the reader what to seek where “given starting value” might prompt an unnecessary search at the beginning. The common proof can replace the two old ones with unit, sign and interpretation left local. The gain is a shared derivation. Two applications still need two interpretations. There is no observation of teaching time.
* **Extra reach.** Suppose the teachers also value a method for branching routes. In a connected network with consistent signed differences, add along any path. Two paths agree because they both give the same endpoint difference. Shifts of unanchored components still prove necessity. This justifies 5 on extent if branching was the agreed stretch, the same proof is still accessible and the added burden acceptable. If branching was required from the outset, the result on lines alone was 3.
* **Outside or unknown.** A register of the two classes for choosing a timetable has no synthesis claim. If the brief promises fewer mistakes by learners but all we have is the derivation, that effect is unknown, even after the revision.

**Check the check.** A proposed shortcut says, “After a break, nothing can be compared across it.” Both original examples still work. Place a known value on each side. The shortcut wrongly rejects a determined difference. Another repair requires a known starting value in each stretch. It wrongly rejects a known value at the other end. If the first shortcut is presented as a universal rule, withdraw it. A derivation restricted to two unanchored stretches can still stand. The same limited result offered with honest bounds needs no retraction. Both remain narrower than the task. Preserve both counterexamples, but use the argument for arbitrary stretches to establish the rule. To test actual use, leave the choice of what to recover open.

#### C.39.SQ:5.3 - Did a change in the test hide a loss?

The teachers in §5.1 want a leaflet to explain **why** a difference is or is not determined, both within a stretch and across a gap. The pupils can add signed changes from a known value. Neither cancellation nor the effect of choosing an arbitrary origin can be assumed as prior knowledge. The old leaflet explains cancellation within one stretch but says nothing about a gap. Its replacement treats only separated stretches. It explains how to recover the endpoints when each stretch has a known value and how shifting one free stretch changes the difference otherwise.

The old examination asks for the argument within one stretch. The new one asks for the argument across a gap for every placement of known values. Check each leaflet alone against both examinations (§4.5). Each supplies its own answer. Exchange examinations. The old leaflet lacks the argument about independent shifts. The new one leaves pupils to discover why a single arbitrary zero works for both positions in an unanchored stretch. For the explanations promised, **both merit 3 on extent**. The gain on gaps conceals a loss within a stretch.

Could a pupil still do both jobs? Someone who knows that a common shift cancels can put zero at one point, reconstruct both values and subtract. Ask the pupil why a change of origin cancels within a stretch and when two stretches could shift independently. The answer can change our judgement of the pupil’s preparation. For the class as stated, restore the missing argument to the leaflet (§5.1).

**Who chose the observations (§4.2)?** A teacher replaces “Find out which observations the theory would need” with “Explain the observations supplied”. The pupil may explain every observation correctly. This leaves open whether the pupil could identify a missing measurement. Before showing the readings, ask what to measure and why. If deciding *when* to investigate matters, even that question supplies a cue. Observe an occasion to initiate the investigation. Establish what the class's work warrants before using the mark to assign responsibility for an actual survey (§4.5).

**Which operation does the name suggest (§4.3)?** A pupil used to adding changes from the first point might read “known starting value” as a reason to seek a measurement there. Suppose only the last point has a known elevation. Can the pupil start there? Follow the traverse backwards, reversing the signs (§5.1). In the leaflet say “start at any point in the stretch whose elevation you know”. For the music class start at any note in the stretch whose pitch is known. To find out what the wording actually prompts, observe where pupils start before showing them a direction or a worked solution.

#### C.39.SQ:5.4 - What separates 3 from 4 and 4 from 5?

Here are examples to try against the evidence required for 4 in §4.4. In the middle column, identify the usable part before awarding 3. A mistaken attribution or an inaccessible instruction may defeat even that part. For the last column, first establish sufficiency, including the repair of the indicated limit. Establish who would benefit from the gain and why it matters for this evaluation. If the work depends on it or the assignment already calls for it, include it in the judgement for 4. For 5 identify a worthwhile gain beyond that point and compare its cost.

| Property | Where a partial answer might stop | What else might help once the practitioner can do the job? |
|---|---|---|
| Purpose | A handbook helps readers check a proposed team but always supplies one, even when readers must also select a team. | Readers can also renegotiate a constraint that would prevent selection. |
| Extent | Separate uses covered but a joint use left out. | A justified extension to a previously excluded population. |
| Source fidelity | One tradition recovered and another misrepresented. | Resolve a further dispute by identifying a hidden difference in premises. |
| Common ontology | Identity settled within each source but not across them. | A simpler common distinction also removes a redundant category without loss. |
| Level of abstraction | A sound principle in one discipline without the promised transdisciplinary result. | Derive a wider condition that explains when the invariant survives a new interpretation. |
| Joint derivation | One branch imports its solution. | Deriving when a change at one end undoes a result at the other. |
| Construction, when promised | A reader can build from a supplied shortlist but cannot find the missing parts when no list is supplied. | A second construction survives loss of a formerly indispensable resource. |
| Gain over the alternative | One proof can replace two of three promised derivations. | A second family of derivations becomes dispensable without losing a choice of grounds. |
| Warrant | A valid guarantee for fixed inputs, only demonstrations for changing ones. | An exact boundary replaces a sufficient restriction and recovers excluded uses. |
| Guidance from names | A safe full name but a misleading lookup term. | A short term also directs another language community to the right distinction. |
| Access to the argument | An expert route works but an agreed second route needs a tutor. | One less prerequisite now suffices for the same judgement. |

Try one change in the commission. Did the reader need to **select** a team, or only to check one supplied by a colleague? The same account can fall short on the first question and suffice on the second (§4.1).

