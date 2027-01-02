---
chunk_kind: "child"
pattern_id: "A.3.3.CC"
pattern_title: "Construct a Configuration Description under Constraints"
section_id: "A.3.3.CC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.3.CC/A.3.3.CC__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.3.3.CC — Construct a Configuration Description under Constraints"
  - "A.3.3.CC:4 — Solution"
line_start: 14668
line_end: 14749
dependencies:
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5.FM"
  - "B.5.MPC"
  - "C.29.1"
  - "C.29.2"
keywords:
---

### A.3.3.CC:4 - Solution

Construct the description from the working question, then choose a representation in which the needed combinations can be expressed and used. If the calculation becomes inconvenient, reconsider the representation. If a premise changes, revisit the variables and constraints it affects.

#### A.3.3.CC:4.1 - Select the participants and retained differences

State what the reader must find: a fitting arrangement, a compatible assignment, a range of positions or the configurations to which a law will later apply. Start with what you need to place, assign or describe. From the design, observations or rules of use, trace what it connects to, what contains it or what else draws on the same supply. What does setting one value or a combination of values rule out for the others? Retain the differences that can change the answer. If a necessary limit is unknown, identify what to measure or which rule to obtain and keep the result conditional.

Give each variable a meaning and a value range. For a physical position, include the reference frame and unit needed to interpret it. For a relation, identify its participants: a distance needs the two endpoints; a job count needs the buffer. A.17 and A.18 supply the Characteristic and Scale vocabulary when the variables are declared as FPF characteristics.

Separate quantities held fixed in the present model from variables to be found. A link length may be a parameter in a rigid-body model and a changing quantity in an elastic model. The distinction follows the modeled use, so a later revision can change it.

For a required exact answer, ask whether two arrangements described by the same values can require different answers to the current question. If they can, retain the missing distinction. For example, a pair of queue lengths suffices for occupancy but loses the order of differently treated jobs. Retain the order when that calculation needs it. If any one of several actions will do, look for a common action across all arrangements compatible with what the operator will know at the time (§4.3.1).

#### A.3.3.CC:4.2 - Express compatible combinations

Start with the product of the separate value sets. Write the conditions selecting the combinations admitted by the model. In a finite problem this may be a table of allowed tuples. In an algebraic description it may use equalities, inequalities or other predicates.

In A.19 terms, `CS = product_i ValueSet(Scale_i)` is the CharacteristicSpace. A constraint predicate `P` selects a subset `Q = {q in CS : P(q)}` used as the represented configuration set. A point in CS supplies a value for every selected slot; membership in Q additionally satisfies the constraints. The same method can be used in ordinary mathematical notation.

Explain what each condition represents. Fixed distance, conserved stock, nonpenetration and an imposed operating limit can all constrain the calculation, but changing each condition changes a different premise. Keep a condition imposed by the intended use recognizable so that revising a preference does not appear to alter a physical law.

When time or an external parameter changes which combinations are admitted, make that dependence recoverable, for example `Q(t; p)`. A moving wall changes a position constraint even before its interaction law is known.

Place restrictions on rates, operations or transitions with those relations. The car constraint in :5.4 limits instantaneous velocity; it leaves the corresponding configuration variables available. A.3.3 uses both kinds of restriction when constructing allowed continuations.

#### A.3.3.CC:4.3 - Choose a representation that supports the operation

Compare the following forms using the operation the reader needs.

| Form | How to construct and use it | When it becomes inconvenient |
| --- | --- | --- |
| Variables with implicit constraints | Keep the participant values and equations or predicates between them. Test a proposed tuple by substitution. | Finding a satisfying tuple can require solving coupled conditions. |
| Parametrization | Try solving a constraint for one participant’s value using the others. Where there is more than one solution, include the choice among them. Restrict the remaining values so that every reconstructed combination satisfies all the constraints. For a planar rigid link with a fixed endpoint, vary its angle within the permitted range and locate the other end one link length away (§5.1). Use the remaining choices as parameters u to reconstruct q = f(u). Perform the calculation in u and reconstruct the required participant values. | The chosen parameters may cover only part of the admitted set, repeat a configuration or become singular. |
| Explicit finite set | Generate candidate tuples, retain those satisfying the conditions and inspect or compare the resulting set. | The product of value sets can become too large to enumerate. |

For a parametrization, establish the coverage its use needs. If the task claims to represent every admitted configuration, explain how each can be obtained, possibly using several charts or cases. State when two parameter values represent the same configuration. A full turn of an angle repeats an orientation; treating its endpoints as unrelated can break a continuity calculation.

Keep redundant coordinates if they make a connection easier to use, for instance the length constraint when calculating the force in the link (§5.1), or if eliminating them would be difficult. If the equalities near a configuration determine k of the n coordinates uniquely from the others, with those others free to vary nearby, you have n − k local parameters. Check any remaining restrictions. For smooth equations this count applies where the k equations have independent gradients and no further equation constrains the patch. A count alone supplies neither a parametrization nor global coverage.

When replacing one representation with another, identify which participant values the receiving operation needs. Try expressing the result directly in the new coordinates. If several arrangements fit the same description, work out what that use requires across them. Reconstruct individual values when the use requires them. C.29.1 supplies a fuller transfer comparison when the replacement can change an operation or lose information. To recover an exact answer from each group, check that all its members give that answer. To find just one workable action, different lists of options can suffice if they share an action (§4.3.1). To form a quotient by an equivalence relation, put two configurations in the same group exactly when they are equivalent. To carry an operation over to those groups, check that replacing inputs by others in the same respective groups never changes whether the operation is defined or, where defined, which group contains the result. Keep differently labeled endpoints distinct when exchanging them changes the answer.

##### A.3.3.CC:4.3.1 - Which readings would let us act without knowing the whole configuration?

A designer can describe a configuration more precisely than the operator can observe it. Before choosing what to measure, ask what the operator must be able to decide. To find an action that will work, the operator may need only part of what you used to describe the configuration.

**What could the operator actually see?** Start with one configuration. Which combinations of readings could reach the operator together by the time of the choice? For a small explicit table, make one row for each possible combination with that configuration. Each row describes one case. Include a missing reading where a device can fall silent. Before combining separate lists of readings, establish which combinations can actually occur. For example, can two devices fall silent together? Repeat for the other configurations. Record what else the operator will know in each case.

**Test the proposed observations.** Group the rows by the readings you propose to supply and what else the operator will know at the choice. For each case, find which actions would achieve the required result in time. In each group look for an action common to every case. If each group has one, choose one such action per group (C.43 §4.2). This test assumes one choice, freedom to assign a response separately to each group and enough time to carry it out.

**What if the readings vary continuously?** Start with a proposed response rule that the operator can carry out. Could a reachable reading lead it to choose an action that fails in some compatible configuration? A bound on the effect throughout a range of readings can settle that range at once (B.5.MPC:5.1). An actual counterexample defeats this rule. To exclude any response at one reading, rule out every available action there. For the full guarantee, check how the rule covers boundaries and missing signals.

**Why keep several cases for one configuration?** Different readings can put it in different groups. The operator can respond differently to each reading. Joining groups just because they share a possible configuration can hide a working rule. Conversely, treating all the readings possible in one configuration as if they arrived together can credit the operator with information that no single observation supplies.

**Choose what to measure.** Suppose there are finitely many cases, measurements and actions. You must select the measurements in advance. Check that dropping a measurement only hides its result. The other readings, the possible configurations, and the actions and their effects must remain the same. If even one case on its own has no workable action, first look for another way to act or check whether changing the intended outcome would still help and who could agree to the change.

1. Try a selection. If each group has a common action, you have a working rule. Otherwise take a group with no common action. For each action in turn, keep one case in that group where it would fail. A single case may rule out several. Even on this smaller set, no single action works.
2. Which measurements give different readings somewhere among the cases you kept? Every successful selection must include at least one of those measurements. If none differs, even all the measurements together would leave the conflict.
3. For each conflict found so far, include at least one measurement that distinguishes some of its cases. A measurement can serve several conflicts. Regroup the cases and test again. C.39 §4.3.4.2 shows how to use those sets of distinguishing measurements to find a least-cost selection when the costs are known.

**Why this works.** Each case specifies one result for every proposed measurement. If the selected readings were identical throughout the cases you kept, the operator would have to give one response where none works. The designer can reason with the whole row. The operator has to succeed with the selected readings and whatever else is already known. If the choice of measurements changes the situation, or readings describe different times, construct the changes under A.3.3.TR §4.3.2.

#### A.3.3.CC:4.4 - Obtain the configuration result the question needs

Apply the description to the receiving question. If one fitting arrangement is enough, finding a satisfying tuple can finish the search. If the question asks for all arrangements, a range or impossibility, supply the corresponding enumeration, argument or solver result.

For a small finite product, generate a tuple, evaluate the conditions and retain it when they hold. A partial assignment can already be rejected when it violates a constraint whose participating values are known. Otherwise it may still have no satisfying completion: local checks leave the remaining constraints to be solved. For a large search, use a suitable constraint-solving Method; the explicit variables, domains and conditions provide its input.

For equations or inequalities, solve them to the extent needed and substitute the result into the retained relations. If numerical computation is used, interpret its tolerance against the modeled condition. A small residual has a different use from a proof of equality or an established margin from a collision boundary.

A configuration rejected by one condition identifies a premise to inspect. An empty admissible set under the chosen premises is also useful: check the assumed sizes, capacities and connections, then reconsider what the configuration is meant to make possible if that choice is open. Failure of an incomplete search to find a tuple leaves the existence question open.

#### A.3.3.CC:4.5 - Carry the result into use and revise it when needed

Return the participant meanings, chosen variables, constraints and interpretation needed to use the result. Keep the representation as small as the receiving operation allows. The equations beside a design or the meanings attached to solver input may already carry everything needed.

For a later prediction, recover the extra state information and transition rules under A.3.3. A linkage configuration may need velocities; an occupied-buffer configuration may need service or arrival information. An arrangement that fits now gives a starting point for planning, while reaching it from another arrangement needs an allowed-transition account.

When the question or premises change, try the old description under the new conditions. Does it exclude an arrangement now allowed, admit one now ruled out or merge arrangements you must distinguish? Trace the difference to the variables and constraints that produced it (§§4.1–4.3, examples in §§5.1–5.2). B.5.MPC.R coordinates a revision when that change also affects the physical interpretation, calculation or actual execution.

Recognition of the Method's result concerns whether the description expresses the selected configurations and supports the receiving operation. Reliance on its physical accuracy uses the subject premises and whatever calibration or uncertainty account that decision needs. C.11.DUA helps decide whether obtaining further information can change the action enough to justify its cost.

