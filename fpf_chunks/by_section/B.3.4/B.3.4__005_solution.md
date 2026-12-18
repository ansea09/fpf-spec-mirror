---
chunk_kind: "child"
pattern_id: "B.3.4"
pattern_title: "Can Earlier Evidence Still Support This Use? — Evidence Decay and Epistemic Debt"
section_id: "B.3.4:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.4/B.3.4__005_solution.md"
commit_sha: "61422ebbcebd40e5d5b9b37b3e800fb8c12d4802"
heading_path:
  - "B.3.4 — Can Earlier Evidence Still Support This Use? — Evidence Decay and Epistemic Debt"
  - "B.3.4:4 — Solution"
line_start: 47869
line_end: 47940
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

Qualify currentness at the claim and receiving use. Reconsider only the dependency reach for which a changed premise or an applicable review rule can alter the conclusion.

#### B.3.4:4.1 - Locate the condition that can change reliance

Identify the claim the recipient wants to rely on. Which assumptions or observations supported it? What could have changed while the report stayed the same? Check the configuration, operating range, measurement qualification or other dependency that could affect the answer for this use.

Use time-based review when a deterioration model or review policy warrants it. Use event-, dependency- or condition-based reconsideration when those define applicability. A newly discovered failure mode may reopen a result before a review date. A calendar reminder may instead find that the result remains applicable without a new experiment.

To design reconsideration, work back from the decision that could become unsound. Keep a component and its inspection result fixed and change the way the assembly uses it. If the earlier conclusion can now fail, identify an observable change in the assembly, its use or the support on which the argument relies. Choose who can detect it, how soon it must be detected and what the recipient can do by that time. When a condition can change between inspections, use a warranted bound on that change, a timely event signal or a suitably restricted use. A dated observation of the whole can settle a decision confined to its state on that date.

Distinguish three judgements. Does the evidence apply? Does it suffice for this claim? May the recipient act on it now? For example, an earlier assessment may still establish the relevant property while a rule makes further use conditional on a new inspection. Check whether the rule applies to the proposed use and when the inspection falls due.

#### B.3.4:4.2 - State what each date bounds

Use `valid_until: ISO-8601-date | null` when the claim or rule has a calendar boundary to convey. Name what the date bounds. A review date tells the reviewer when to reconsider the result. A rule may also suspend use if the review is overdue. A qualification, a permission or access to a resource may end on its own date. Where dates differ, attach each to what it governs.

An absent or `null` value supplies no date from this field. Look for other limits in the evidence or terms of use, including events that would bring the permission or qualification to an end. No separate explanation is needed merely because that field is empty.

For a retrospective question, locate the change and the time it was discovered separately. A later inspection may show that the condition had already changed by a given date while leaving its first change time open. It can settle a question about the earlier state if that bound suffices. To establish what supported a decision at the time, identify the information then available and, where actual reliance is claimed, what the decision maker used.

For a review period set by a rule or agreement, establish which cases it covers and when the review falls due. To propose a different interval, identify the changes the reviewer could miss between checks, how long a response would take and what work another check would displace. Apply the current terms until any authorized change takes effect.

#### B.3.4:4.3 - Treat epistemic debt as an optional planning indicator

A team may call its outstanding evidence-review or maintenance obligations **epistemic debt (ED)**. If it needs a number, define the counted entities, dependency treatment, scale and applicable unit, policy purpose, and meaning of any action threshold. An `epistemic_debt_budget` is then a planning-policy limit, not a universal allowance of harm.

For example, a team may count overdue review obligations to plan assessor capacity. Ten duplicate paths to one obligation do not create ten obligations. Separate obligations consuming the same source may require different judgements for different uses. For a staffing decision, find out which inspections remain, when they are due and who can perform them. A single inspection may serve both uses when it covers both questions and both sets of terms accept that inspection. Distinct mandatory inspections sharing an assessor can compete for the same time even when each fits on its own. A count suffices when the question asks only how many obligations are overdue.

Elapsed days can contribute to a justified priority rule or deterioration model. B.3.4 supplies no default rate, sum or automatic level downgrade. A planning count is not a probability of failure, and zero overdue reviews does not establish an adequate assurance case.

#### B.3.4:4.4 - Choose the feasible response to the change

Establish what the evidence supports and what the applicable rule allows. A decision to keep using a result and a decision to schedule a review can both be warranted. Check what each would accomplish.

| Response | When useful | Result for the receiving use |
| --- | --- | --- |
| Continue on applicable support | Existing evidence suffices for the intended use and the applicable terms permit it. | Retain the qualified result. Continued use alone calls for no new experiment, waiver or certificate explaining why no update was made. |
| Narrow or restrict the use | Support remains sufficient for a smaller envelope or less demanding claim. | State the usable boundary and the limitation that changes the recipient's action. |
| Refresh or inspect | A check can settle a question that matters to the decision, or a rule or undertaking calls for that check. | For discretionary work, compare the attainable benefit with cost, delay and displaced work. For a check already due, establish how to complete it in time or which authorized alternative applies. Assess the result when available. |
| Suspend reliance or deprecate the affected result | The necessary support is absent or defeated and no permitted continuation carries the requested use. | Remove or qualify that reliance and communicate the affected reach. A status downgrade does not accept the underlying harm. |
| Apply an exception | The rule directly permits the exception in this case, or a valid grant covers this party, use and period (A.2.8.PER). | Apply the terms of that exception. When a separate grant is needed, establish that it was issued and is in effect. Until then, follow the existing rule. |

C.11 and C.19.2 help decide whether to seek more evidence. A commission to design a review policy can end with a justified account of what change to detect, how to notice it and how to respond in time. For an inspection agreement, identify who promised to inspect what and when. Compare the inspection actually performed with those terms. If no record is at hand, find out whether the inspection took place before ordering a repeat. When an inspection is still due and cannot be completed in time, identify what remains outstanding and what the participants can still do under the rule.

Close the question about the present use when the grounds settle it. Keep any independent review commitment in the work it governs. Supply a later recipient with the limitation or reason they need to avoid relying on the result outside its scope. Issue a `DeprecationNotice` only for an actual deprecation.

#### B.3.4:4.5 - Follow affected dependencies and preserve expiry

Trace a changed premise to the conclusions whose argument uses it. Identify the subject, operating conditions and time each such conclusion covers. A lost premise can defeat one argument while another sufficient argument remains available. A shared premise can undermine several apparently independent judgements. Where the recipient needs them together, reconsider their fit for the same use, including a possible loss of compatibility while each separate result still holds. Reuse the branches whose grounds remain adequate.

Keep physical and institutional conditions intact. Expired calibration qualification, an unavailable configuration, ended resource support or an elapsed rights window can block the corresponding use even when the old report remains an accurate record of an earlier state. A justified deterioration model can make elapsed time material; cite that model rather than inferring universal decay.

A dashboard should distinguish a review due, a defeated premise and a restricted use. Its colour reports the declared indicator or disposition; that report alone does not establish the underlying claim. A failing test is a potentially relevant adverse result to assess now, not merely another overdue date.

#### B.3.4:4.6 - Worked cases: the same age, different decisions

**Example of changing the use of an assessment.** An earlier bridge assessment supports a stated range of loads under a specified inspection regime. For the proposed crossing, the load falls in that range, the bridge still meets the assumptions of the assessment and the inspections are current. The team can use the assessment for this question.

In the paired case, proposed traffic exceeds the assessed envelope. The earlier report alone leaves support for that traffic open. Check for another applicable assessment or a sufficient bound. If none decides the question, restrict the supported use or commission an assessment for the proposed load. Evidence that a proposed load is unsafe can settle a refusal.

**Example of deciding who can change the inspection plan.** The only available team can inspect a suspected load-bearing defect or repeat a check whose findings remain applicable. Which harm might each inspection prevent? What would delay cost, and which inspections do the current rules call for? If the repeat is discretionary, adds no useful evidence and serves no other purpose, keep the team available to investigate the suspected defect.

Suppose the schedule lists both inspections in the same window and the team has time for one. Check whether the rule accepts a recent inspection in place of the repeat. If it does, establish whether the earlier inspection qualifies. If both checks remain due, can one inspection cover both within the available time and satisfy both sets of terms? If one inspection suffices, schedule it. If two are necessary, the team lacks time for both. Where the assignment or duty includes seeking a deferral, take the conflict to the authority empowered to grant it. Rely on a later date once the deferral takes effect. Restrict use wherever the necessary support or permission is missing.

A commission to set the review policy starts a step earlier. Identify which changes in load, structural condition or inspection access could affect each promised use. A change reported after a crossing may help reconstruct that crossing. A policy intended to prevent an unsupported crossing needs an effective response before entry. An existing load limit enforced at entry may already handle excess traffic. If the response depends on an operator, establish that the warning can reach the operator in time for a feasible action. A change in structural condition can require a different signal.

**Example of tracing a change through dependencies.** The verified property of an unchanged library in its qualified configuration remains supported when the relevant assumptions and dependencies still hold. A new vulnerability affecting a dependency used by the security claim reopens that claim even before a review date. An unrelated vulnerability does not. Preserve unaffected functional results and any independently supported restricted service while addressing the security limitation.

A release recipient who would otherwise assume the affected security property needs that limitation in the released result.

