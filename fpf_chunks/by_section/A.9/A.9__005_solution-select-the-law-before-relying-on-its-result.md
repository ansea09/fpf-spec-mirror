---
chunk_kind: "child"
pattern_id: "A.9"
pattern_title: "Choose and Check an Aggregation Law for the Intended Result"
section_id: "A.9:4"
section_title: "Solution — Select the Law Before Relying on Its Result"
source_path: "FPF-Spec.md"
output_path: "by_section/A.9/A.9__005_solution-select-the-law-before-relying-on-its-result.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.9 — Choose and Check an Aggregation Law for the Intended Result"
  - "A.9:4 — Solution — Select the Law Before Relying on Its Result"
line_start: 32007
line_end: 32048
dependencies:
  - "A.19.CN"
  - "A.19.ULSAM"
  - "B.1"
  - "B.2"
  - "C.29"
keywords:
  - "aggregation law"
  - "bounds"
  - "cross-scale consistency"
  - "dependency model"
  - "intended result"
  - "ordered composition"
  - "singleton identity"
---

### A.9:4 - Solution — Select the Law Before Relying on Its Result

1. **Name the intended result and operands.** State the recipient’s question about the combination, which inputs contribute and any proposed operation. Does the decision require an exact value, a threshold judgement or a particular calculation as a deliverable? For reliability, specify which combinations of component outcomes count as success for the whole. One rule requires all components to succeed. Another requires at least one. For a composed Method or function, retain the intended order and participant meanings.
2. **Recover the subject model and conditions.** Trace what each input contributes and where two contributions might share a source or affect one another. For a success report, trace the signal back to the events that can trigger it. Try losing one input and then several together where the conditions permit. A shared power supply can disable both probes even if the probes never affect each other. Check for such dependencies, overlaps, interactions, grouping and numerical conventions where they change the result. For quantities, also recover the Characteristic, Scale and any applicable units. Recover measurement conditions when measured values are used. Use C.29 when the representation or its correspondence to the subject is unresolved; mathematical notation alone is not that correspondence.
3. **Select a justified law.** Use the domain source or Method that supports this operation for this result. Reuse its current applicability judgment when adequate. If the source gives only the model, express the intended result in terms of what can happen together. Use the relations in that model to derive a calculation or bound from the available inputs (§4.1). If the grounds still fall short, identify the missing relation, information or argument.
4. **Check the property the move needs.** Derive it for the allowed inputs and changes of order or grouping. A bound needs a model that warrants it. For numerical reproducibility, decide whether to preserve an exact value, the same bits or an error bound. For a guarantee, explain why the argument covers every permitted calculation. Use a warranted test for the claim it can settle (§4.1).
5. **Return the warranted answer to the decision.** Apply the law or bound justified by the available conditions. For an “at least” threshold, a lower bound at or above it establishes a pass. An upper bound strictly below it establishes a failure. If the available grounds still allow both outcomes, identify the missing distinction. Give an exact value when the question calls for it and the evidence fixes it. If a condition changes, reopen the conclusions that used it. Pass a selected CHR measure fold to ULSAM. Use B.3 for a claim requiring assurance.

Describing the choice does not perform the fold, establish parthood or authorize reliance. No additional record is needed when the law, inputs, conditions and answer are already recoverable in the working account.

#### A.9:4.1 - Select Only the Relevant Property

| Property or legacy code | Question and applicability |
|---|---|
| Singleton base case — **IDEM** | If the construction has this requirement, does a one-element input return the corresponding element? This differs from algebraic idempotence `x ⊕ x = x`. Repeated sources need their own dependence treatment. |
| Reordering — **COMM** | Commutativity permits swapping the two inputs to one operation. Can you realise the proposed reorder by such swaps alone? If it changes which inputs combine first, check the new grouping too. Exchanging inputs says nothing by itself about statistical independence. |
| Repartitioning or moving computation — **LOC** | Do the declared decomposition, recombination and numerical conditions preserve the required result? Exact arithmetic and floating-point implementations may answer differently. |
| Weakest-part bound — **WLNK** | Does the specified result and dependency model justify this bound? A bound need not be the exact result, and it is not a cap on every aggregate. |
| Monotonicity — **MONO** | Under which input/output order and side conditions can improving an input not worsen the result? Interactions can defeat the proposed claim. |

**Can I combine local results and let the original inputs go?** Write the required answer in terms of the inputs. Replace each local expression by the result the group will send. Simplify using the relations between inputs. Can the recipient evaluate what remains with the other information available in time?

To test an exact answer, take any two allowed combinations giving the recipient the same information. The answer must agree. If it always does, [any compatible combination gives the answer](https://fpf.tools/C.29.1:4.4). For a short finite list, keep one answer for each attainable combination of reports and local information the recipient will have in time. For a large calculation, check the time and storage the simplified expression needs. If answers differ, try retaining a distinction available to one of the senders and repeat the comparison. If only the threshold matters, stop as soon as a bound settles it. A separate request for the value or for the calculation still stands. If the result must combine again, include every permitted continuation in the question.

**What does each group need to send?** Fix the conditions known to all. Suppose finitely many groups each send one report based only on their own inputs. All combinations of those inputs are possible and the recipient must recover the exact answer from the reports alone. Take one group. For each possible local input, work out how the answer depends on the other groups’ inputs. Treat this as a function or, for small finite sets, a row of answers. Give different rows different reports. Otherwise, at a column where they differ, all reports would agree and the recipient could not choose the right answer. Identical rows can share a report. Where feasible, agree on a representative input for each distinct row and send its identifier. To see why this works, replace one group’s input at a time by its representative. Each replacement preserves the answer, so the recipient can calculate with just the representatives.

If inputs are linked, intermediate replacements may be impossible. A shared constraint can force several inputs to change together. Compare whole combinations giving the same reports. Include anything the recipient learns independently in time. Suppose this information and the possible inputs are unaffected by the choice of reports. To design reports for a small finite list of allowed combinations, mark each pair that requires different answers and that the recipient’s other timely information would leave indistinguishable. At least one sender must distinguish that pair. Assign each such pair to one sender whose own inputs differ across it. If a pair has no such sender, these sources cannot supply the answer. For each sender, join the two local inputs of every assigned pair. Give each local input one report from that sender’s available list, using different reports at the ends of every link. Try other assignments and label choices if the lists run out. Any working scheme would supply such an assignment, since some sender’s report must differ for every marked pair. Conversely, the reports now separate every marked pair. For each possible combination of reports and other information, list the allowed inputs that could give it. They agree on the answer, so the recipient can use any one of these combinations of inputs to compute it. This search assumes reliable timely delivery and freedom to set each sender’s report as a function of its own input. Check any further restrictions before using it.

**How often will the combination work?** Define a trial of the whole and what counts as success in it. For a finite nonempty group of components let `pᵢ` be their individual chances of success on those trials. Under mutual independence, all succeed with probability `∏ pᵢ`. At least one succeeds unless all fail, giving `1 − ∏(1 − pᵢ)`.

With only those individual probabilities, the chance of at least one success lies between `max pᵢ` and `min(1, Σ pᵢ)`. The union includes each event and counting separately counts overlaps again. Both limits are possible. Here we are free to choose any joint distribution with these marginals. For a particular assembly, retain any further restrictions on joint outcomes (see “What overlap would settle the question?” below). Choose a point uniformly on a circle of circumference one. Each event occurs when the point falls in its arc of length `pᵢ`. Start all arcs together to nest them, or lay them end to end, continuing round for any remainder. To bound the chance that all succeed, apply the same bounds to the union of failures and subtract from one, reversing the limits.

**What overlap would settle the question?** For two events, add their probabilities and subtract the probability of both to count their union once. More generally, assign a probability to each set of components that could succeed together while all the others fail. Include the empty set if all can fail. Require nonnegative values summing to one. Equate each known probability to the sum over the sets in which its event occurs. Add the probabilities of precisely those sets that meet the chosen success rule. [Eliminate the known contributions](https://fpf.tools/C.16.RM:4.3) or minimise and maximise the desired sum under the joint constraints. If no distribution fits, revisit the model and the evidence. If two distributions give opposite verdicts, look for a set of successes on which they put different probabilities. Could you observe that combination? Impose what you could learn, including uncertainty, and repeat the bounds for each possible report.

**Can I move the calculation?** Start with the operation that uses the value. How much error can it tolerate, and when is the value needed? Allow for transmission and computation. Try combinations of error and delay that can occur together, including a missing update where possible. Check the effect against the required result. In a feedback loop, derive the next input from the response to what the receiver actually uses then. Follow its consequences through the [closed loop](https://fpf.tools/C.43:4.3). To establish that two calculations are parts of one control Method, identify the procedure that combines them (B.1.5). Check whether the allocation describes the installation, proposes a change or groups functions for analysis.

For example, a station controller sends a pump speed setpoint to a drive. The drive corrects its output using sampled speed. Will both the reference and the reading still arrive in time at the new location? A bound on tracking error depends on how the controller, drive and pump respond together under that timing and the operating conditions.

#### A.9:4.2 - Keep Whole Reidentification Separate

If observations defeat a law's premise, reopen the model, applicability conditions and resulting claim. B.2 is needed only when the current question also concerns whether the existing whole still satisfies its identity rule. A failed aggregation model alone neither identifies a new whole nor establishes a Meta-Holon Transition.

