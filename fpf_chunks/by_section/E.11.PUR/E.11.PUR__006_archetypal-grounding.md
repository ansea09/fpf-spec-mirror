---
chunk_kind: "child"
pattern_id: "E.11.PUR"
pattern_title: "Pattern-Use Applicability, Recommendation, and Coordination"
section_id: "E.11.PUR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.11.PUR/E.11.PUR__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.11.PUR — Pattern-Use Applicability, Recommendation, and Coordination"
  - "E.11.PUR:5 — Archetypal Grounding"
line_start: 131275
line_end: 131354
dependencies:
  - "A.10"
  - "A.15"
  - "A.19"
  - "A.19.CPM"
  - "A.19.ECS"
  - "A.21"
  - "A.6.5"
  - "C.22.PFR"
  - "C.24"
  - "C.30"
  - "E.10.MOVE"
  - "E.11"
  - "E.11.PUA"
  - "E.18"
  - "E.18.1"
  - "G.11"
keywords:
---

### E.11.PUR:5 - Archetypal Grounding

#### E.11.PUR:5.1 - Separate grounds for assessment, gate and permission

A team considering a high-cost pump test is asked whether its causal model gives it grounds to expect the proposed intervention to work. C.28 can supply that assessment. A separate decision concerns Friday's use of the rig. A.21 can assess the test against an applicable gate profile. Permission to use the rig depends on the governing rule, who is authorized and when the permission is effective. The causal question can arise before anyone has established an actual C.22.PFR Problem.

For advice on the model, recommend C.28 and give its qualified result. For a decision about running the test, even a favourable model assessment and a passed gate are compatible with the operator's permission taking effect on Thursday or only on Monday. Establish the assessment and permission required for the same test and whether each will apply when the test runs on Friday. A standing rule may already authorize the operator without a separate gate. If an authority must decide and can check the test arrangements while the model is being assessed, the inquiries can overlap. If the decision requires the assessment, allow time to act on it. If the rig must be booked before the answer, check what reservation would still allow the test on Friday if approved and what to do if approval is refused or delayed.

For a local, reversible recommendation with no later reliance, the team can explain the fit and its decision in the working conversation. A recommendation to obtain both results gives the team a way to proceed. The decision to run the test depends on the results it actually obtains.

If a later gate review needs to replay each aspect independently, that review may create current fit findings and a current applicability finding from the then-current basis.

Do not backdate the later findings. If the original readable rationale was retained, it remains the earlier recommendation's historical basis.

##### E.11.PUR:5.1.1 - An earlier result still answers the concern

The team already has a C.28 causal-use result for the same pump model, intervention question, declared use, sources, assumptions and qualification window. The result still answers the model question. Cite it and finish that inquiry. For the Friday decision, use the assessment wherever the governing test conditions require it and settle any outstanding question about permission to use the rig.

If the team uses the result as a premise in a project discussion and the source-to-use account is still implicit, it uses A.10 to make the source → result → claim connection explicit for that bounded use.

If later gate Work relies on that result, retain its required evidence and authority grounds; use A.10 when the source-to-use account remains implicit or the gate's replay needs require that account, naming the result and bounded use.

If new operating conditions change the causal-use assumptions or qualification window, the team reopens that affected C.28 question rather than treating the old result as current or restarting every coordinated pattern use.

##### E.11.PUR:5.1.2 - No new use is worth recommending

An optional check costs an hour and could save at most ten minutes of the same scarce time. It offers no other gain. The present work already meets the need.

The team establishes applicability, compares the hour with the possible saving, and continues without selecting a new use. It needs neither a recommendation episteme with a fictitious candidate nor a refusal document.

If asked why, it states the cost comparison in the conversation.

If new information makes that check capable of preventing a consequential loss, the team reopens this comparison. If the check becomes obligatory, the earlier optional-advice conclusion does not discharge the obligation. A less burdensome check with a worthwhile expected result can support the ordinary positive recommendation instead.

#### E.11.PUR:5.2 - Unordered complementary uses

A clinical team needs both terminology repair and evidence review before revising a protocol. Would changing a term alter which studies count? If so, revisit the search or align the scopes before combining results. Here both wordings select the same studies and observations and support the same use of the findings. Neither task needs the other’s result. Both retain their conditions of use in either order.

State an unordered coordination with respect to the two results. Neither is a prerequisite for the other. Available working hours may still determine which pattern can be used first. With a flexible calendar one practitioner can choose either sequence. To schedule the uses concurrently, check that the assignments, permissions and resources allow both tasks to proceed together in the available time. Would either occupy a performer or resource the other needs at the same time? The local judgement needs no coordination episteme or ordering relation.

If the later protocol revision becomes a named reliance that needs the coordination replayable, materialize one `PatternUseCoordination@Context` with `orderingMode=unordered` and no ordering relations. Coordinating these two uses establishes neither a lifecycle nor a WorkPlan.

#### E.11.PUR:5.3 - Result-based precedence

A design team's comparison rule requires the exact evaluation coordinates for candidates X and Y and their intended review question. The coordination selects its A.19.ECS candidate to supply that EvaluationCharacteristicSpaceSpec under a stated criterion for this task. The known rule, required content and supplier selection establish prerequisite-result precedence even while the spec is absent. Readiness is false when absence is known, or unresolved when its existence/applicability is unknown.

When the actual spec and its basis meet those receiving conditions, readiness can be supported. A named later reliance that needs addressable closure also requires the current PUA finding.

If an earlier ECS result already meets them under §4.2.1, use the spec and reconsider the need to put a new ECS use first. A separately commissioned new comparison is due even if the spec answers the technical question. A spec for a different question needs its own grounds.

If the comparison rule no longer requires this content, the dependency fails; if the rule itself is missing, the dependency is unresolved. Neither result changes candidate inspection or supplies Work authorization.

#### E.11.PUR:5.4 - When a method precondition establishes precedence

An already-current material-kind classification is a solutionConditions fit fact for one machining candidate; it supplies no second candidate and no ordering pair.

Candidate A inspects the intact surface of one specimen and candidate B destructively tests that specimen. If B destroys the surface condition A needs and A-before-B preserves both applicable uses, the methodPrecondition predicate supports that direction.

If B leaves A's required condition unaffected, this ground supplies no precedence. Two individually fitting candidates alone do not establish an edge.

#### E.11.PUR:5.5 - Shared resources and changes to support

Two candidate uses require the same exclusive instrument. Exclusion alone leaves their coordination conflict unresolved.

An applicable selected schedule S1 assigning A before B supplies the directional sharedConstraintResolution basis; an applicable S2 selecting B before A defeats that A-before-B claim.

An unknown priority rule leaves the direction unresolved. Adding both opposite edges would violate the strict-order cycle condition.

If a coordination description copied an old ECS expectation, replace the copy with the current exact expectation and required-content/supplier basis. Reassess the dependency only where that semantic content changed.

A new closure or witness can instead change readiness without changing the ordering relation.

A new rendering of S1 is descriptive; an actual change from S1 to S2 is constitutive and requires the changed order to be assessed. Candidate fit and unrelated dependencies remain usable.

#### E.11.PUR:5.6 - A higher recommendation score can reduce useful fit

An assistant ranks candidate pattern uses by historical recommendation acceptance. The familiar `A.21` gate candidate receives a higher score and is recommended first more often for causal-use uncertainty. For the same mix of requests, acceptance rises while extra detours delay the needed `C.28` assessment without compensating benefit.

The score rose while the time to a useful result worsened. Keep the historical score as telemetry, apply `E.13` to the substitution, and base the recommendation on current applicability, expected result, any current receiving use, and the other candidates still under consideration. A higher score is not another fit finding.

