---
chunk_kind: "child"
pattern_id: "C.32.ACE"
pattern_title: "Architecture Characteristic Eval Programs"
section_id: "C.32.ACE:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACE/C.32.ACE__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.32.ACE — Architecture Characteristic Eval Programs"
  - "C.32.ACE:4 — Solution"
line_start: 90558
line_end: 90591
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.32"
  - "C.32.ACS"
  - "C.32.HCS"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "architectural fitness functions"
  - "architecture-characteristic eval program"
  - "comparison input"
  - "current-architecture evaluation"
  - "eval result"
  - "measurement boundary"
  - "missing-data policy"
  - "monitoring"
  - "parity frame"
  - "proxy risk"
---

### C.32.ACE:4 - Solution

**How can we tell whether the architecture still serves its purpose?** Take the relevant [criterion](https://fpf.tools/C.32.ACS:4) or [contribution to a Q-Bundle](https://fpf.tools/C.25:4.4). Where both matter, keep their connection.

Use these steps for the question still open.

1. Cite each criterion in its set or bundle. Recover the property, population and rule. Is success required in every case, on a particular fraction of occasions or for the aggregate?
2. What must the evaluation support? Characterise a design, compare candidates, locate a trade-off, detect a change or decide what to investigate next.
3. Identify the candidates, bearers and structures. Which claims concern the chosen arrangement and which concern what it achieves in use?
4. Identify the `U.ClaimScope`, relevant A.2.6 `U.ContextSlice` membership and effective reference scheme. Preserve each declared selector. Include any plane, time stance, observation window, input projection, budget, units, admissible inputs and treatment of missing data that the answer depends on. Establish comparability for the inference required. For an atemporal structural judgement a window may be irrelevant. Actual work still has an extent in time.
5. **What has to work together?** For a configuration you can commit to, establish the [required combination](https://fpf.tools/C.25:4.4) there. For a guarantee across operating modes or choices left to others, cover the entire promised range. If the same readings permit both success and failure, establish the missing relation or use a sufficient result for the whole. For a required share with a known positive total, [bound the failures](https://fpf.tools/C.25:19.3). The share falls short if failures must exceed the allowance. It meets the target if they cannot exceed it. Otherwise narrow the bounds.
6. **Derive the evaluation operation from the unresolved difference.** Account for any required test or independent assessment. Reuse sufficient results where allowed. For an unresolved question, work back from the criterion to something the evidence leaves open. Vary it within the conditions of use and work out the result again. Vary the workload as well as the arrangement where either can change. Look for two cases that fit the evidence so far but call for different judgements. Follow the two cases back to where they differ. Ask what trace each would leave, when you could still inspect it or which premise you could establish to rule one case out. If their traces can coincide, try a different input, an earlier observation or a bound that settles the question. For a prescribed verdict, check whether one feasible evaluation distinguishes every pair that needs different judgements. It may use early findings to choose what to inspect next. At each choice consider together all the cases still possible on what the evaluator can tell then. Show how to obtain the verdict in time from the findings. Where any one of several judgements will do, find one justified throughout each group still possible at that point. If a trial changes the system, trace its effect on both the verdict sought and the evidence still obtainable ([C.28.CM §4](https://fpf.tools/C.28.CM:4)). If failure could prevent recording, obtain the starting events from a source that would still register them.

   * For a consequence of the structure, trace the action through it. A walkthrough can reveal an obstruction. If the architecture must exclude an interaction, check whether any permitted configuration enables it, even if no run has used it. For a calculated bound give the derivation and premises. To transfer a model or simulation result to an installation, establish the correspondence the conclusion needs.
   * For actual performance, obtain evidence of that performance. When a comparison needs trials, exercise the alternatives under conditions that expose the difference and meet the parity conditions. If the scope of the evidence is doubtful, audit how it was obtained.
   * **What would an ablation tell us?** To assess removing a part now, trace what the rest would receive in its absence, including any fallback already in place. Keep independent conditions fixed and follow the consequences. To assess designing without that part, allow the adaptations available to the designer under the same commitments. A trained network can fail with a block switched off while another trained without it succeeds. A failure of the first arrangement can suggest what the second must supply. To claim the part is indispensable, establish that the work can succeed with it and rule out every permitted way to succeed without it. To find what one change contributes to the package, compare the result with and without that change, keeping the other changes in place. Can the two arrangements be made under the same conditions? Where those conditions cannot be met, say which comparison remains open. If the claim extends to other combinations, account for each one it covers. The effect can reverse when only some of the other changes are present. A gain for the package leaves that difference open ([C.28 §4](https://fpf.tools/C.28:4)).
   * For a requirement on every admissible case, one established violation suffices to refute it. To affirm it, cover the range by evidence or argument. For a share, return to step 5 and [F.12 §6.2](https://fpf.tools/F.12:6.2) if eligibility is uncertain.

   **Construct a fitness function.** Specify how to obtain the value of the characteristic on the chosen subject under the stated conditions and how to compare it with the criterion. For a proposed change, do this before implementation. If the system still performs the required operation while this quality deteriorates, [would the evaluation tell the difference?](https://fpf.tools/C.41.QC:4.2) For later comparisons keep the readings and their conditions even on a pass.

   **What counts as a new violation?** Identify the forbidden relations in the proposed structure. A strict rule admits none. To tolerate only existing exceptions, match each violation to an exception still in force. Removing one violation can hide a new one in the count. If a repair ends an exception, remove it from the allowed set before the next comparison. When parts move or change names, establish which relations correspond across versions ([§5](https://fpf.tools/C.32.ACE:5)).

   **When should it run?** Test the affected characteristics alongside [behaviour](https://fpf.tools/SYSE.2:4.6) on each relevant change. [Recheck which parts the result depends on](https://fpf.tools/SYSE.36:4.3). If the property can deteriorate between releases, [allow time for observation, reporting and response](https://fpf.tools/C.43:4.5.1). If the loss can disappear between observations, check what the readings and the limits on change already imply for the whole interval ([C.27 §3.5](https://fpf.tools/C.27:3.5)). To settle what is still open, look for a retained trace, arrange to capture the event while possible or limit the claim.

   Use a test for a stated expectation or constraint. For an actual evaluation identify each evaluating System at the claimed scale (A.13) and establish the Work from its history, Method, extent and containing System (A.15.1). Establish any commissioned personal contribution or independent assessment on its own terms. For a claim of independent judgement or design, distinguish the choices supplied from those the participant had to make. Recover what help they had before each choice and how they justified their decision (§5). Use `evaluationWorkAttributionRefs` for precise assignment attribution and an operation-application relation only when its predicate applies.
7. Specify what the recipient needs to establish or decide. Establish the reading, range or qualitative finding on its own scale. To rank designs or find a trade-off front, [compare them](https://fpf.tools/A.19.CPM:4) under the applicable preferences. Show where the comparison leaves alternatives incomparable. Compare the reading separately with the [operating limit and the prediction](https://fpf.tools/A.4:4) for this design. If the limit concerns an actual value, which values fit the reading and its error limits? Check that at least one fits. That case meets the limit if all fit within it and fails if all violate it. Otherwise the reading alone leaves compliance open. Check what the applicable rule requires under that uncertainty. To refute a predicted bound with one case, establish that it falls under the prediction and every remaining value violates the bound. For several cases, retain the [links between unknowns](https://fpf.tools/C.16.IR:4.2), including any common error. For cases covered by the prediction, check that some combination fits the evidence. If every such combination violates at least one of the bounds that must hold together, the prediction fails. This can settle the verdict while leaving open which bound failed. Recheck the premises of the prediction before relying on it again. For a proposed addition, work back from the limit. What margin must the existing design leave under the same conditions? Which interactions could invalidate simple addition?
8. Trace a proposed improvement to the parts, participants and resources it would change. Follow those changes into their other uses. For each use at risk, check the effects under the same proposed design. Compare them with any prediction and check each applicable limit separately. Retain the grounds for any risk you set aside. Keep all binding conditions in force when ranking eligible designs.
9. **Which decision should we revisit?** First check whether a change in how we observe or compare could account for the difference. If performance fell short of the limit or prediction, test whether the implementation followed the architectural decision. Where it departed, compare with a conforming implementation under comparable conditions if you can. Account for any other differences that could explain a recovery. Where you cannot make the comparison, distinguish the departure you found from its possible effect. If a compliant implementation still falls short under the assumed conditions, revisit the prediction and the decision. A departure can also mask an inadequate design. If the circumstances have changed, reconsider the intended use and criterion. [Choose a repair](https://fpf.tools/C.32.FAIL:4) on the grounds that survive ([§5](https://fpf.tools/C.32.ACE:5)).
10. Specify the receiving use and give the result to those responsible for it (§12). Which changes in criterion, candidate, bearer, structure, environment, comparison conditions or source assumptions would affect it? Reuse what still applies. Revise or retire the operation where its grounds fail.

**Stop condition.** Stop C.32.ACE when the account makes the evaluated rows or slots, subject, purpose, operation, result form, receiving use and necessary conditions recoverable, including parity for a dependent comparison and material proxy risks or protected losses. Retain an adequate existing evaluation program; a changed premise identifies what to revisit.

**Lowering condition.** Use each result only for claims supported by its evaluated subject, criteria, operation and conditions. Missing data, uncontrolled proxy risk or failed parity blocks the inference that depends on it; retain independently usable readings and qualified reports. Publishing such a report does not itself claim the unavailable comparison or decision. Reuse a program for new candidates when its conditions apply, or revise the affected operation when they do not. Use ACS for a missing or wrong criterion, C.16 for measurement validity and C.25 for a composite quality; comparison, evidence, assurance and decisions retain their own rules.

