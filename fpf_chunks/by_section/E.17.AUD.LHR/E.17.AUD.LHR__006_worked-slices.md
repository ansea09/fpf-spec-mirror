---
chunk_kind: "child"
pattern_id: "E.17.AUD.LHR"
pattern_title: "Restore the Local Meaning of an Overloaded Word or Phrase (Local Head Restoration)"
section_id: "E.17.AUD.LHR:5"
section_title: "Worked slices"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.AUD.LHR/E.17.AUD.LHR__006_worked-slices.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "E.17.AUD.LHR — Restore the Local Meaning of an Overloaded Word or Phrase (Local Head Restoration)"
  - "E.17.AUD.LHR:5 — Worked slices"
line_start: 135925
line_end: 136027
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.20"
  - "A.21"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.RT"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.2.P"
  - "E.10"
  - "E.14"
  - "E.17.AUD"
  - "E.17.AUD.OOTD"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "F.18"
keywords:
---

### E.17.AUD.LHR:5 - Worked slices

The following cases illustrate local repair, transfer to comparison or whole-unit repair, and reopening after changed observations. They are alternative outcomes, not a recommended sequence.

**Worked-slice aid.** The cases below display the overloaded local lexical head, its kind and active reading, the primary entity or relation, the carried action, outside work and repair disposition. Use this arrangement when it helps recover the repair; an adequate repaired sentence needs no separate output schema.

#### E.17.AUD.LHR:5.1 - `review` carries two jobs

A note says:
`This review establishes the release boundary for the service.`

Two sentences later it says:
`The review should therefore assign rollout responsibility to platform.`

Suppose the author confirms that `review` names this note. It can show the release boundary. Even a precise boundary can be consistent with several parties taking charge of rollout.

If the request was to report the release boundary for the service, the note can end with that boundary. If the same commission also calls for assigning responsibility, identify who can make the assignment and how the boundary bears on that choice. The authorized assignment has its own grounds. For a proposal to change the agreed scope, follow the applicable agreement. It may entrust the change to a service or require several parties to agree.

#### E.17.AUD.LHR:5.2 - A published text is mistaken for the policy it describes

A paragraph says:
`This text is the policy.`

Suppose the issuing record identifies a separately adopted policy and calls this passage an account of it. That gives us grounds for the intended reading. If issuing the passage itself adopts the policy under the governing rule, preserve that different claim (E.17.AUD §5.5).

The intended subject is the policy. `Text` names the expression through which readers learn about it. Approving the policy, giving it effect and arranging rollout each require their own grounds.

**Repaired sentence.** `This published text describes the policy.`

The repair changes the predicate too. Calling the text ‘published’ alone would still identify it with the policy.

**Recovery reading.** Stay in `E.17.AUD.LHR`: the local lexical head now identifies the intended expression, the same local unit no longer shifts, and no neighboring reading has become primary.

#### E.17.AUD.LHR:5.3 - Semio-heavy family name does too much work

A semio note says:
`This interpretation clarifies the package.`

The paragraph compares two parts of the package in one review unit. That narrows the subject but still leaves open whether `interpretation` names the unit, the comparison it presents or a conclusion drawn from it.

If the local definition identifies the unit, write “This review unit compares the two parts” and identify them. If it names the comparison, say which parts are compared and by what criterion. If it identifies the conclusion, state what the comparison establishes about those parts. Without that distinction the reader can still recover the comparison where the paragraph supplies it. Retain only what the source supports.

Here `ComparativeReviewUnit` governs the comparison. Neither the family name `InterpretationDiscipline` nor the comparison settles the wider architecture strategy.

The repaired paragraph can answer a request for that comparison. If the reader asked how the whole package works, retain the comparison as a contribution and supply the connection between the compared parts and the organization of the package (C.39.GA:4).

#### E.17.AUD.LHR:5.4 - Local repair selects bounded comparison

A comparison note says:
`This review shows option A is safer than option B.`

But the unit is one comparative review note over already pinned source epistemes or publications, not a publication-unit reading-instability case and not yet a publication-unit stability case.

Local repair:
- overloaded local lexical head = `review`;
- restored lexical-head kind = comparative review unit;
- active local comparison = compare the pinned options within this review unit; the whole release process remains outside;
- primary entity/relation = the proposed safety contrast between the options described by the pinned sources;
- carried move = make one bounded contrast visible over already available source epistemes or publications;
- outside work = rollout choice or approval.

Recover the declared safety criterion and source-backed contrast through `E.17.ID.CR`. If either is missing, leave the contrast unresolved and return to its sources; the repaired head alone establishes no comparison result. Suppose the review concerns guarding an accessible stretch of moving belt. Read what each design specifies for that stretch. If the first drawing specifies a fixed guard and the second specifies an open belt there, the repaired sentence can give the contrast directly:

`Design A specifies a fixed guard over the accessible stretch of belt. Design B specifies that stretch unguarded.`

**Recovery reading.** Finish the local repair here. Use `E.17.ID.CR` for the remaining bounded contrast over the now-stable unit.

#### E.17.AUD.LHR:5.5 - Local repair exposes publication-unit reading instability and must apply whole-unit discipline

A release note says:
`This document records the release decision for the candidate.`

After one sentence, the same unit starts talking as if it were:
- the review publication unit that compares evidence;
- the decision object;
- and the rollout work that follows if approval is recorded.

Changing `document` to `release note` leaves the claim that it records a decision. The heading alone does not establish that. If the reader needs only to locate the discussion, write ‘This release note concerns the proposed release of the candidate.’

If the entry attributes “defer until the seal test passes” to the authorized release owner and the provenance confirms that decision for this candidate, the editor can report the deferral. If the reviewer only recommended deferral, report the recommendation. An entry that contains both can identify the reasoning and the decision. If the distinction matters and the source leaves it open, state which outcome remains unknown and what would settle it.

In this example the following paragraphs still move from weighing evidence to reporting a decision and then to carrying out rollout. Mark the change of move and the boundary of the work that follows. A heading alone cannot grant rollout authority.

**Recovery reading.** Keep the restored head as the local result and stop expanding the local repair. Apply `E.17.AUD.OOTD` because the unit’s reading still shifts after that repair.

#### E.17.AUD.LHR:5.6 - Outside observation changes what the same head can support

A status note says:
`This note captures the current rollback state for the candidate.`

Mid-review, a new vendor bulletin changes the reported failure boundary and pushes the surrounding conversation toward approval pressure.

Local repair can still clarify the current sentence:
- overloaded local lexical head = `note`;
- restored lexical-head kind = review publication unit;
- active local reading = current review publication unit, not downstream approval record;
- carried move = capture the rollback state visible on the current evidence slice;
- outside work = any new approval, adjudication, or widened authority step.

The new bulletin can change the answer to the same question about the current rollback state. Keep the restored meaning of `note` and update the finding if the evidence warrants it. Keep what was known at the earlier date. Reassess the state at that date if the bulletin bears on it.

**Recovery reading.** Establish which state and date the reader needs. Open a new approval or a wider review question when the commission or an applicable rule calls for that work. The change in evidence by itself grants no authority to approve.

