---
chunk_kind: "child"
pattern_id: "A.15.1"
pattern_title: "U.Work: Dated Performed Work Occurrence"
section_id: "A.15.1:12"
section_title: "Existing work-log repair applications"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.1/A.15.1__014_existing-work-log-repair-applications.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.15.1 — U.Work: Dated Performed Work Occurrence"
  - "A.15.1:12 — Existing work-log repair applications"
line_start: 35071
line_end: 35082
dependencies:
  - "A.1"
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.4"
  - "A.15.5"
  - "A.15.PROD"
  - "A.2"
  - "A.2.1"
  - "A.2.6"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.1"
  - "B.1.4"
  - "B.1.6"
  - "B.3"
  - "C.2.1"
  - "C.27.TA"
  - "C.32.P2S"
  - "E.10"
  - "E.10.ROLE"
  - "E.17"
  - "F.6"
  - "U.Method"
  - "U.MethodDescription"
  - "U.WorkPlan"
keywords:
  - "A.13-qualified actual performer U.System"
  - "F.6 only after admission for precise assignment-bound attribution"
  - "conditional agency profile"
  - "containing System"
  - "enacted Method"
  - "exact performance history"
  - "independent U.Work admission"
  - "optional direct bindings and resource use"
  - "separate result or consequence"
  - "temporal extent"
  - "world-side dated occurrence"
---

### A.15.1:12 - Existing work-log repair applications

1. **Recover the performances.** For a claim about an individual Work occurrence, apply §§4.0–4.1 to that candidate action (A.1:4.2). Establish the actual performers, enacted Method, extent and containment from facts about the performance. Compare histories across entries (§5.4). [Check which performances could have escaped the records](https://fpf.tools/A.6:4.1.1). If only the number is needed, a coverage rule established for the actual performances may suffice without identifying each one. One way is to count the same report–performance pairs from both sides. If each of `n` reports covers `p` distinct performances in scope and each performance in scope appears in `q > 0` of those reports, both counts equal `n × p`, so there are `n × p / q` performances. To revisit a particular performance, trace the reports to its history (§5.4).
2. **What did each order require?** Identify the result or performance owed under each order. [Fit the proposed matches together](https://fpf.tools/A.15.2:4.5) before counting fulfilled orders. For example, two clients may each accept the result of one inspection (§4.6, A.6.C:4.1). If the orders require separate inspections, find both performances. For a claim of performance under an assignment, establish the F.6 attribution separately for each pairing.
3. **Resolve ambiguous boundaries.** When several segmentations remain defensible, recover the applicable `workContinuityPolicyRef` and its criterion for this use, reference scheme, scope and window (§4.2 item 8, §§5.4–5.5). Leave the grouping open if the criterion or its applicability is missing.
4. **What kind of part?** Keep a time interval or aspect with its subject or C.27.TA. Test each proposed Work part for admission in its own right. Then apply the §4.1a tests for a proper temporal sub-occurrence (`TemporalPartOf_work`), an event-bounded episode (`EpisodeOf_work`) or a performed constituent (`OperationalPartOf_work`). Recover Method factors separately.
5. **Is the part needed?** Use §5.1 for current and later uses. A relation, evidence or telemetry slice may suffice.
6. **Time.** Report the B.1.4 result, combining rule, coverage and overlap in the KPI (§9.1).
7. **Resources.** Establish each performed use (§4.2 item 7). In the B.1.6 account give the result, attribution, combining rule and any allocation, overlap or deduplication conditions used. An existing ledger can suffice (§9.2).
8. **Plans and descriptions.** Keep calendars and planned fillings with the `U.WorkPlan`, defaults with the MethodDescription and any exact description reference with the claim that needs it (§4.2 item 3).
9. **Actual values.** For an operation’s argument or result, recover the exact binding in the identified A.6.1 application. For other participants and parameters, recover the declared predicate, participant order and actual values. For a missing rule, return the corresponding `missing-governor` result (§4.2 items 5–7). Follow each claimed consequence through §4.6.

