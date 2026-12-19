---
chunk_kind: "child"
pattern_id: "C.19.2"
pattern_title: "Use-Bounded Apparatus Application"
section_id: "C.19.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19.2/C.19.2__007_archetypal-grounding.md"
commit_sha: "4d7650afcd350a22dce87d42393b9429ebf96001"
heading_path:
  - "C.19.2 — Use-Bounded Apparatus Application"
  - "C.19.2:5 — Archetypal Grounding"
line_start: 66999
line_end: 67021
dependencies:
  - "A.15.1"
  - "A.15.2"
  - "A.7.1"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.22.1"
  - "C.31.ASAP"
  - "C.39"
  - "C.40"
  - "E.23"
keywords:
  - "configuration or adaptation work"
  - "declared result and guarantee"
  - "one selected apparatus"
  - "reuse horizon"
  - "setup cost"
  - "use-bounded apparatus application"
---

### C.19.2:5 - Archetypal Grounding

**Example of deciding when repeated use repays setup.** A fleet operator expects 400 maintenance handoffs in a year. At each handoff the receiving team must be able to tell which decision concerns which occurrence of maintenance, including repeated work on the same asset. It needs an audited record (an episteme) with agreed safety and interoperability guarantees. Two Methods meet those conditions, one based on an ontology and one using local records. Both have descriptions the team can use. A proposed spreadsheet macro merges occurrences that share the asset identifier. It fails the identity check before costs enter the comparison.

For this planning example, both eligible Methods satisfy the same guarantee and other constraints. The team can spend up to 40 hours on setup and chooses the Method with the lowest total expected effort over the handoffs. The estimates include learning, review and integration. The ontology-backed Method takes 40 person-hours initially and 6 minutes per handoff. The lighter local Method takes 2 hours initially and 14 minutes per handoff.

| Horizon | Ontology-backed Method | Lighter Method |
| --- | --- | --- |
| 400 handoffs | 40 + 400 × 6/60 = 80 hours | 2 + 400 × 14/60 = 95 hours 20 minutes |
| 100 handoffs | 40 + 100 × 6/60 = 50 hours | 2 + 100 × 14/60 = 25 hours 20 minutes |

The extra 38 setup hours cost 2,280 minutes. At 8 minutes saved per handoff, both Methods take the same total effort at 285 handoffs. For 400 handoffs the team selects the ontology-backed Method (`choose now` under C.11), saving an estimated 15 hours 20 minutes. For 100 handoffs it would select the lighter Method.

**What can the team reuse from this calculation?** Suppose the planner revises the annual forecast to between 320 and 360 handoffs before either setup starts. If the same guarantees and effort estimates hold, even 320 handoffs repay the setup. The earlier calculation still settles which Method saves effort. For staffing, recompute the workload. The ontology-backed Method would take 72 to 76 hours including setup, down from 80. Now consider a forecast that spans counts both below and above 285. Each Method saves effort for part of that range. Find out whether a better forecast could change the choice enough to justify obtaining it (C.11.DUA). When the same team later considers switching after setup, compare the effort still ahead (C.42 §5.1).

**What work does the cost estimate cover?** In this example a maintenance-information System performs the configuration and application Work. A maintenance-decision System separately performs the decision Work using the selected Method. For each claim about dated Work, assume the performing System has been identified under A.13 and the Work independently admitted under A.15.1. Include the staff time for both kinds of work in each estimate, counting any shared work once. The cost comparison needs no assignment details. For a later question about who acted in a particular assignment, use F.6 with that A.13 assignment.

In the example’s account of the result under A.6.1, the team identifies `MaintenanceDecisionApplication-1` as an application of `DecideMaintenance` declared by `MaintenanceDecisionMechanism-E1`. The application returns `AuditedMaintenanceDecision-1` under `DecisionResult`. Establishing which Work produced a particular record would take evidence of that production. To check the savings forecast, compare the setup and effort per comparable audited handoff with the estimates and verify the promised guarantees. Revisit the choice if the evidence changes the comparison.

**Example of using one method for a local naming decision.** A team already distinguishes the agent that submitted a record from the agent that approved it. A column headed “owner” is used only to look up the submitter. The team verifies that the column identifies the submitting agent, including when another agent approved the record. The team labels the column “submitted by” in that view. This reversible change uses the existing distinction without opening a choice among methods. If another team later needs the approver too, check whether the records identify that agent independently. A new label can expose an existing distinction. Collecting a missing observation is a different job.

**Example of when to stop configuring.** If the method, state kinds and actions are clear and the gap is a missing observation, return to measurement and evidence work. Determine whether the observation can still be obtained and what can be concluded without it.

