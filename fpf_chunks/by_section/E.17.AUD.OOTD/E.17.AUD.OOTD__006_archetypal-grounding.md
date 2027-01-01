---
chunk_kind: "child"
pattern_id: "E.17.AUD.OOTD"
pattern_title: "Clarify the Primary Subject of a Publication Unit (PublicationUnit Primary-Subject Discipline)"
section_id: "E.17.AUD.OOTD:5"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.AUD.OOTD/E.17.AUD.OOTD__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.17.AUD.OOTD — Clarify the Primary Subject of a Publication Unit (PublicationUnit Primary-Subject Discipline)"
  - "E.17.AUD.OOTD:5 — Archetypal grounding"
line_start: 137841
line_end: 137913
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.16.0"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.20"
  - "A.21"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.RT"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.2.2a"
  - "E.10"
  - "E.14"
  - "E.17.AUD.LHR"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.19"
  - "F.18"
keywords:
---

### E.17.AUD.OOTD:5 - Archetypal grounding

The cases below show alternative outcomes in architecture, operations, episteme publication, a return to comparison, and a changed concern. They do not prescribe a progression.

#### E.17.AUD.OOTD:5.1 - Architecture note shifting into rollout work

A short architecture memo begins with:
`This note is about the proposed service boundary between catalog and checkout.`

Three paragraphs later it says:
`We should therefore assign rollout responsibility to platform and stage migration in two sprints.`

The memo moved from the interface to a proposal to assign and schedule rollout. Mark the transition if the reader needs both, or put independent rollout work in its own unit. Moving from describing to assessing the same interface need not change the `C.2.1` `EntityOfConcern` of the episteme.

For an introduction, “This note introduces the service boundary between catalog and checkout. Rollout is outside its scope” can finish the job. For an assessment, keep the two sides together and give the finding. Suppose checkout must handle every agreed catalog response. The agreement includes “item unavailable” as a response the catalog can send. Checkout cannot handle “item unavailable” as the agreement requires. The current interface therefore fails that requirement. One such response settles this failure. To establish compatibility for that requirement, show that checkout handles every agreed response under the stated conditions.

Either finding can guide an interface decision. Where a broader assessment also depends on an unknown deployment condition, identify what remains open. A standing rule can assign qualifying rollout work to the duty shift. If a separate allocation is reserved to a particular party, establish that act before reporting who has been assigned.

#### E.17.AUD.OOTD:5.2 - Operations note shifting into approval

An incident note begins as a comparative review of timing variance and operator context.
It ends as if it already recommends a production action.

The incident may stay the primary subject while the move changes from comparison to recommendation. Mark the change if the reader needs both. To communicate an existing approval, cite its authoritative outcome and scope. For a status inquiry, check what the applicable rule and the available decisions establish. Was approval required? Has the authority approved the proposal, refused it or deferred the decision? Distinguish a pending decision from one whose outcome you have yet to find out. If a decision was made, check when and under what conditions it takes effect. If a decision is outstanding, identify who can make it. Take the proposal and its grounds to that authority when the commission or a duty requires it.

Use `C.11` if the new text chooses among already available actions. If an actual approving communication and an instituted permission matter, keep the `A.2.9` communicative Work and the `A.2.8.PER` grant relation separate. Use `A.21` only when a current `OperationalGate(profile)` publishes a gate decision.

#### E.17.AUD.OOTD:5.3 - Semio-heavy text mixing one local section and wider architecture strategy

A semio note starts about one selected pattern section and ends as if it had decided the packaging strategy for the whole overlay.

Here the primary subject broadens from the selected section to the whole overlay, and the carried move broadens from local interpretation to strategy. The unit should state:
- what the note is about now;
- what concern and move it carries over that subject;
- and what wider architecture strategy remains outside the current unit.

If the commissioned question is the packaging strategy itself, inspect what the section establishes for it. For example, a section cannot be distributed unchanged for independent use if its reader needs a definition available only in another, inaccessible section. That finding can settle a request to assess this option. To design a workable distribution, establish which definitions readers need together and how each reader will obtain them when needed. The list of required terms from this one section can contribute to that design.

#### E.17.AUD.OOTD:5.4 - Unit stabilizes and bounded comparison becomes primary

A review note first shifts between the selected interface boundary, the move it is making over the current evidence, and the rollout implications around that boundary.
Suppose the incident evidence establishes that the catalogue sent an update and checkout rejected that same update. The review group asks for a question to put to the designers before selecting an interface. The reviewer opens the note with its scope. “The operator needs to recognise rejection in time to respond. We are asking how to compare the two proposals for this purpose. Rollout remains outside this enquiry.”
`The catalogue sent an update and checkout rejected it. Which of the two proposed interfaces would tell the shop operator that checkout rejected the update? Trace a rejection through each interface to what the shop operator can see. Could a timeout with no rejection give the operator the same message? Trace other possible outcomes to what the operator could learn from the reply or a permitted status lookup. Include a late or missing reply where possible. Can the operator recognise rejection of this particular update when the answer is needed?`

The note now frames a comparison of the two interfaces for one use. Readers can see why recognition matters and what remains to be established. The note makes no finding about either design.
`PublicationUnit Primary-Subject Discipline` has done its job.
If the remaining question is now one bounded comparison between the already pinned options over the same evidence, use `E.17.ID.CR` for that contrast. The unit needs no further stabilization for this purpose.

#### E.17.AUD.OOTD:5.5 - Outside observation changes the live concern or carried claim

A release-readiness note is already explicit that it is about one candidate publication or view and the risk state visible from the current evidence.
Mid-review, an external vendor bulletin and a new field observation change the reported failure boundary for that same candidate.

The candidate and the question about its current risk can both remain the same while new evidence changes the answer. For an earlier date, distinguish what was known then from what later evidence establishes about that date. Reconsider the latter finding too. Reconsider a pending decision if its grounds have changed. An `EntityOfConcern` change arises only when a claim-bearing episteme has a different entity participant under `C.2.1`.
For the unit and the further work it supports, choose the applicable continuation:
- stop the current unit at the originally declared evidence boundary and open a new downstream record for the changed question;
- revise the affected claim in the same unit, retaining the original question and bounds wherever they still apply;
- or use the downstream decision or work pattern whose instructions now fit once approval, execution, or another downstream decision publication becomes the primary question.

For an evidence claim trace the bulletin or field observation under `A.10`. For currentness use `G.11`. Use `C.11` for a later choice, `A.2.9` and `A.2.8.PER` for an approving act and its permission effect, `A.15` for a work claim, and `A.21` only for an actual gate decision.

#### E.17.AUD.OOTD:5.6 - Deliberately sectioned multi-subject review packet

A release-readiness group needs one packet for one meeting. The packet contains three sections with distinct headings:

1. **Interface-boundary options** — compares two architecture alternatives.
2. **Incident evidence** — summarizes the observations that discriminate between those alternatives.
3. **Rollout constraints** — states constraints the later approval decision must respect, without assigning work or granting approval.

The local one-subject heuristic does not force three documents. The packet has one umbrella subject that fits all three sections—`the evidence and constraints needed to review the interface-boundary choice`—and one bounded use: inform the review, not approve rollout. The headings distinguish the three moves. Compare the work of locating and keeping separate accounts in step with the work of finding and updating the relevant sections in one packet.

Suppose removing the headings also removes the only indication of whether a constraint governs the options or records a decision. Restore that distinction in the wording or keep the headings. A short narrative with only one small shift may instead declare that transition. Reconsider separate publication when the rollout section starts assigning responsibility, serves another audience, needs independent reuse, or becomes an approval input with its own reliance boundary. Split if a section in the packet cannot meet those needs or the split saves enough work or risk to justify maintaining the connection.

