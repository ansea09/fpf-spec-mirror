---
chunk_kind: "child"
pattern_id: "E.13"
pattern_title: "Pragmatic Utility and Proxy-to-Value Alignment"
section_id: "E.13:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.13/E.13__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.13 — Pragmatic Utility and Proxy-to-Value Alignment"
  - "E.13:4 — Solution"
line_start: 132466
line_end: 132576
dependencies:
  - "A.10"
  - "A.21"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "E.12"
  - "E.14"
  - "E.19"
  - "E.2"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.8"
  - "E.9.DA"
keywords:
  - "Campbell"
  - "Goodhart"
  - "minimally viable value slice"
  - "pragmatic utility"
  - "proxy-to-value alignment"
  - "surrogation"
---

### E.13:4 - Solution

Use `ProxyToValueAlignment` to recover the intended value, the proxy's current use, the value at risk, and the justified repair or stop. A short answer or local repair is enough when it settles the case.

When later review, reuse, or reliance needs a note, use the fields below that change the conclusion.

```text
ProxyToValueAlignment:
  ObjectOfConcern:
  IntendedValueOrObjective:
  ProxyOrVisibleMeasure:
  ProxyKind:
  CurrentProxyUse: <orientation | measure | target | incentive | gate | release argument | decision driver | reputation signal | repair target>
  AffectedDecisionOrWork:
  ProtectedQualities:
  WhatImproved:
  WhatGotWorse:
  MinimallyViableValueSlice:
  AdmissibleUseNow:
  BlockedOverread:
  RepairOrStop:
  ReopenCondition:
```

Record only the fields needed for the current conclusion, repair, stop, or later reliance. Use them to explain the relationship between the proxy and the intended value.

#### E.13:4.1 - Name the Value Before the Proxy

Name the intended value, objective, or practical payoff in terms of the work it is supposed to improve. If you have only a score, look for a rule or decision that uses it. Trace what would change at another score. Look for the intended gain and who depends on it in the original request, the rule or the work the change would affect. Compare any proposed purpose with the available evidence of the original aim and with that work (§4.3). Which obligations and consequences can you already establish? Seek the views of those involved where their aims or judgements matter and respect their right to take part. If only the proxy can still be named, report that the project has a measure. Its connection to the intended value has yet to be shown.

If a project uses a state-of-the-art claim to choose a method, what was compared? A method can lead on a benchmark while requiring help the team cannot obtain. It can also belong on the [current front](https://fpf.tools/E.8:11) with other methods and still make a trade-off the user would decline. Recover what each intended user needs and the means each would have in time. Keep any comparison that still bears on their choice.

#### E.13:4.2 - Type the Proxy Use

A proxy can be harmless as an orientation cue and dangerous as a target. State how the proxy is being used.

| Proxy use | Admissible use | Danger |
| --- | --- | --- |
| Orientation cue | Helps decide where to look next. | Mistaken for evidence of value. |
| Measure | Reports one declared characteristic under `C.16`. | Treated as the whole objective. |
| Decision driver | Informs a choice under the applicable decision rule. | The proxy displaces the intended objective or protected qualities in the choice. |
| Target | Work is optimized to move the proxy. | Goodhart pressure. |
| Incentive | The reward for a person, a team or a deployed agent follows the proxy. | Behavioral distortion and gaming. |
| Gate or release argument | Passage depends on the proxy. | Proxy becomes authority. |
| Reputation or status signal | People, teams, models, or patterns are ranked by the proxy. | Surrogation and status gaming. |
| Repair target | The object is changed to raise a coordinate or score. | Apparatus is added instead of value. |

#### E.13:4.3 - Ask What Got Worse

Whenever a proxy improves under optimization pressure, ask what became worse or more fragile.

**What could the measure miss?** Follow the work from the need it serves to the outcome and then into the figures. Who could be turned away before counting starts? What burden could pass to someone else or show up later? Could the reading be the same with and without that loss? Where could someone tell the difference, using evidence they may obtain? Check whether a person or system authorised to respond could learn of it while a response would still help.

Check at least usability, affordability, safety or harm boundary, maintainability, domain fit, source preservation, decision quality, learning, and neighboring-pattern fit when they are live in the case.

Report whose decisions, protected qualities and interactions the comparison covers. An effect on each part, a dependence between parts and an effect of their organization are different claims. For example, if two shifts need one specialist at the same time, their joint outcome depends on how that time is allocated. A claim about the improvement of one shift can be settled with the other shift's outcome still open.

#### E.13:4.4 - Require a Minimally Viable Value Slice

A minimally viable value slice gives the recipient enough grounds to judge the practical value claimed. For an expected consequence, relate the proposed change to the recipient's work and establish the conditions under which the consequence follows. Give the argument across the conditions claimed. A comparison or an observation can establish a premise or settle a question about the actual work observed. For a claim about actual improvement, examine use and the comparison needed to attribute the change.

Identify the grounds the value slice supplies, whose outcome it concerns and which variations its reasoning covers. A consequence of a binding obligation and an observed change in someone’s work support different claims.

A short account is sufficient when the recipient can recover the connection over the range in question. If a measure concerns a proxy, explain why it bears on the intended value.

A worked illustration can explain how a proposed repair would serve that value; it does not by itself establish an observed gain. Keep any claim about actual improvement within the comparison and evidence that support it.

**Would the change repay the effort?** For the same work and period compare the loss expected under each arrangement, including missed work, delay, new failure modes and the cost of changing and maintaining the arrangement. Keep costs on the side that incurs them. Combine only quantities on a justified common basis. For a finite partition of outcomes, multiply the mean loss in each group of positive probability by that probability and add the products. If the only change besides an extra check is a drop `d` in the probability of an error costing `L`, the expected saving per use is `d × L` less the extra cost per use. Count any initial cost once over the intended volume. Before acting on that saving, check each arrangement against the applicable limits and commitments. Keep only arrangements that respect them while they remain in force (§4.5).

**Could missing observations reverse the decision?** For a fixed population with one binary outcome per member, add the number of unverified outcomes to the verified successes for an upper limit. The verified successes give a lower limit. For a success rate divide by the same positive population size. Compare both limits with the threshold for that count or rate. Check how the rule treats equality. If they suggest different decisions, look for shared records or limits on the totals, match them to the same members and period, and check which assignments of the missing outcomes remain possible together. Only feasible assignments giving opposite answers establish that the evidence leaves the decision open.

When relying on a reduction in loss, what change in the frequency of error would justify the proposed effort? Check whether differences in reporting or selection alone could account for the observed change. A mechanism that could prevent a failure leaves open how often it would do so. To go from an observed group to a later population, as in the question left open at the end of §5, compare which people or cases enter, the conditions of the work and which outcomes are observed. Could the mix alone change the answer? For a mean over a finite partition, weight the group means by the later shares. Justify the mean for each group with positive share in that population. Where a group lacks support, try bounding its contribution. For a causal comparison check the grounds for carrying the effect across settings (C.28 §§4.4, 4.6).

#### E.13:4.5 - Repair by Value Movement

When the proxy has displaced the value, choose one or more of these repairs:

- where the governing rule permits it, change the proxy use from target/gate/incentive to orientation or bounded measure. If a binding requirement must change, propose the amendment under its authority and keep the current requirement in force until that amendment takes effect;
- for each quality at risk, decide when deterioration warrants intervention, what to change and who can act on which evidence.
- trace how someone could raise the measure while letting the intended value fall (§4.3). Try protecting the omitted work directly or changing what is counted, who checks it or how the score affects the work. Check whether the same loss or another can still occur and assess the effect on the intended value.
- split the claim: one measure report, one value claim, one assurance or gate claim if needed;
- narrow the claim to the consequence supported.

After any such repair, resume reliance when the repaired use is justified within the protected limits. Otherwise suspend that use and say what would reopen it.

##### E.13:4.5.1 - Can a rule based on these measures respect every required verdict?

**Who can refuse a poor proposal?** Start from what approval promises and [whose interests set the limits](https://fpf.tools/D.4:2.1). Follow work that deserves approval to the point where an assessor can stop it. What is actually visible there? Which changes should preserve that approval? A higher reading can be worse above a limit. Try to find a proposal that breaks the promise yet looks as good to every assessor. Each may be comparing it with a different success.

**Build a rule from the approvals owed.** For a guarantee include all ways a proposal can reach its assessors with what they would know by decision time. Trace each proposal through the observations, summaries and handovers that supply the checks. Enter one line per proposal and possible joint report, including errors, delays and missing readings as they can occur together. If an assessor can also see an earlier reading, include it in that assessor’s report. Use the same local report wherever that assessor sees the same information. For this finite calculation hold the reports and the path through the checks fixed. Work stops at the first refusal. Include what later checks would see if reached. Each check can use any rule on its own reports consistent with the promised comparisons. There are no quotas.

From the commitments and protected limits, independently of the proposed rule on the readings, derive which lines must pass and which must fail. If the verdict is required for a proposal whatever the report, include every possible line for it. Mark the required passes. Keep the required refusals for the conflict check below. Follow what those approvals commit the assessors to ([closure under joint implications](https://fpf.tools/C.39.SMS:4.4)). Here a case is one line in the review.

* A marked case requires approval of each of its local reports. The same report at the same check always gets the same verdict.
* Starting from each marked local report, mark every report at that check that the comparison rule treats as at least as good and requires to pass. Where improvement concerns the **work**, mark each required successor of a marked case even if all its readings change.
* When all its local reports have marks, mark the case. **Different passes can force those approvals together.**

Repeat these steps until no new marks appear.

Marking a case that must fail proves impossibility. Otherwise approve exactly the marked reports. Every mark is forced and the last rule accounts for every pass this produces. To implement this procedure efficiently, give each rule one conclusion and count its premise occurrences before processing any marks. List each occurrence under its premise. Queue the initial marks and the conclusions of rules with no premises. Add a mark to the queue only once. When processing it, subtract one from the corresponding count for each listed occurrence. Queue the conclusion of any rule whose count reaches zero unless you have already queued it. Each occurrence is processed at most once. With indexed lists this takes time linear in the numbers of possible marks, rules and premise occurrences. Listing them all may be unaffordable. One forced chain can expose a conflict. If *some* proposal must be guaranteed to pass, choose one and mark all its possible lines before propagating. One complete consistent branch suffices for possibility. To prove impossibility exclude every allowed branch.

**When only local improvements apply**, take fixed comparisons on each measure that include equality and are transitive. The following three results use this restriction.

**One decision on ordered measures.** Even on continuous scales, pass exactly those reports at least as good on every measure as **one and the same** required pass report. Every rule must include them, and transitivity keeps them closed under improvement. This is the [dominance principle in decision analysis](https://www.cs.put.poznan.pl/jstefanowski/pub/dominance.pdf) applied to the required verdicts. If a required refusal looks that good, no weights respecting those directions will help. Even without a conflict, [a single weighted sum can fail](https://fpf.tools/Library.Reference:1.1.10).

**Who needs which measures?** Compare each forbidden joint report with each compulsory one. List the measures where the former falls short or is incomparable. One check can separate the verdicts exactly when it retains a measure from each list. For separate checks on subsets of the same measures, each forbidden report needs **one check** seeing a measure from **every** list for that report. Only then is its local report unmarked there. Another check may stop another report. With equality alone this yields [selection by distinguishable inputs](https://fpf.tools/C.40:4.2.1). If choices affect which reports can occur, [derive the lists again](https://fpf.tools/B.5.RR:4.3.1).

**How much freedom can two checks retain?** Pair their local reports. Cross out forbidden combinations and every pair that could improve into one, including by equality. Even an unattainable pair can thus bar approving its two reports separately. Start with all required rows and columns. A crossed intersection rules them out. Otherwise keep all columns clear across the required rows. Then keep all rows clear across those columns ([C.32.LCA §4.4](https://fpf.tools/C.32.LCA:4.4)). Expanding each list against only the original other list could admit a forbidden pair. Both lists respect improvement. If an improved report could turn a clear pair into a crossed one, the original pair could also improve into a forbidden one and would already be crossed. Every excluded column conflicts with a required row and every excluded row with a retained column. Neither list can grow while keeping the other. Expanding rows before columns can yield a different pair of lists. To maximize the number of approvals you may have to compare alternatives. For a possible additional pass add one attainable pair to any required pairs. For a guaranteed pass add all rows and columns the chosen proposal can produce. Check every intersection in the resulting lists before extending them.

**When improvement of the work also binds**, a new approval can force a different report through. Close again under **all** the implications after adding a proposed pass or changing what a check sees. Reject an extension that forces a forbidden case. Compare alternative extensions where the choice is open.

