---
chunk_kind: "child"
pattern_id: "B.2.5"
pattern_title: "Supervisor-Subholon Feedback Relation"
section_id: "B.2.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.5/B.2.5__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.2.5 — Supervisor-Subholon Feedback Relation"
  - "B.2.5:4 — Solution"
line_start: 51233
line_end: 51321
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15.1"
  - "A.2.1"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.3.4"
  - "A.6.M"
  - "A.6.RCD"
  - "B.1"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30.LCA"
  - "E.10"
  - "F.19"
  - "G.6"
keywords:
---

### B.2.5:4 - Solution

For a claim about actual supervision, identify who or what was observed and who or what received the coupled influence. A controller may use a joint condition to act on a whole. A local observation may instead govern an action on one part. For a claim that holds separately for several holons, state it for the required members and interval. One account applying throughout that scope can support all the pairs. State the result in a C.2.1 episteme using A.6.RCD's compound-claim branch. A further use may call for a separately reidentifiable occurrence under :4.1.

**Can supervision already be at work during planning?** Trace what the supervisor learned from a participant’s proposal. It can disclose an intention, a request or an existing commitment. Identify what was reported and what was only predicted. Follow the forecast into the choice of what to approve, change or hold open. Which influence reached that same participant? A revised limit can govern the participant’s commitments before execution starts.

The forecast can lead the planner to revise the proposal without anything yet reaching the participant. Conversely, a new instruction can reach the participant on a fixed schedule independently of the report. To establish supervision during planning, connect both directions by the rule below. To establish performance later, recover what the participant actually did. Use [C.41.OF §4.1](https://fpf.tools/C.41.OF:4.1) to place the reports where they can affect the work.

For a nonempty set H and each h in H, recover three propositions under their domain definitions:

1. **Observation:** which state of h is observed or reported to the controller, through which obtaining observation, report, publication or source relation.
2. **Return:** which influence from the controller reaches h, under the applicable command, constraint, objective, mode or Work predicate. Check that the return predicate can hold of that kind of holon. For an episteme, identify what the intervention governed and check the episteme’s identity under C.2.1. A constraint on its users, a change to its carrier and a revision yielding a different episteme each need their own account (§5.2).
3. **Coupling:** which rule applies to this observation and return, and which facts establish that this return depends on that observation under the rule.

The compound claim is true exactly when all three propositions hold for every member of H under common applicability: the named use, participants, scope and temporal qualification. This is logical conjunction of those propositions, not a combination of probability scores or assurance results.

Recover each definition and its applicable edition when the claim relies on it. A local use needs no separately published conjunction rule.

An optional note can retain the needed details:

```text
SupervisorSubholonFeedbackClaim@Context:  // claim-bearing episteme, not U.Relation
  supervisingActingSystemRef: U.EntityRef resolving to one admitted U.System
  supervisedHolonRefs: FinSet(U.HolonRef)  // nonempty
  useAndTemporalQualification:
  pairClaims:  // one for every supervised holon
    supervisedHolonRef:
    observationClaimAndBaseRelationRefs:
    returnedInfluenceClaimAndBaseRelationRefs:
    applicableCouplingRuleAndEdition:
    couplingFacts:
  supervisorSystemRoleKindRef?:
  supervisorSystemRoleAssignmentRef?:
  evidenceRefs?:
  strongerClaimPatternRefs?:
```

Observation and influence references keep their kinds; a report episteme, a signal occurrence and a source-use relation are not interchangeable occupants of one relation position.

Evidence supports the assertion under A.10; its adequacy and the obtaining of the base facts remain separate questions. A local system-role kind and assignment are added only when they independently obtain and affect this use.

#### B.2.5:4.1 - Establish and qualify the conjunction

Trace the observation into the choice made under the applicable rule and the resulting influence to its recipient. An observation can enter the choice even when another reading in the same range would yield the same action. A matching schedule and a copy of the observation show no such use by themselves. A record that identifies the actual input, executed rule and delivered result can settle the question directly. For one-way reporting, retain the established observation.

**Did a refusal change the next attempt?** Recover what the supervisor learned about the previous attempt, which restriction it returned or lifted and where that intervention took effect. To explain the next proposal, compare it with what the generator would have offered under the previous rule in the same conditions. Use a retained rule and inputs or a justified reconstruction. A fresh run can show what happens now while leaving the cause of the earlier choice open. If its inputs also changed, follow that change back to its source (B.1.5.EW:4.3). A command received after that choice may still matter to the next one. An unchanged proposal may conceal a change in which alternatives the generator can offer. Use C.43:4.1.1 for the control explanation and C.28 to attribute an effect.

A confirmed failure of a condition required by the claim, such as a return to a named supervised holon, rules out that claim for the stated interval. When the answer depends on an unspecified coupling rule, identify the missing rule. If a required fact is undecided, first ask whether the exchanges could all have taken place together under the rule. Match the observations and returns to their possible recipients, allowing only the sharing and timing the arrangement permits. If at least one history fits the evidence and every such history has a break somewhere, uninterrupted feedback is ruled out. To locate the break, or if the verdict still depends on the missing fact, identify what information would settle that further question. Check the rule’s requirement for a nonempty supervised set before an affirmative assertion. For a claim covering every required occasion, a single established break settles the negative answer even if the evidence for another occasion is missing. To infer a break from a missing record, establish that the exchange would have left a trace still available to you.

Keep the base occurrences and their extent and continuity rules. A communication break can make an interval-qualified feedback assertion fail without ending a supervisor assignment. Reconnection requires current observation, return and coupling facts.

Apply a changed policy to the affected interval; adding a holon extends the asserted set only after its pair is supported. A common rule and evidence covering every required member may supply those grounds together. To establish feedback on a particular part, show how the observation represents a relevant state of that part and how the coupled return reached it. For a question about receipt alone, confirmed delivery to every member can establish that one member received the message even when its state was never observed. When information concerns an earlier state, identify the continuing recipient under its own identity rule. If the action reached only a successor, preserve what you know about the transfer. It cannot establish a return to the original participant.

Reopen the dedicated relation-kind alternative only when a receiving use needs to identify a feedback occurrence independently across changes. That alternative must supply its obtaining, extent and continuity rules, including interruptions, under A.6.RCD and A.6.REL. A useful compound description can stop here.

#### B.2.5:4.2 - Part-Whole Boundary

Supervision and parthood are different relations. The supervising System can act from outside the supervised holon. Use `A.1` for holon recognition, `A.14` for parthood and `B.1` or `C.13` for construction.

#### B.2.5:4.3 - Acting-System Boundary

The supervising participant is an admitted acting system. When local classification matters, A.2 supplies the supervisor system-role kind and A.2.1 supplies the obtaining assignment. Distinguish that system from an episteme it uses, such as a policy or report. A Method can structure the work. Use `A.12` for the acting side, `A.3.4` for transformation and `A.15.1` for Work.

#### B.2.5:4.4 - What the Control View Shows and How to Design Both Directions of Feedback

When feedback is drawn as planner, controller, observer, plant and supervisor structure, B.2.5 states the compound claim and `C.30.LCA` governs the control-structure view. The view can cite both the assertion and the independently obtaining base relations. Its arrows alone establish neither their obtaining nor the coupling.

**Design both directions together.** Start with the time by which the response must take effect. Work back through delivery and action to a decision that can still secure the result. If the effect must precede the limit, allow for that strict deadline even when there is no last possible decision (C.43.CT §4.5). Which commitments could close that opportunity while the work is still being planned? [Work back through the delays](https://fpf.tools/C.43:4.5.1) from that point, then follow what each participant could know and do in time.

Group the situations by what the supervisor can tell when a response is due. Include a missing or late report wherever possible and use the other evidence then available. What would have to change in each situation to secure the result? Work back from that change to what the supervisor can adjust or ask someone else to do. Trace the effect of each proposed response. Can those who must act bring about that change in time with the means and authority they have? For a promised proportion or chance of success, test one policy against that promise across the cases it covers, including any guarantees to individuals ([B.1.2 §4.3](https://fpf.tools/B.1.2:4.3)). For a guarantee in every case, retain only responses that secure the result throughout the group. A bound on their effects can settle this without enumerating situations. For a guarantee in every case, one situation with no successful response even when identified rules out the arrangement. For a proportion or probability, bound success by the share or probability of the remaining situations after excluding all such failures from possible successes. If that bound falls short, change the means, timing or authority, or revise the promise.

If every case requires success and each admits a response but the group has none in common, take a response that works in one case. Compare it with a case in the group where that response fails. Follow the same response in both cases. Where the effects first differ, compare what reaches each participant and what they can do with it. If the effects match, check what counts as success in each case. Look for a sign of that difference in the work and for someone who could report it. If it cannot be observed in time, try another sign, another response or a change to the arrangement. Allow for reporting time and check which failures each possible report would exclude. Try the resulting distinctions on every group the revised report can leave open. A decision about the whole may need only a total. Directing a particular member may require knowing which contribution is missing. Use [C.32.LCA §4.4](https://fpf.tools/C.32.LCA:4.4) when evidence or decisions are divided, and C.40:4.2.4 when several findings could trigger the same revision to a selection rule.

Check that one policy can supply suitable responses across the groups, including any preparation or authority they must share. For repeated choices include the effect of the response on subsequent reports ([C.43 §4.3](https://fpf.tools/C.43:4.3)). Specify the participants, observation, return and coupling for the required uses. This conditional result can complete a design commission. An assertion about an actual interval still uses :4.1.

#### B.2.5:4.5 - Neighboring Claim Boundary

B.2.5 does not certify stability, safety, assurance, evidence sufficiency, causal validity, gate passage, rate adequacy, or mathematical adequacy.

Use:

- `A.3.3` for reusable dynamics or state-evolution claims;
- `C.27` for temporal and rate adequacy;
- `C.28` for causal-use claims;
- `A.10` and `G.6` for evidence and provenance;
- `B.3` for assurance;
- `A.20` for its internal-constraint test in a transformation-flow structure and `A.21` for gate decisions;
- `C.29` for a remaining mathematical representation, correspondence, transfer or reliance question.

