---
chunk_kind: "child"
pattern_id: "C.19.1"
pattern_title: "Bitter‑Lesson Preference (BLP)"
section_id: "C.19.1:2"
section_title: "Policy clauses (normative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19.1/C.19.1__004_policy-clauses-normative.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.19.1 — Bitter‑Lesson Preference (BLP)"
  - "C.19.1:2 — Policy clauses (normative)"
line_start: 70249
line_end: 70317
dependencies:
  - "A.0"
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "B.1.6"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.24"
  - "E.23"
  - "E.3"
  - "E.5"
  - "F.7"
  - "F.9"
  - "G.11"
  - "G.5"
  - "G.8"
  - "G.9"
keywords:
  - "BLP‑waiver"
  - "Scale‑Audit"
  - "alpha and delta tolerances"
  - "general-solution preference"
  - "iso‑scale parity"
  - "scale‑amenability"
  - "slope vector"
---

### C.19.1:2 - Policy clauses (normative)

**BLP-1 — Examine the available basis first. Choose audit depth by claim and risk.**
Every BLP use starts with the scale-claim examination above. A claim ready for comparison needs the bearer kind and direct pattern, a recoverable scale predicate, objective vector, comparison basis, evidence form and named receiving use. If any is absent, identify the missing basis and return `no scale claim yet`: the asserted claim remains unsupported, rather than disappearing. A useful local analogy or policy may be retained as such, but it supplies no empirical conclusion and does not bypass an applicable preference or waiver condition.

When the scale claim is current, choose evidence proportional to the bearer, stakes, feasible observations, and receiving use. A selector-facing superiority claim, durable reusable-bearer policy, safety-material override, or expensive irreversible choice normally justifies a fuller audit. A reversible local probe may need only a small matched comparison. The method shall preserve:

- (a) **Parity and admissibility:** comparable task family or use, safety boundary, budget basis, current editions, and set-returning Pareto comparison unless a declared policy lawfully selects another operation.
- (b) **Bearer-appropriate scale dimensions:** compute, data, model capacity, or freedom of action for computational methods when they vary; for another bearer, state its capacity, resource, reuse, throughput, coordination, or other scale predicate and explain why it provides a comparable scale basis for the two candidates. Start with the claimed gain. Trace what would vary, what each candidate could supply at each setting and how that contribution could change the result. For an episteme distinguish what its content supports from what a system can obtain from it within a resource allowance (§5).
- (c) **Uncertainty appropriate to the evidence:** repeated seeds or bootstrap intervals for repeatable stochastic trials when useful; measurement error, interval estimates, case comparison, or another justified form for other bearers. Do not demand seeds from an organization design or FLOPs from an episteme.
- (d) **Cost, resource, and safety visibility:** report the accounts material to the decision through their direct patterns. Add B.3 only for a named assurance claim and receiving use, including when a material-reliance threshold requires such a claim.
- (e) **Objective honesty:** keep quality, risk, cost, and any policy-promoted coverage or illumination coordinates separate unless their Scale permits the declared operation.
- (f) **Risk-selected design:** choose a design that can answer this claim. Fractional factorial, Latin-hypercube, three-level sweeps, heteroscedasticity treatment, and repeated-seed designs are options for suitable multi-knob experiments, not a universal minimum. Record why the selected design is adequate and what it cannot establish.
- (g) **Claim-matched tests:** test for a knee when the change of slope matters. If the claim concerns regret at a given budget, establish the shortfall against the declared comparator at that budget. A limit on that shortfall need not establish dominance (see C.18 §4.4.4 for changing weights).

**Can more computation improve selection?** Take a finite set of cases worth one point each. In each case the program recommends one proposal from a fixed nonempty list. An independent check tells the evaluator which recommendations would pass. Several can pass, or none. Keep mandatory restrictions in force.

1. **What reached the chooser?** Count the cases with a passing proposal on the list at decision time. Even a chooser who knew the check results could do no better with those lists.
2. **What could the chooser tell?** Group cases by everything the chooser can observe before the deadline, including the list, its order and any previous observations. In each group count how many cases each proposal passes. Add the largest counts across groups. A log can omit facts a different rule could have requested. The limit applies only to choices on the given inputs.
3. **What did the rule achieve?** Compare its score with that second limit. For a proposed revision on the same cases, subtract the number of passes lost from the number gained. The other cases cancel. To bound an uncertain gain, consider the changes in verdict still possible on each case. A proposal chosen both times contributes zero if its verdict stays the same, even if you do not know that verdict. Include what happens when an internal check times out.

Identical inputs force a deterministic rule to make the same choice. A random choice with no further clues can only average the counts in a group, so the same upper bound holds in expectation. You can attain this second limit if you can independently select a permitted maximizer in each group and implement that rule. Shared constraints can lower it. Counting unchecked recommendations as passes gives an upper bound. Fitting the rule to these cases alone gives no assurance on new ones.

If the first limit falls short, find out whether a needed proposal was never generated, discarded or delivered too late (C.40 §4.2). If only the second falls short, look for a group where no one proposal covers all the cases with a passing option. Check the whole group even if every pair has a common answer. What earlier observation would distinguish them in time? Could another proposal pass more cases in that group? If both limits meet the target but the program falls short, check the cost and feasibility of implementing a better rule.

**Which changes could help together?** Keep the cases, lists, pass conditions and earlier information fixed. Split each group by a new report that gives one definite reading per case. With known scores, the second limit rises exactly when some group has **no proposal among the best in every part**. A common winner, including a tie, earns the sum of the separate maxima. Without one, any single choice falls short somewhere and cannot make it up elsewhere.

Now also offer one more proposal throughout a group, keeping the old options, their scores and the available information intact. If it beats the group's best count, it helps by itself. Suppose neither addition alone raises the limit. Together they raise it exactly when the new proposal beats the old best **in at least one part**. Any earlier group winner was best in every part, so keep it elsewhere. If the new proposal never beats it, no part can contribute a gain. If the new list itself reveals something, regroup by what the chooser can now tell. A report can also make a good rule cheaper to compute without raising the limit.

With several possible reports of known probabilities in a case, split its point among them in those proportions. Sum the weights of passing cases for each proposal on each input. Add the maxima for a bound on the expected score. For error-free selection, one choice must pass every case still possible on each input ([C.43 §4.2](https://fpf.tools/C.43:4.2)). To guarantee a specified total, take one implementable rule and bound its score from below over jointly possible reports. A higher expected score can leave that guarantee unchanged.

**Can the check withstand a longer search?** Suppose every proposal is wrong and the search stops at the first acceptance or after n ≥ 1 attempts. With independent checks and the same false acceptance probability p, escaping error requires all n rejections. The risk is `1 − (1 − p)^n`. To keep it at most r, require `p ≤ 1 − (1 − r)^(1/n)`. Shared errors or feedback can invalidate this calculation. More generally, bound the probability of a false acceptance at each attempt under the actual rule, counting unreached attempts as no acceptance. Adding the bounds covers the risk of any such error because every false acceptance is counted. Rates from unrelated trials need their own grounds for transfer.

**Compare whole searches** when the budget can change what gets proposed or learned. Start from the same problems at matched budgets. Let each method choose its own intermediate questions and trials. Include preparation and checking costs. Assess performance on new work with common checks withheld from development. Look for errors the internal and external checks could share. To estimate the share of good proposals among rejections, independently examine a suitable sample of those rejections. When the check improves, reconsider the number of attempts, how you generate proposals and any tasks set aside for lack of a reliable check. §5 illustrates these decisions.

**BLP-2 — Preference rule with alpha and delta tolerances.**
Among admissible options at comparable budgets, evaluate the performance contrast at the points and on the objectives that matter to the receiving choice. State any budget tolerance (`alpha`) with its units and any assurance tolerance (`delta`) with its measure and floors (E.2 §9). Account for uncertainty in the contrast, including dependence when the runs are paired. A scale-based preference over the audited range requires established Pareto dominance there. If the responses are equivalent under the comparison rule, each wins on a different point or objective, or the evidence still admits materially different orderings, report `no scale-based preference` and say which of these conclusions is supported. A separately declared local policy can decide only the cases covered by its terms. Cite the policy and its edition, including the E/E-LOG edition when applicable. For an agentic use, keep the applicable `alpha` and `delta` in the comparison, local-policy or waiver result consumed by the C.24 CallPlan.

**Does the preference survive a different mix of work?** For mean performance on a fixed partition of the work, take the difference between methods within each group and weight it by that group’s share of the new work. Subtracting the two new means gives this sum when the within-group means transfer to the new conditions. If any mix is possible, a weak advantage on that measure for every mix requires and is ensured by a weak advantage in every group. All the weight could fall on a single group. For restricted shares bound the sum over the allowed mixes. If a changed load alters waiting times, training or shared capacity, establish the group results under that load first.
> **BLP‑2.1 — Valid waiver grounds (override transparency).**
>
> Establish which preference is in force and who may authorize a departure. A course the governing policy already permits can be chosen under its terms. Use local exception provisions where they govern this decision and the departure meets the other binding commitments. If it requires changing a commitment, obtain the decision of whoever holds that authority. To claim a waiver under BLP‑2.1 itself, establish at least one of the following grounds:
>
> - **Admissibility override:** guard rails, ethics, or precedence make the general bearer inadmissible (`E.5`, `E.3`).
> - **Scale‑probe overturn:** under **iso‑scale parity** in the declared **ScaleWindow**, the heuristic **sustainedly outperforms** with uncertainty accounted for.
> - **Complementary bias:** the heuristic is an **inductive bias** that **improves** the general method **without blocking scale** (graceful degradation as `S` grows).
>
> For a waiver under BLP‑2.1, record a **BLP-waiver** with rationale, admitted review System, waiver-review responsibility relation or A.6.RCD missing governor, and expiry or review in the DRR. Any system-role kind or assignment needed by the review Work is cited separately.

**BLP-2.2 — Task-family specialization compatibility.**
A bounded specialization that makes no scale-advantage, selector-facing superiority, durable generality, or override claim may be used under its direct pattern with an explicit task family, work target, budget guard rails, and evidence locus. It needs neither a full `Scale-Audit` nor a BLP waiver merely because it is specialized.

If a scale claim becomes current, examine the available evidence first. Choose further probes that could settle a consequential difference within the applicable budget (C.18.1 §§4.4, 11). Perform any audit the applicable profile requires (E.2 §6). Otherwise select a full audit only when the claim, stakes, feasible evidence and receiving use justify it. A specialization produced by a general substrate or described as a complementary bias is not automatically compatible: state the non-blocking scale relation and evidence when that fact is relied on. Low-human-overlap or newly discovered approaches remain admissible under the same bounded-use, parity, safety, cost, and evidence rules; novelty neither proves nor defeats scale amenability.

**BLP-3 — Prescription architecture is a separate question.**
The Bitter Lesson establishes no universal preference for prohibitions over positive instructions and no general right to autonomous sequencing. For tool-call planning, use `C.24` with its budget, stop, replan, and Guard-Rail rules. For another WorkPlan or normative constraint, use the A.15 planning family, `E.3`, `E.5`, and the direct policy or commitment pattern. A project may adopt a minimal-prescription policy only with its own trigger, safety boundary, evidence, and review condition; it is not a consequence of a BLP comparison.

**BLP‑4 — Heuristic‑Debt register (mandatory).**
Within an active BLP use (E.2 §6), record **Heuristic Debt** only when an admitted heuristic functions as reusable solution-family policy, selector-facing preference, durable override of a general scale-amenable alternative, DRR-backed scale waiver, or project-side choice that claims scale advantage or BLP override. Ordinary local bounded tactics that make no reusable-bearer, scale-advantage, selector-facing, or override claim may remain local and bounded without Heuristic Debt publication. `BLP.HeuristicDebtEntry` is a `C.19.1`-local or `G.11`-linked policy and debt entry; it is not a universal `U.*` record kind unless separately admitted under `E.24.UK`, with `F.18` for naming, `C.3` for Kind semantics, and `E.9` for the decision record. For a live debt entry, record scope, admitted review System, debt-review responsibility relation or A.6.RCD missing governor, expiry or review window, and a de-hardening plan; any system-role kind or assignment needed by review Work remains separate. Track the entry in **CalibrationLedger** or **BCT** and cite it in SCR.

**BLP-5 — Adaptation policy is a separate question.**
The Bitter Lesson does not by itself require feedback-driven adaptation or make disabling adaptation a waiver. When adaptation is current, use `C.22.1` for the task-family adaptation claim, `E.23` for repeated object-version improvement, and `C.24` for tool-call planning and replanning, together with the applicable privacy and Guard-Rail patterns. A product policy may require or prohibit adaptation, but that result needs an objective, evidence, a risk boundary, and a review date.

**BLP‑6 — Precedence & safeguards.**
BLP draws on **P‑10**, **P‑11**, **P‑7** and **P‑1**. Apply E.3 to the principles being compared; the combined policy has no single precedence class. It **does not supersede Guard‑Rails (E.5) or precedence rulings (E.3)**. Where a declared **NQD** or **C.19 E‑LOG** policy promotes illumination into dominance, use that lens for the audited window.

**BLP‑7 — Publication discipline.**
When a durable `Scale-Audit` is performed, its artifacts **SHALL** be exported to **G.11** with the used edition pins, uncertainty method, alpha and delta tolerances when current, ComparatorSet, policy reference, and qualification window. A `no scale claim yet` or local bounded-use exit creates no audit package.

