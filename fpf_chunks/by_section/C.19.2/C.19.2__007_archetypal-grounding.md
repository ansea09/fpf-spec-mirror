---
chunk_kind: "child"
pattern_id: "C.19.2"
pattern_title: "Use-Bounded Apparatus Application"
section_id: "C.19.2:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19.2/C.19.2__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.19.2 — Use-Bounded Apparatus Application"
  - "C.19.2:5 — Archetypal Grounding"
line_start: 71351
line_end: 71373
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

**What can the team reuse?** A forecast of 320–360 handoffs still favours the ontology-backed Method, at 72–76 hours for staffing. What if the range crosses 285? For expected effort compare the expected count with 285 (§4.3). The range alone may leave the choice open. For an optional update, seek a better forecast only where its expected benefit warrants the cost (C.11.DUA). After setup compare the effort still ahead (C.42 §5.1).

**What work does the cost estimate cover?** In this example a maintenance-information System performs the configuration and application Work. A maintenance-decision System separately performs the decision Work using the selected Method. For each claim about dated Work, assume the performing System has been identified under A.13 and the Work independently admitted under A.15.1. Include the staff time for both kinds of work in each estimate, counting any shared work once. The cost comparison needs no assignment details. For a later question about who acted in a particular assignment, use F.6 with that A.13 assignment.

To establish what a particular application returned, identify the declared operation and establish independently which application took place. Use A.6.1 to check the binding between that application and the audited decision it returned. To attribute the record’s production, establish the Work (§4.1) and how it created that record (A.15.PROD). To check the savings forecast, compare the setup and effort per comparable audited handoff with the estimates and verify the promised guarantees. Revisit the choice if the evidence changes the comparison.

**Example of using one method for a local naming decision.** A team already distinguishes the agent that submitted a record from the agent that approved it. A column headed “owner” is used only to look up the submitter. The team traces the value written at submission and checks what an approval or later edit does to it. It confirms that the column still identifies the submitter even when another agent approved the record. The team labels the column “submitted by” in that view. This reversible change uses the existing distinction without opening a choice among methods. If another team later needs the approver too, check whether the records identify that agent independently. A new label can expose an existing distinction. Collecting a missing observation is a different job.

**If the approver was never recorded,** look for evidence linking the approval to an agent, such as a witness to the act or an independent trace of the approving service’s decision on this record. If the evidence establishes only that it was approved, the approver’s identity remains open (§4.2).

