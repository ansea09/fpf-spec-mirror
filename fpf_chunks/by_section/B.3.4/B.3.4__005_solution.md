---
chunk_kind: "child"
pattern_id: "B.3.4"
pattern_title: "Can Earlier Evidence Still Support This Use? — Evidence Decay and Epistemic Debt"
section_id: "B.3.4:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.4/B.3.4__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.3.4 — Can Earlier Evidence Still Support This Use? — Evidence Decay and Epistemic Debt"
  - "B.3.4:4 — Solution"
line_start: 51740
line_end: 51809
dependencies:
  - "A.10"
  - "B.3"
  - "C.11"
  - "C.19.2"
  - "C.27.TA"
  - "G.11"
keywords:
---

### B.3.4:4 - Solution

*Who still needs this finding, and for what? What could make it cease to apply? What other grounds might still suffice? How would we notice the change while we can still act? What is due even if the finding stands?*

Qualify currentness at the claim and receiving use. Trace changes to the conclusions or grounds they can affect. Carry out reviews that remain due even where the conclusion stands.

#### B.3.4:4.1 - Locate the condition that can change reliance

Identify the claim the recipient wants to rely on. Which assumptions or observations supported it? What could have changed while the report stayed the same? Check the configuration, operating range, measurement qualification or other dependency that could affect the answer for this use.

Use time-based review when a deterioration model or review policy warrants it. Use event-, dependency- or condition-based reconsideration when those define applicability. A newly discovered failure mode may reopen a result before a review date. A calendar reminder may instead find that the result remains applicable without a new experiment.

**When could the old result cease to help?** Start with a decision that could become unsound. Hold the assessed component fixed and vary its use in the assembly. Trace the first premise that could fail to what would reveal the change. A proposed use can already exceed the assessed range. Return that fact [while planning](https://fpf.tools/C.41.OF:4.1). For a change during use, work back from when a response could still take effect. Who could distinguish the change in time? Follow [detection through to its effect](https://fpf.tools/C.43:4.5). If a change could come and go unnoticed, consider a record made when it occurs or a restriction that remains effective throughout the gap. A dated observation can still settle a question confined to that date.

Distinguish three judgements. Does the evidence apply? Does it suffice for this claim? May the recipient act on it now? Establish separately which review rule applies, when a further check falls due and what the recipient can do pending that check (§4.4, examples in §10).

#### B.3.4:4.2 - State what each date bounds

Use `valid_until: ISO-8601-date | null` when the claim or rule has a calendar boundary to convey. Name what the date bounds. A review date tells the reviewer when to reconsider the result. A rule may also suspend use if the review is overdue. A qualification, a permission or access to a resource may end on its own date. Where dates differ, attach each to what it governs.

An absent or `null` value supplies no date from this field. Look for other limits in the evidence or terms of use, including events that would bring the permission or qualification to an end. No separate explanation is needed merely because that field is empty.

For a retrospective question, locate the change and the time it was discovered separately. A later inspection may show that the condition had already changed by a given date while leaving its first change time open. It can settle a question about the earlier state if that bound suffices. To establish what supported a decision at the time, identify the information then available and, where actual reliance is claimed, what the decision maker used.

**How long can we rely on the claim?** Take one use with a fixed interpretation. Suppose we know all the alternative arguments that could establish it. For each, find when each required premise holds and when the inference applies. Intersect those periods to find when the whole argument works. Take the union across sufficient arguments. At every time in that union at least one whole argument works. Outside it none supplies all the required grounds. If new evidence can defeat an inference, first establish over which times it survives that evidence.

For a finite list of intervals, check each endpoint separately and each stretch between successive endpoints, including the limits of the intended use. Within an open stretch membership cannot change. Does the union cover every time support is required? If relying on the claim from now on, look for the first gap. Support may resume later. A requirement to name one argument valid throughout needs a single argument covering the entire period. If a change of basis requires action, establish who can recognize the need and make the change in time (§4.1, example in §10). For finitely many fixed handover occasions and known conditions, list the arguments you could use up to the first handover. At each handover keep each possible next argument for which some retained predecessor covers the work up to the handover, the change is allowed and the new argument covers its required period. Include continuing with the same argument where allowed. For each surviving argument remember a qualifying predecessor so you can reconstruct one sequence. This finds every reachable argument at that handover when the current argument and occasion determine the future options. If earlier choices matter too, keep their effects with the argument. If later information is still to come, check the choices under A.22.CGUS §4.1.

**When must we start the review?** [Work back from the limit of continuous support](https://fpf.tools/C.27.RTA:4.4.1) by the time required to obtain, interpret and act on the next observation. If the response takes effect just as the earlier support ends, which one covers that instant? When the limit and the time to respond vary together, check them on each possible course of events. An early limit from one course and a long delay from another may never coincide. Until the reviewer can distinguish courses, test a common start against the promised coverage. If even an immediate check could return too late, reconsider the response or restrict the use now. A later observation may still [settle what happened between reviews](https://fpf.tools/C.27:3.5). An average rate of change over the whole period can hide an earlier crossing.

For a review period set by rule or agreement, establish which cases it covers and when review falls due. To propose a different interval, compare the resulting protection with the work another check would displace. Apply the current terms until an authorized change takes effect.

#### B.3.4:4.3 - Treat epistemic debt as an optional planning indicator

A team may call its outstanding evidence-review or maintenance obligations **epistemic debt (ED)**. If it needs a number, define the counted entities, dependency treatment, scale and applicable unit, policy purpose, and meaning of any action threshold. An `epistemic_debt_budget` is then a planning-policy limit, not a universal allowance of harm.

For a backlog, count distinct obligations under the terms that created them. Several uses of the same evidence can carry different obligations. To plan the work, group obligations that one examination can discharge together. Check its scope, timing, qualification and permitted reuse against each obligation. Who is qualified and authorised to make each examination? Allocate the work to those who can do it in the available windows. Count each shared performance once. [Check that the assignments fit together](https://fpf.tools/B.1.6:5). If they conflict, first look for a qualifying earlier result or another feasible grouping. A changed due date helps once the authorized change takes effect.

Elapsed days may enter a justified priority rule or deterioration model. There is no default decay rate, sum or level downgrade. A backlog count gives no failure probability. Even with every review complete, the evidence may still be insufficient.

#### B.3.4:4.4 - Choose the feasible response to the change

Establish what the evidence supports and what the applicable rule allows. A decision to keep using a result and a decision to schedule a review can both be warranted. Check what each would accomplish.

| Response | When useful | Result for the receiving use |
| --- | --- | --- |
| Continue on applicable support | Existing evidence suffices for the intended use and the applicable terms permit it. | Retain the qualified result. Continued use alone calls for no new experiment, waiver or certificate explaining why no update was made. |
| Narrow or restrict the use | Support remains sufficient for a smaller envelope or less demanding claim. | State the usable boundary and which conclusions or actions the evidence no longer supports. |
| Refresh or inspect | A check can settle a question that matters to the conclusion or decision, or a rule or undertaking calls for that check. | For discretionary work, compare the attainable benefit with cost, delay and displaced work. For a check already due, establish how to complete it in time or which authorized alternative applies. Assess the result when available. |
| Suspend reliance or deprecate the affected result | The necessary support is absent or defeated and no permitted continuation carries the requested use. | Remove or qualify that reliance and communicate the affected reach. A status downgrade does not accept the underlying harm. |
| Apply an exception | The rule directly permits the exception in this case, or a valid grant covers this party, use and period (A.2.8.PER). | Apply the terms of that exception. When a separate grant is needed, establish that it was issued and is in effect. Until then, follow the existing rule. |

Use C.11 and C.19.2 for the value of more evidence. A commission to design a review policy can end with a justified account of what change to detect, how to notice it and how to respond in time. For an agreement, establish who promised to inspect what and when. Compare the inspection performed with those terms. If a record is missing, when could you still secure an opportunity to inspect again in time? If permitted, secure that option while investigating. Evidence of the earlier inspection can save a repeat. A repeat may still leave the earlier event in doubt. If a deadline cannot be met, identify the outstanding duty and available responses (§10).

Close a settled question about present use. Keep independent review commitments. Give later recipients the limits relevant to their use. Issue a `DeprecationNotice` only for an actual deprecation.

#### B.3.4:4.5 - Follow affected dependencies and preserve expiry

Trace a changed premise to the conclusions that use it. Check their subjects, conditions and dates. An alternative argument can survive the loss of one premise. A shared premise can undermine several judgements. For joint use check compatibility even when each result still holds separately. Retain unaffected branches. When several conditions can change together, [apply the changes together at each affected inference](https://fpf.tools/A.10.1:4.4). If an argument survives, identify what it establishes and over which times (§4.2). For a promise covering several possible changes, [check what the recipient will know](https://fpf.tools/B.3:4.8).

**Will the successor have to run the test again?** Separate the observation, the rule for interpreting it and the right to rely on it. If the rule changed, what performances fit the record? If at least one fits and all give the same revised verdict, the record can settle it now (A.6.0 §4.10.1). For a changed method, establish whether the answer carries over on that input (B.3.5 §4.1). A qualification that has since lapsed may cover the original measurement. Check whether the intended use requires qualification at measurement, at decision or both.

If access will end, can an authorized participant secure the needed records and rights before the supplier leaves? For a new trial, who can specify the input, when will the result reach the chooser, and can the old support expire first (B.1.2 §4.3, B.1.4 §2.1)? If the original configuration is no longer available, work back from the claim to the settings and connections the test must cover. Check whether another configuration reproduces them or supports a bound that settles the question. If the terms require testing the original configuration itself, use §4.4 for that obligation. When the choice of configuration depends on what each participant can distinguish, price access and that information together (C.40 §4.11.3).

Distinguish a review due, a defeated premise and a restricted use. Assess adverse findings now. Establish what a displayed status records before using it to decide any of these questions (B.3 §4.6).

#### B.3.4:4.6 - Worked cases: the same age, different decisions

[Can different assessments cover successive periods, or must one cover the entire use? Which reviews remain due even if support continues?](#b3410---archetypal-grounding) The crossing in §10 shows what turns on the rule for changing assessments during use.

