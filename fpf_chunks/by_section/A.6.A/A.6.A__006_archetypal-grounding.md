---
chunk_kind: "child"
pattern_id: "A.6.A"
pattern_title: "Affordance and Action-Invitation Precision Restoration (ACT-INV)"
section_id: "A.6.A:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.A/A.6.A__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.A — Affordance and Action-Invitation Precision Restoration (ACT-INV)"
  - "A.6.A:5 — Archetypal Grounding"
line_start: 27455
line_end: 27506
dependencies:
  - "A.15"
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.16.2"
  - "A.3"
  - "A.6.B"
  - "A.6.P"
  - "A.6.REL"
  - "A.7"
  - "B.4.1"
  - "B.5.2.0"
  - "C.16.Q"
  - "C.2.2a"
  - "C.2.4"
  - "C.2.5"
  - "C.2.6"
  - "C.2.7"
  - "C.2.LS"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
  - "action-first language"
  - "affordance"
  - "detection"
  - "inquiry question"
  - "physical opportunity"
  - "wording recovery"
---

### A.6.A:5 - Archetypal Grounding

#### A.6.A:5.1 - Which action or inquiry does the sentence suggest?

Read an affordance-like sentence as a question about its intended meaning. The result can be an ordinary supported claim, a proposed action, an inquiry question, or a gap. Keep the subject conditions that make that result usable. An optional record can express the result but does not give different subjects one obtaining predicate.

#### A.6.A:5.2 - What action is possible, who can detect it and what is permitted?

**Draft:** “The alarm calls for rollback.”

**Repair A — control and incident line**

The operations team is considering a rollback of release R41 on this cluster during the current window. Its runbook describes the proposed method. The alarm signals a service condition under a detection rule. What intervention, if any, does the incident policy permit here? Check whether the alert record and error budget series supply the evidence it calls for over the relevant period.

Can the team complete that rollback in this window? Check the incident policy and authority. For feasibility trace the runbook from the current release. Work back from the required finish through operation times, allowing for any earlier deadlines. Fit the operations together with the performers, access and equipment actually available. For a guarantee, check that the team can choose each step in time even when an earlier result is still unknown (A.3.2.DE §4.1.1). Report any established permission, prohibition, duty and admission decision separately. State what the alarm leaves open. Nothing here establishes performed rollback.

If the receiving operational review uses `VP.OperationsControl`, resolve its `U.ViewpointRef` under `OperationsControlScheme_2026`. `OperationsRollbackView_9` remains an independently identified C.2.1 episteme and a `U.View` only if its E.17.0 conformance obtains. These are optional, separately established references, not additional requirements to understand the alarm sentence.

**Recognizable near misses.** A runbook reference alone does not establish that its Method has been selected for enactment. A viewpoint field does not make a dashboard a `U.View`. The alarm, a recovery note or a `PolicyHook` does not prove duty, gate passage or performed Work.

**Repair B — ecological and robot line**

**Draft:** “This handle affords pulling.”

Recover the proposed physical claim: ServiceRobot_R2 can pull DoorHandle_17 along Axis_A1 in Window_W1 while the door is closed, under the actual reach, grip and clearance conditions described by ReachEnvelope_RE2, GripClass_G1 and ClearanceProfile_CP3. The reach description is not the physical reach condition itself. PerceptionStack_PS4 is the detector; DepthFrame_883 and ContactModelRun_17 are candidate evidence.

**Result with the supplied information.** These names identify the question but provide neither the physical obtaining predicate nor its required readings. Return: “Can R2 pull this handle along A1 in W1 under the specified grip, clearance and reach conditions? The applicable physical rule and its supported inputs are still needed.” A rule that requires sufficient contact force or a collision-free path must say so and be supported by the relevant measurements or model result. Naming G1, CP3 or a model run does not establish those conditions.

When that subject rule and the evidence support the claim, return the qualified physical statement directly. If the receiving task instead needs an executable manipulation plan and already has a suitable domain method, use its required observations and constraint representation. Reuse any adequate existing interpretation; producing another recovery note adds nothing by itself.

With the same robot, grip, clearance, reach and door facts, changing PS4 can change detection without changing the physical opportunity. Changing an operator cue can likewise change what the operator notices. Withdrawing the description changes its availability; it does not close the door or remove the opportunity. A different, information-constituted relation must be assessed under its own predicate rather than inferred from this physical case.

#### A.6.A:5.3 - When a problem statement leads to a new question

**Draft:** “This problem asks for a better question.”

**Repair A — epistemic probe line**

`ProblemFramingEpisode_PF3` is the framing account, `ResearchTeam_A` the intended inquirer and `Reviewer_A1` the detector of the problem. Keep `ExemplarPack_EP3`, `OpenIssueSet_O2`, `EpisodeNotes_3` and `CounterexampleCard_2` as its named source context.

In EP3 compare PS4’s reports for the same physical configuration. Before counting a miss, obtain the physical rule and readings left open in §5.2 and establish that R2 could pull. `CounterexampleCard_2` records different reports with physical conditions held fixed. O2 asks, “With the opportunity fixed, does changing PS4’s configuration change detection?” To attribute a difference, check what else could have varied and justify the comparison.

This question is the first useful result. If further question construction is needed, the team can select the already admitted `ContrastiveQuestioningMethod_Q2`; `ContrastiveQuestioning_Q2` is a separate MethodDescription with `ContrastiveQuestioningMethod_Q2` as its exact EntityOfConcern and substantive claims about how to perform that Method. An explanatory prompt follows B.5.2.0 when its conditions hold. Choosing the inquiry, scheduling it and actually performing it remain separate claims. No invitation occurrence or compulsory `OptionSet` precedes the question.

**Repair B — closure-advance line**

**Draft:** “The draft is ready for formalization.”

Recover the proposed clarification: `AuthorCollective_C1` would express `DraftHypothesis_H7` using `TypedInvariantSet_V1` within `ClaimScope_G1`. `ReviewPanel_R4` points to `AmbiguityMemo_8` and `ReviewCommentSet_5` as grounds for that move.

Return the question: “Which unresolved claims in H7 can V1 express under G1, and which ambiguities would remain?” Try a step the claim is meant to support. Use the one that prompted the comment if known. Try expressing each reading still allowed by H7 in V1. Read each back under G1 and compare the choices left to the reader (A.6.3.RT.OE.LR §4.4.1). If the receiving rule establishes readiness, state its qualified result and the proposed action. The named memo and comments alone establish neither readiness, Formality F, acceptance nor performed formalization. A sufficient question can remain open without becoming a generic invitation record.

