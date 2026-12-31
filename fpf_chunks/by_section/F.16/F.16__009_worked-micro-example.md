---
chunk_kind: "child"
pattern_id: "F.16"
pattern_title: "Worked-Example Template (Cross-Domain)"
section_id: "F.16:8"
section_title: "Worked micro-example"
source_path: "FPF-Spec.md"
output_path: "by_section/F.16/F.16__009_worked-micro-example.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "F.16 — Worked-Example Template (Cross-Domain)"
  - "F.16:8 — Worked micro-example"
line_start: 151708
line_end: 151765
dependencies:
  - "A.10"
  - "A.15"
  - "A.2"
  - "A.2.1"
  - "A.3"
  - "A.6.1"
  - "A.6.RCD"
  - "B.1.5"
  - "B.3"
  - "C.16.P"
  - "C.3"
  - "E.10.D1"
  - "E.13"
  - "F.0.1"
  - "F.1"
  - "F.10"
  - "F.12"
  - "F.15"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.4"
  - "F.6"
  - "F.7"
  - "F.9"
keywords:
  - "case values"
  - "direct relations"
  - "evidence"
  - "general method"
  - "joint conclusion"
  - "scope"
  - "working situation"
---

### F.16:8 - Worked micro-example

#### F.16:8.0 - A complete constructed availability case

**Question and gain.** To teach how a promise determines what to observe, compare a promise about a whole period with one about each of its parts. First ask when different histories count as equally good under the rule. If only total available time matters, rearranging outages within the period leaves the verdict unchanged. If every day is judged separately, the distribution among days can decide the outcome. In this service example the period is June. What can the evaluator establish from a single monthly total? Give the June rule below and the total of 40 minutes unavailable out of 43,200 fully observed minutes. Ask for the conclusion and its grounds before showing when the outages occurred. Then use the complete trace to check the answer.

**Inputs and direct rules.** This is a constructed case, not a report of observed service performance. Take as independently admitted inputs the service-delivery Work `Delivery-June` and evaluation Work `Evaluation-July-1`, with their performers' A.13 cores and A.15.1 admissions already established.

The exact A.2.3 promise clause `Availability-June` concerns the delivery Work's outcome. Its acceptance specification uses all 43,200 minutes in the 30-day June window, no exclusions, and the rule `availability = availableMinutes / 43200`; `Met` means at least 0.999 and `NotMet` means less. These two values are the declared result scale.

**Observation and basis.** The supplied C.16 observation `Availability-Trace-June` directly concerns the promised available/unavailable characteristic of `Delivery-June`. Under its stipulated complete-coverage measurement basis, exactly the first 40 minutes are unavailable and the remaining 43,160 minutes are available.

The observation's subject, characteristic, window, unit and complete coverage are premises of this case; an alarm log without that measurement basis could not replace it. No distinct indicator relation or F.9 correspondence is needed.

**Application and result.** The evaluator’s Work `Evaluation-July-1` enacts the declared evaluation Method through the A.6.1 application `Availability-Application-June` with `availableMinutes=43160`, `totalMinutes=43200` and `threshold=0.999`. The application calculates `43160/43200 = 0.999074074...`, compares it with `0.999`, and returns `Met` on the declared acceptance scale.

If a separately recovered F.10 rule maps `Met` to `ClauseStatus=Satisfied` for this clause and window, that status can be reported; the application result alone is already the worked conclusion.

**Evidence and bounded use.** The descriptive A.10 account cites the exact observation-subject/measurement basis, promise-outcome fit, evaluation application and result-binding facts. Those independently established premises supply the evidence demanded by this acceptance rule, so `pass` is limited to explaining this June result. There is no separately named assurance claim, future-availability conclusion or permission claim.

**Replay and boundary.** The available and unavailable minutes sum to 43,200. The 40 unavailable minutes are within the allowance of 43.2 minutes (at most 43 whole minutes), and the computed ratio exceeds 0.999. With 50 unavailable minutes the same rule would return `NotMet`.

**Variation for teaching how to handle missing observations.** The monthly rule allows 43.2 minutes of downtime. Start with 40 confirmed unavailable minutes. If two more minutes are unclassified and all others are known to be available, at most 42 minutes were lost. The threshold was met. With 44 confirmed unavailable minutes, the result is already `NotMet`.

With 40 confirmed minutes lost and four unobserved, the rest available, both verdicts may fit. What evidence could settle it? At most 3.2 more minutes can be lost. Establishing 0.8 minutes of availability in the gap would suffice for `Met`, one minute if measured in whole minutes.

**Change only the acceptance rule.** Suppose it counts every unobserved minute as downtime. The calculation now counts 44 minutes and returns `NotMet`. The total time the service was actually unavailable is still uncertain. If the provider also promised to deliver a complete trace, check delivery of that trace separately. For the author, varying the rule while keeping the observations fixed lets the reader see which conclusion came from the agreement.

**Which histories bring out a missing distinction?** For a daily promise of 99.9%, each 1,440-minute day allows 1.44 minutes lost. Find a total too large for one day but small enough to spread over all thirty. In whole minutes each day can lose one. Forty already force a daily failure. Any total from two to thirty permits both verdicts. Pick thirty. Losing them on one day fails the daily test, one a day passes. Both meet the monthly rule. For continuous durations even forty minutes can fit if distributed evenly. Each day would lose 1⅓ minutes, within the 1.44-minute limit. Thus total loss can leave the daily verdict open. A sufficient bound on the worst day can settle it. To let readers choose what to retain, give them the promise and original records before showing this comparison or asking about the distribution by day.

#### F.16:8.1 - Applying the canvas to a multi-source availability case

The following is an application sketch. Supply the named source passages, exact relations, observations and result before claiming it is a completed worked example.

**Title and situation.** *Which records tell us whether users could connect?* The service team has an approved runbook and a month of equipment alarms and task logs. The report concerns the availability promised in the customer's agreement. Identify which records describe access to the service and which describe only the equipment.

**Worked claim.** An equipment alarm can coincide with continued service through a second channel. Find out which failures interrupt access, what the log would record during each of them and what it would record during normal service. Use that relation to decide which periods you can classify and whether the remaining uncertainty could affect the June verdict.

**Actual subjects and routes.** The agreed promise content and its promise-use, delivery, and fulfilment relations use A.2.3; the service-delivery Work and separate evaluation Work use A.15.1; the exact observations, availability characteristic, scale, and values use C.16; A.6.1 identifies the evaluation application and result binding; F.12 supplies the evaluation shape; A.10 describes the independently established evidence relations and qualifies the bounded reliance; and B.3 applies only when an actual named assurance claim is current.

To recognize the runbook as a MethodDescription under A.3.2, identify its one admitted Method as its exact subject and a substantive claim about that Method as a way of doing. Identify the edition where the claim or its replay depends on it. If the question is which runbook staff used, seek evidence of that use (F.11).

**Source basis.** Cite the applicable agreement and its availability clause, the log definitions, and the observation procedure. Where a party has adopted an ITIL definition or an IEC convention, give the relevant edition and passage and show how it applies here. Identify which adoption or agreement gives it effect.

**Relations and limits.** State which observations concern which Work. First ask whether the observation and its measurement model directly concern the promised availability characteristic. If they do, use C.16 and A.10 and add no proxy.

If alarms indicate a distinct characteristic, recover the rule relating the two, its covered modes and blind spots (C.16.P). With no rule, report A.6.RCD `missing-governor` for that inference. What can the direct observations still settle?

If the case uses an indicator, apply E.13 only when that indicator is optimized or drives a target, incentive, gate, release argument, reputation signal, repair, or decision. Use F.9 when the claim depends on whether the local meanings of *alarm state* and *unavailable service* correspond.

**Result.** The evaluating System applies the declared availability rule to June's in-scope observations. That evaluation Work enacts the evaluation Method. The A.6.1 application binds those inputs and returns a result on the declared acceptance scale.

Map the result to `ClauseStatus=Satisfied` or `ClauseStatus=Violated` only through the exact F.10 rule. When the available evidence permits both threshold outcomes, state what remains open. Report `EvidenceStatus=Inconclusive` or `ClauseStatus=Pending` only when the corresponding F.10 rule supports that status. Preserve any result the local acceptance scale prescribes.

Create a verdict episteme only if another use needs it. State whether the promise was met, was not met, or cannot yet be judged from the evidence. The approved runbook establishes none of these results or statuses.

**Checks.** Actual subjects; grounds for each decisive relation, including any governing pattern; direct-measurement-before-proxy; evaluation Work, application and result binding; declared result scale; separate EvidenceStatus and ClauseStatus; matching window and population; the indicator’s limit when one is used; and no row-created fact.

