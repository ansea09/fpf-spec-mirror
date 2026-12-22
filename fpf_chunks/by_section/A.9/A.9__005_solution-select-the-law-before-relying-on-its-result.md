---
chunk_kind: "child"
pattern_id: "A.9"
pattern_title: "Choose and Check an Aggregation Law for the Intended Result"
section_id: "A.9:4"
section_title: "Solution — Select the Law Before Relying on Its Result"
source_path: "FPF-Spec.md"
output_path: "by_section/A.9/A.9__005_solution-select-the-law-before-relying-on-its-result.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "A.9 — Choose and Check an Aggregation Law for the Intended Result"
  - "A.9:4 — Solution — Select the Law Before Relying on Its Result"
line_start: 29097
line_end: 29122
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

1. **Name the intended result and operands.** State the recipient’s question about the combination, which inputs contribute and any proposed operation. Does the decision require an exact value, a threshold judgement or a particular calculation as a deliverable? For reliability, distinguish joint success from alternative success. For a composed Method or function, retain the intended order and participant meanings.
2. **Recover the subject model and conditions.** Identify dependence, overlap, interaction, grouping and numerical interpretation where they change the result. For quantities, also recover the Characteristic, Scale and any applicable units. Recover measurement conditions when measured values are used. Use C.29 when the representation or its correspondence to the subject is unresolved; mathematical notation alone is not that correspondence.
3. **Select a justified law.** Use the domain source or Method that supports this operation for this result. Reuse its current applicability judgment when adequate. If no available law is justified, name the missing model or condition; do not pick a convenient average or a generic weakest-part rule.
4. **Check the property needed by the current action.** Check the whole reorder, including changes to intermediate groupings. A repartition needs valid decomposition and recombination. A bound needs a model that warrants it. For a numerical reproducibility claim, state whether the use requires the same exact value, the same bits, or an error bound before accepting a regrouping. Use the applicable argument or warranted test under those conditions. The table below supplies possible questions, not a compulsory set of five checks.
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

For a proposed relocation of a calculation, start with the result the move must preserve. Which values must the receiving operation get, at what times, and how much difference could its use tolerate? If the claim concerns the behavior of a feedback loop, follow how the changed timing or value of an output can affect the next input. A station controller, for example, sets the speed demanded of a pump and the drive uses measured speed to correct its output. The setpoint passes from the station controller to the drive. The sensor-to-drive feedback path carries the measured speed at its sampling times. A bound on tracking error concerns the closed loop. It depends on the controller, drive and pump response under the specified timing and operating conditions. To move a calculation, check that it still receives the reading and reference it needs in time. To claim that both calculations are submethods of one control Method, identify the procedure that combines them. When the installed controllers divide the work this way, their functional layers describe an operating arrangement. A drawing can also propose such an allocation or group functions for a timing analysis. Use its status and intended use to decide what it says about the installation.

#### A.9:4.2 - Keep Whole Reidentification Separate

If observations defeat a law's premise, reopen the model, applicability conditions and resulting claim. B.2 is needed only when the current question also concerns whether the existing whole still satisfies its identity rule. A failed aggregation model alone neither identifies a new whole nor establishes a Meta-Holon Transition.

