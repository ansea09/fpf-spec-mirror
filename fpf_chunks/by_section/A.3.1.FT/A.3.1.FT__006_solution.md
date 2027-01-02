---
chunk_kind: "child"
pattern_id: "A.3.1.FT"
pattern_title: "Qualify Method Fit and Transfer"
section_id: "A.3.1.FT:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.FT/A.3.1.FT__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.3.1.FT — Qualify Method Fit and Transfer"
  - "A.3.1.FT:4 — Solution"
line_start: 13023
line_end: 13097
dependencies:
  - "A.3.1"
  - "A.3.1.QM"
  - "C.11"
  - "C.39.RQ"
keywords:
---

### A.3.1.FT:4 - Solution

Method identity under A.3.1 does not settle fit. Work back from the receiving result to the operations and conditions on which the Method’s contribution depends. Identify grounds for those conditions in the receiving situation. For a first use, trace what must hold for each operation to work. For transfer, try the changes between the two jobs, together where necessary. What keeps the equipment within limits, warrants the inference or tells the performer when to act under those conditions? A shared premise, a demonstration that the required relation still holds, a sufficient bound, applicable records or an observed performance may settle the question. For a claim drawn from observed Work, establish which features made that observation relevant and whether they carry over.

**What does a failure rule out?** Find the operation for which something is missing. Could the receiving team supply it in another way that the Method and the project rules allow? A lost source of support can rule out the proposed arrangement while leaving that possibility open. Check the replacement against the same need, including when it can supply the result. If a necessary input cannot be obtained in time by any permitted route, exclude that use for this occasion. If you have yet to establish whether it is available, name the missing evidence. Compare an allowed hold with a promised clearance in §5.3.

Now return to the claim. Which situations did it cover and what did it promise there? A case outside that range can explain why the team cannot rely on the claim here. To refute a guarantee covering every execution, derive one permitted course in range that misses the result despite the stated support. To rule out every way of guaranteeing success, show how each permitted strategy can fail. For an actual failure, establish the promise, support, actions and outcome on that occasion. For a claim about a rate of success, assess the failures against that rate using the relevant population and period.

Keep the Method and its status fixed for the comparison. Use the argument and available records first. Seek a further observation when it could settle a missing factual premise that matters to the conclusion. If meeting the criterion would still leave the recipient without the intended result, recheck the criterion with C.39.RQ.

#### A.3.1.FT:4.1 - Pattern-Use Unfolding

1. **Name the decision, subject, and status.** State whether the question concerns fit in one receiving situation, an applicability boundary, or transfer of one supported claim. Identify the `A.3.1`-admitted Method, or preserve the candidate account and name only separately admitted Methods whose enactment is claimed.
2. **Bound the situations needed for the decision.** For local fit, name the situation or family and the result needed. For transfer, identify the source and receiving families. For an applicability boundary, identify situations that can establish it. What is the project trying to achieve, how far has the work progressed and what can still change? Recover the technical or domain problem, the intended performer population, the capabilities and authority available, the Systems and connections involved, the constraints, the support and the period for which each qualification holds.
3. **Recover the grounds for the claim.** Trace the argument or source observation to the premise it supplies. Establish its applicability to the receiving conditions, including required capability, compatibility, support and timing. When relying on observed Work, recover the performers, enacted admitted Method, temporal extent, containing System, conditions, relevant adaptations, burdens and outcomes. A report may supply evidence for that account. Admission of a Work occurrence follows A.15.1.
4. **Choose a situation that could change the answer.** If an important premise is open, find a receiving or held-out situation where the result depends on it. Which alternatives still fit the observations? What could you learn there that would tell them apart? When several conditions change together, record the changes and unknowns. Establish what the comparison can still settle. To claim a smallest change, specify the alternatives, how to order them and what rules out every smaller one. To choose tests before access changes, use §4.1.1.
5. **Qualify comparability when making a comparison.** Separate matched, changed, and unknown conditions. Do not call conditions controlled unless the basis supports it. Record concurrent changes and missing facts; use `missing-comparability-basis` when the comparison cannot distinguish the claimed boundary.
6. **Establish any required receiving performance independently.** Admit receiving Work and every claimed enacted Method under their direct governors. Distinguish plans and reports from performed activity. For simulation, demonstration, training or support tasks, identify what was actually performed and what was only represented or planned; a demonstration may itself perform the Method in the required receiving situation. If the Work needed for the selected conclusion did not occur, return `missing-performed-work`.
7. **Track adaptations and Method semantics.** Record changes to operations, dependencies, participant or responsibility conditions, stops, representations, support, and local Work. Ask whether reusable Method semantics stayed within the admitted Method. If they changed, return `variant-question[...]` to A.3.1.MV and evaluate the unchanged and changed branches separately.
8. **Assess the result for the intended use.** To support fit, give grounds for expecting or observing the required result under the conditions the claim covers. Include burdens, deviations or failures that affect that use. Identify which proposed use an unmet prerequisite rules out. Where the available situations cannot support the requested comparison, identify the missing correspondence and how it limits the conclusion. Which choices had others already made for the source performer? Establish who can supply those choices in the receiving arrangement (§5.3). A conclusion about continued use depends on what holds over the relevant time. Qualify any causal explanation used in the decision under C.28.
9. **Classify the bounded result.** Return `fit-within[...]`, `failure-within[...]`, `applicable-if[...]`, `transfer-supported-between[...]`, `transfer-not-supported`, `missing-performed-work`, `missing-comparability-basis`, or the named missing premise. Plain labels may be used, but the situation, claim, evidence, and window must remain inspectable.
10. **Route a defeated claim by result kind.** Return a failure directly only to the C.39.RQ criterion for that use, C.32.MWA.PP architecture decision, B.1.5.CM construction result or admitted Method claim, or A.3.1.MV applicability or variant entry that the evidence contradicts. When the evidence may contradict an A.3.2.DE description, direct C.37 representation-use result, C.37.MP Method representation profile row, A.15.8.MS support claim or attribution in an A.3.1.WT trial report, use A.3.1.CC to check which claim, if any, needs correction and to check the repair. This includes returning an error in an underlying representation to its own governing pattern.
11. **State non-transfer and reopen conditions.** State the supported applicability boundary and any uncovered use that matters to the receiving decision. Reopen when one condition crosses the declared boundary, Method semantics change, evidence currentness expires, or a new unlike situation defeats the claim.

##### A.3.1.FT:4.1.1 - Which tests will settle transfer before access changes?

A replacement can change which cases reach a performer. Start from those cases, including ones the old arrangement screened out. Could the rule now in use handle them (B.1.5.RS:4.3)? If the existing evidence settles this, you can keep that conclusion without another trial.

**Work back from disagreement about the receiving use.** Suppose the decision is whether an existing check will still give an acceptable response in each case covered by the new use. Which rules are consistent with the earlier observations? If you have to infer them, start with what the performer could tell or had already been told before acting (A.3.1.MR §4.2). What grounds do you have for expecting the same response under the new conditions? If the response itself could change, include the possible changes in the accounts you compare. To claim a guarantee, establish that the accounts cover the possibilities under the stated conditions.

For a finite comparison, take each pair of accounts giving opposite answers about fit. What could you still observe that would give different results under those two accounts? If tests have fixed outcomes under each account and you can read each result separately, mark the pairs each test distinguishes. Choose a set of tests that covers every such pair and that you can complete in time. If the fewest tests matter and the search fits the budget, try feasible sets in increasing size. If no feasible set covers all pairs in time, state which distinctions you can secure together. Reconsider the observations, access or scope.

Why does this work? A pair left unmarked gives the same results on all the chosen tests and opposite answers about fit. Conversely, once every such pair is marked, compare the observed results with the predictions. The rules still consistent with the results must agree about fit, even if several rules remain possible. If none remains, revisit the accounts and the observations.

When you will see only a summary, check which differences survive in that summary (C.29.1:4.4). If outcomes vary, one test affects another or you can choose a later test after seeing a result, compare the possible records of the whole trial (A.3.1.WT:4.1.1). A record shared by accounts with opposite answers defeats the guarantee of settling this question. Other records may settle it. For the effect of replacing an input service see §§4.4.1 and 5.4.

#### A.3.1.FT:4.2 - Record the Result

| Result position | Required content |
| --- | --- |
| validation use | Fit, applicability, or transfer question; receiver; decision; claim; qualification window; stop. |
| subject status | Admitted Method, or candidate account plus separately admitted enacted Methods. |
| situation and grounds | Receiving conditions, required outcome and the premises that bear on it. For claims depending on actual Work, include the relevant performance, capabilities, support, adaptations, result and evidence reach. |
| source and receiving situations | For transfer, identify both sets of conditions and the grounds for carrying the particular conclusion between them. For a broader applicability boundary, establish where those grounds hold and where they fail or remain open. |
| discrimination | When a boundary or transfer claim needs a discriminating situation, state the selected condition and why it matters. In a comparison, separate matched, changed and unknown conditions. |
| semantic continuity | Preserved Method semantics, local Work or support changes, and any reusable semantic change returned as a variant question. |
| assessment | Result against the local fit criteria, relevant differences between situations, burdens and deviations, what the evidence supports about the receiving arrangement, and grounds for any attributed effect. |
| return | Bounded fit, failure, applicability, transfer or missing-evidence result. Use step 10 to direct a correction to C.39.RQ, C.32.MWA.PP, B.1.5.CM or A.3.1.MV, or to bring an observation to A.3.1.CC for comparison. State the limits on transfer, when to reopen the question and which results stand. |

Keep the distinctions needed for the selected decision in the assessment and its referenced evidence. A table is optional; no separate record is needed for each position.

#### A.3.1.FT:4.3 - What Changes in Practice

The practitioner can answer for the named use and show what the argument establishes if circumstances change. For transfer, identify what justifies the original conclusion and establish whether those grounds apply in the new situation. Use occurrence evidence where the conclusion depends on what a participant actually did.

A finding for one holder in the observed conditions can support a local decision while leaving transfer beyond the current period of support open. Use §4.4 to decide how far the finding extends.

#### A.3.1.FT:4.4 - How far does the original decision carry?

Start with one result the receiving participant needs. What distinctions among inputs can change that decision? Take a receiving input. Which original cases, if any, could it represent? Trace how each job produces or records the information. Does the time on one form mean dispatch and on the other receipt? Check the instructions and the events that produce the entries. When several readings still fit, take each in turn. Recover the required answer under each interpretation. Does the new form preserve the distinctions needed at the decision, including what happens at a limit? Establish that the correspondence covers all the receiving cases in the claim.

**When the Method produces a model, what must the next practitioner be able to do with it?** Start with each use in its own right. Which uses must the practitioner be able to make together? If two rely on the same earlier choice, hold that choice fixed across them. If someone may choose the use later, try every promised use from the same preparation ([A.3.1 §4.8](https://fpf.tools/A.3.1:4.8)). Keep what the model and available supporting material show fixed. Which histories are still possible? Follow the work into its next step, including [which earlier effect informs a later action](https://fpf.tools/C.43:4.1.1). Can the practitioner give one answer that works for all those histories? If several answers are allowed, check them across the whole group. If none works, the material alone cannot support the decision. Find a distinction the practitioner can recover in time and repeat the comparison. If you cannot obtain it, retain the limitation for that use while keeping any independently supported use ([§5](https://fpf.tools/A.3.1.FT:5)).

For a fixed comparison rule, require the new comparison to give the same verdict on every corresponding input. A change of scale can preserve the verdict if it takes the values and the limit together and preserves their order and equality. Include any loss of precision. If the same available reading can require opposite decisions, that reading alone cannot implement the rule. Look for other information the performer can obtain in time. If the new conditions admit cases outside the correspondence, establish the verdicts there separately (§4.4.1).

This argument can establish transfer of the rule before anyone performs the work locally. Trace the cues, inputs and operations available by the deadline. Show how a performer with the stated preparation could recognise the occasion and act in time. Check evidence about the receiving participant when reliance depends on that person’s or system’s actual preparation or performance. An authorised stop may satisfy the review rule but leave another obligation open. See §5.3 for the difference between transferring a comparison and delivering the review.

##### A.3.1.FT:4.4.1 - What new tests does a change of input service require?

Group receiving cases by everything the check can use. Suppose we know the check applies a fixed rule with one response per group and the requirement gives one verdict per case. If a group requires different verdicts, no such rule fits. Compare each established response with its required verdict. Which untested groups could still give a wrong answer?

Suppose a fitting rule is still possible. The remaining responses can vary independently, and we can only test one group at a time by observing its response. To guarantee a decision, test every group in which the answer can still be wrong. Otherwise a fitting rule and one that fails just there could give the same results. One wrong response can settle failure early. To confirm fit we must exclude every possible error. If responses constrain each other, compare the remaining rules in §4.1.1.

**Can a total suffice?** Suppose all the selected tests run once and each returns one of the same two results. Count how many times the first result is required. A different total proves at least one error. At the required total any error in one direction must be offset by one in the other. If we require the same result on every test, no such cancellation is possible. Otherwise check whether any permitted rule could give the required total with a misplaced result. If both a correct and an incorrect set of verdicts could give this total, look for enough individual verdicts or other evidence to decide. If every remaining rule makes an error, failure on this set of tests is already established. Identifying which cases fail can require still more information (§5.4).

