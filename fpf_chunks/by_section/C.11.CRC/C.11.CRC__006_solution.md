---
chunk_kind: "child"
pattern_id: "C.11.CRC"
pattern_title: "Configuration-Relative Contribution Comparison"
section_id: "C.11.CRC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11.CRC/C.11.CRC__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.11.CRC — Configuration-Relative Contribution Comparison"
  - "C.11.CRC:4 — Solution"
line_start: 65365
line_end: 65443
dependencies:
  - "A.1.CSD"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.43"
keywords:
  - "candidate configuration S1"
  - "constraints"
  - "current configuration S0"
  - "finite change"
  - "interactions"
  - "marginal contribution"
  - "option effects"
  - "result and resource vectors"
  - "transition"
  - "uncertainty"
---

### C.11.CRC:4 - Solution

*What would happen if we carried on as planned? What would change, for whom and by when? What could we achieve with what we already have? What must be ready together? What else would need those means? Which options would open or close? What could change our conclusion?*

Construct a finite counterfactual comparison sufficient for the choice or construction in question.

1. **Name the receiving question.** State who needs the comparison, the choice or construction it informs, when the result must be available, and which consequence could change that work. For a local `C.11` choice, identify its deciding System, `DecisionSubject` and current `OptionSet` or option-set question. For ongoing control, policy design or development, identify the continuation, rule, direction or means being compared and its receiving Method; a local option set need not already exist.
2. **Establish the baseline.** Identify the actual or currently relied-on configuration `S0`. Describe how it would operate without the proposed change over the comparison period, including changes already expected. What the parties would do can fall short of what they could do. For a proposed purchase, [compare the offer with the best attainable result without it](https://fpf.tools/C.11.CRC:4.2) or establish bounds. To value capacity alone, vary only that limit and find what is achievable on each side. If no plan meets the obligations with the old means, compare ways to meet them. Set the system boundary, identify the affected Systems, who holds or benefits from what, and what is held fixed. To find whom the comparison might miss, follow each changed use of a resource or service to others who rely on it. Follow the effects to the places and times they could reach. Who else could experience them there? If those consequences could affect the answer, use A.1.CSD §4.1 and bring back consequences applicable to this configuration, change, period and evidence window. Give the grounds for using a historical, empty or ideal baseline if the question calls for one.
3. **Name the finite change.** State the addition, replacement, removal, intervention, or probe `Δ`, the proposed candidate configuration `S1`, admissibility conditions, implementation capability, planned transition work, reversibility, and excluded variants. If feasibility still depends on a missing fact, keep the affected comparison conditional.
4. **Fix the horizon and scenarios.** Compare both configurations over the same interval under the same external scenarios. Preserve differences in timing or later conditions caused by the proposed change. Where the evidence covers different intervals, explain how it supports that comparison or leave the affected consequence unresolved.
5. **Declare result coordinates.** For each affected party, examine what they rely on and what could make the change worthwhile or unacceptable. Follow each effect from step 2 into the work it could help or disrupt. Check what the parties agreed and where a limit applies. Ask the parties or their representatives where their judgement is needed. Identify what you cannot yet establish. State the result vector and which limits or promises must be met separately even when the overall score improves. Include affected-System consequences and distributional differences when they matter to the comparison.
6. **Declare resource coordinates.** For the action, transition, information acquisition, and computation, name the attention, capital, time, material, energy, and other resources consumed or expected to be consumed in this field case. State required authority separately as an admissibility condition. Keep costs of evaluating and realizing the change distinct.
7. **Find the interactions.** For a proposed gain, trace each contribution it needs to the time and place of use. What else would need the same means? Include what the baseline would have delivered with them. Where the gain requires releasing several constraints, work back from the target through **each** of them (§4.2). Reconstruct the joint result before adding gains. If removing either of two contributions would destroy the same result, counting that loss once for each would charge it twice. Can another contribution replace this one? When would a larger flow first cause a wait or make a new constraint bind? Follow shared inputs back to a failure that could disable several alternatives together.
8. **Recover option effects.** Which later choices does the change open, preserve, delay, close or make irreversible? If a test consumes the means of acting on its findings, [compare the responses still available with each report](https://fpf.tools/C.11:4.2.2). Establish any realized benefit separately. What could we prepare before knowing which report will arrive? When a later response requires an earlier commitment, [compare the whole plans available at that earlier choice](https://fpf.tools/C.11:4.2.2). Include the appraisal itself if it changes the work. If a test can lead to a further test, include what you could still learn and do after each result. A first test can earn its cost by changing which test to make next (§5.1).
9. **Qualify evidence and uncertainty.** Identify source claims, currentness, uncertainty, sensitivity, conclusions that survive all supported combinations of changes, transfer limits, rival explanations and any required `A.10` reliance dispositions. For a gain attributed to one participant, establish which contributions others supplied and which of those the participant could still use under the proposed conditions (§5.2). For an early report, when could a response still take effect in time? Work back to what the recipient could know when they must act. [What might asking first change](https://fpf.tools/C.11.DUA:4.2.2)? Could either procedure miss the occasion altogether? Seek evidence of opportunities including those that produced no report. Follow how the report changes preparations, actions and later observations in each course. If action can prevent the predicted event, its subsequent absence alone settles neither forecast accuracy nor the effect of the warning ([C.28.CM §4.6.1](https://fpf.tools/C.28.CM:4.6.1) on surviving evidence, [§4.7](https://fpf.tools/C.28.CM:4.7) on whether this outcome depended on the warning).
10. **Write the comparison claim.** State what `S1` contributes relative to `S0` only under the declared coordinates, horizon, scenarios, constraints, interactions, and evidence. Use dominated, non-dominated, beneficial, harmful, or indeterminate wording only when the stated relation supports it; do not force one scalar winner.
11. **Route mathematical near-misses.** Apply the distinction in `C.11.CRC:4.2`; the finite comparison may consume a derivative, sensitivity, shadow price, variational, or inference result without becoming identical to it.
12. **Return to the receiving work.** Supply the comparison to the named question from step 1. Use `C.11` when a local chooser and options are ready: it combines the claim with preferences, belief state, outcome model, probe worth and other premises to obtain a `ChoiceResult`. Use `C.43` when the consequence must first be connected to conditional future action, realization or revision; a subject design or development Method can consume the comparison directly. Identify changes that could alter the comparison or undermine its grounds. State the range already covered. Claim a smallest change only under a specified ordering with a minimum attained. Crossing a strict threshold need have no least step.

#### C.11.CRC:4.1 - Lightweight comparison form

`ConfigurationRelativeContributionComparison@Context` is a form name for one comparison episteme. It is not a root U-kind, universal delta value, selector result, or decision.

```text
receivingQuestionRef:
currentConfigurationRef: S0
candidateFiniteChangeRef: Δ
candidateConfigurationRef: S1
systemBoundaryAndAffectedSystems:
horizonAndScenarios:
resultCoordinateRefs:
protectedCoordinateRefs:
resourceCoordinateRefs:
constraintsAndInteractions:
transitionAndImplementationBasis:
futureOptionEffects:
evidenceAndUncertaintyRefs:
comparisonClaim:
unsupportedOverreads:
reopenCondition:
nextGoverningPattern: named receiving Method; C.11 when the result supplies its local choice
```

An ordinary comparison sentence or existing calculation can carry this result when the material premises are recoverable. Omit a field when it cannot change the comparison and that omission is apparent from the bounded case. The current configuration and receiving question remain necessary.

#### C.11.CRC:4.2 - Mathematical and model-routing distinction

| Expression encountered | Question | Required boundary |
| --- | --- | --- |
| Finite difference or counterfactual configuration comparison | What changes between realizable `S0` and `S1` over the declared horizon? | Default here for indivisible, non-smooth, thresholded, path-dependent, or strongly interacting changes. Do not infer additivity. |
| Derivative or gradient | What is the local rate of change with respect to a coordinate under smoothness and small-change assumptions? | It approximates the finite contribution only when the validity region and remainder are adequate for `Δ`. |
| Sensitivity | How does a result vary with a parameter, assumption, input, model, or scenario? | It supplies robustness or assurance information; it need not describe a realizable configuration change. |
| Shadow price or dual variable | How does the best attainable value respond to a specified change of a constraint? | Establish the direction, units and sensitivity conditions for the formulated problem. At a kink an optimal multiplier may supply a bound. For the value of a finite change, derive the response over that interval, solve the changed problem or use bounds sufficient for the decision. |
| Functional variation / calculus of variations | How does a functional change when the varied object is a function, path, trajectory, field, control, or shape in a declared admissible variation space? | Name the functional, admissible variations, constraints, boundary conditions, the claim being made about variation, stationarity or an extremum, and the sufficiency or validation grounds that claim requires. An Euler–Lagrange equation is not a generic contribution claim or proof that a physical System optimizes. |
| Variational inference | Which member of an approximation family best approximates a target probability distribution under a declared divergence or bound? | The result is an approximate distribution and uncertainty account, not an extremal physical trajectory, capability acquisition, or general marginal value. |
| Evolutionary variation | How are retained variants generated and selected in an evolutionary or cultural process? | The shared word *variation* does not identify the mathematical object or Method above; route to `C.18`, `C.36`, or the field practice. |

**When several limits bind.** Suppose the result to maximize must satisfy each of several upper bounds in the same units. If an old best result attains several of them, leaving any one of those bounds unchanged precludes an increase. To reach a proposed higher target, subtract each available limit from the target wherever the target exceeds it. This gives necessary increases, including in bounds that did not limit the old result. Now construct a single feasible way of reaching the target under the changed conditions. If it attains the least remaining upper bound, it is optimal. Where several ways of doing the work face different constraints, derive the increases needed to reach the target separately for each ([MA.10 §4.2.1](https://fpf.tools/MA.10:4.2.1)). A limit on one way need not bound the others.

**How much does extra capacity add?** Use a measure of output for which differences have meaning. Keep the period, external conditions and obligations fixed. First check which plans can still meet them. If none works with the old means, [find what would make the work possible](https://fpf.tools/MA.10:4.2.1). Treating an impossible plan as a plan with zero output would invent a comparison. Suppose the best attainable output with the old means is `B` and a proposed plan with extra capacity would deliver `D`. If the current plan still qualifies and would deliver `A`, then

`D − A = (B − A) + (D − B)`.

Which plan would give us `B`? If we can adopt it, [include that alternative](https://fpf.tools/PSDA.5:4.5) with its costs and commitments. If the current plan still qualifies, we can gain `B − A` by replanning alone. In either case compare the proposal with the best plan using the old means. The difference `D − B` can be negative even when the proposal improves on current output. Compare the two capacities at their best only if `D` too is the best attainable output. If the old plans have no best member or finding one is costly, bound their outputs. If the upper bound falls below `D`, the proposal beats every plan with the old means on output. Check costs and other protected results separately.

**How far can we count on a rate per unit?** Suppose the best use of the old means delivers `B`. For every increase `x` under consideration, suppose we can show that no plan can deliver more than `B + p x`. For production that adds across activities, find how much each available activity produces and how much of each resource it uses per run. Try assigning nonnegative weights to the resources so that the weighted consumption covers the output for every method. Multiply each comparison by the nonnegative number of runs planned for that activity and add. Output cannot exceed weighted resource use. If use also adds across activities, it cannot cost more in these weights than the weighted sum of the resource limits. If the old plan reaches it and just one limit rises by `x`, the weight on that limit gives `p`. If the old plan falls short of the bound, include the gap in the upper bound on the gain. For a dual bound with the same change to the right side of a resource limit, minimize the negative of output. With strong duality and an attained dual optimum, relaxing a constraint by `x` lowers the bound on that minimum by its optimal multiplier times `x` (§11). Reversing the sign gives the upper bound on output. Use matching units and the same objective and other constraints. If several optimal multipliers are available, each gives a bound. For the proposed change use the tightest you can establish (§5.3). A local estimate alone gives us no such guarantee. To claim the full gain `p x`, find one feasible plan that reaches the bound.

Work back from that target. If every plan still needs another stage with a fixed limit of `L` units of output, we need `B + p x ≤ L`. For `p > 0` this allows at most `(L − B) / p` extra units at that rate. Check every limit. To find the limit directly, make `x` a choice in the plan. How far can we increase it while respecting the limits, fulfilling the obligations for the period and delivering `B + p x`? Check whether we can attain the limiting size itself. If we can mix two feasible plans in any proportion and obtain the same weighted averages of their capacities and outputs, reaching the bound at both ends proves it throughout the interval. The weighted average of the two bounds is the bound for the mixed plan. For indivisible changes check the available sizes. A bound can exclude a promised gain at one of those sizes even when the rate alone cannot tell us what we will gain. A plan that falls short settles only what **that plan** can do.

**Would the whole purchase pay?** For each available quantity [establish what we can obtain, pay for and use](https://fpf.tools/ECO.1:4.2). Compare net returns in the same units over the same period. Sometimes we can decide without solving either planning problem in full. A feasible plan without buying sets a target. Bound what we could earn with the purchase before charging for it. Subtract the full price once. If even that upper bound cannot beat the target, this purchase cannot give a strict gain. Conversely, a feasible plan with the purchase establishes a strict gain if its net return beats an upper bound on all plans without buying. If neither test settles the choice, try a better plan or a tighter bound (§5.3).

When the candidate is a whole trajectory, field, function, control or shape, check which variations of the parts are possible together. Use `C.29` when the mapping to that mathematical object, its preservation, loss or transfer limits remain at issue. An adequate domain formulation can be used directly. Specialist practice governs derivation, discretization, solver choice, optimality and sufficiency checks, and validation. For a probability model, fitting an approximation by varying a distribution answers a different question. If using that approximation would save time, compare the time saved with the consequences of any changed decisions. Which uncertainties can affect what the recipient will do?

#### C.11.CRC:4.3 - Recognition and assurance split

**Recognition.** A user can recognize a conforming comparison when `S0`, finite `Δ`, `S1`, boundary, horizon, result and resource coordinates, interactions, uncertainty, and receiving question are visible.

**Assurance.** Trust in the numbers and relations remains separate. Field evidence must support the baseline and candidate behavior; implementation capability and the basis for planned transition work must be credible; causal claims use `C.28`; source reliance uses `A.10`; for an assurance claim, use `B.3` with the named target claim and assurance use; authority and permission use their direct patterns. This pattern creates none of those results.

