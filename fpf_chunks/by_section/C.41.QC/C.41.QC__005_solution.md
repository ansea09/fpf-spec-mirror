---
chunk_kind: "child"
pattern_id: "C.41.QC"
pattern_title: "Qualify Checklist Criteria and Checking Means"
section_id: "C.41.QC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.41.QC/C.41.QC__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.41.QC — Qualify Checklist Criteria and Checking Means"
  - "C.41.QC:4 — Solution"
line_start: 110872
line_end: 110935
dependencies:
  - "A.10"
  - "C.41"
  - "C.41.SR"
  - "C.41.UA"
keywords:
---

### C.41.QC:4 - Solution

*What do we need to know? What would a correct answer establish? What can the checker actually see? Could anything that matters change out of sight? What can the recipient safely decide or correct from the report?*

Use A.10 for reliance on evidence and A.19.ULSAM for numerical aggregation. Reuse a qualification where its grounds still hold.

#### C.41.QC:4.1 - Recover the claim, basis and intended reliance

Name the criterion, the question it interprets and the subject of that question. Recover the description and the assumption connecting it to useful work. When the criterion needs construction, use [C.41](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c41---select-checklist-questions-for-a-work-result) §§4.1–4.2 to obtain a consequential work question and its basis. Use [C.39.RQ](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c39rq---derive-criteria-for-a-method-in-use) when the missing criterion concerns a Method contribution.

**Will reporting change the outcome?** Recover what was forecast under which proposed action. What did the recipient change in response? If the proposal changed, assess the new forecast against the new course of work. Judging what would have happened without the warning requires [grounds for that causal comparison](https://fpf.tools/C.28.CM). A verified shortfall in the original plan can justify revision before any work fails.

Identify the agent, procedure or tool used for the check. What does it observe? What answer does it give? What conclusion will the recipient draw from that answer? For a judgement, recover what the judge uses to reach it. For a script, instrument or model, establish which inputs it actually receives. Administrative claim-checking Methods supply the distinctions needed for that domain. If the recipient must put the work right, what will they need to learn even when they already know it failed?

For a model judge, include the supplied evidence and instructions, the criteria grouped in each call, and any rule combining repeated verdicts when these can change the relied-on answer.

**Which judgement could be wrong?** First recover what would let the recipient do the work, what the parties agreed and which rules govern the work. Keep the judgements separate where their grounds differ. For each judgement, compare what counts as satisfactory with what passes the check. If every passing result is satisfactory on that basis, a correctly established pass warrants acceptance on that basis. If every satisfactory result meets the criterion, a correctly established failure warrants rejection. For both decisions show both directions.

Now consider the checker. Could someone produce the signal it accepts while bypassing a required operation? Could a permitted alternative leave no such signal? A signal that warrants investigation can still be too weak for either final verdict.

#### C.41.QC:4.2 - Construct a discriminating challenge

**Derive the limit before choosing a test.** Start from the answer the checker issues. Work back through the rule to the observations that could produce that answer, then to what could have produced the observations. Which of those possibilities would make the conclusion wrong? For each judgement at issue, trace how the work could fall short in use, breach the agreement or violate an applicable rule. Find where evidence of that failure could disappear and follow the loss to the verdict.

* If the same available input can come from a satisfactory result and from a failure, a checker confined to that input cannot always decide correctly. Obtain an observation that separates them, allow an unresolved answer or narrow the scope. [C.41 §4.3](https://fpf.tools/C.41:4.3) applies the same reasoning to the questions taken together.
* To guarantee a sound pass, show that every path to a pass excludes the relevant failures. Include defaults, errors and any ways of skipping the observation. A single admissible path from a failure to a pass defeats that guarantee. For a sound rejection, rule out a satisfactory result on every path to rejection. If every case needs a decision, account for paths that return no usable answer as well. Distinguish the rule as specified from the means actually in use. For a program, trace each branch to the work that can reach it. Can it report a pass while the work lacks a property needed for acceptance? Derive that property from the intended use or agreement, independently of the program. If you compare a finite list, [show how any error in the promised range would be detected there](https://fpf.tools/C.39.QR:4.2). What could escape both the program and the comparison because they share a mistaken premise?
* Stop when the grounds settle the claim. To investigate an unresolved implementation or interpretation, derive what each would predict for the same work. Could the answers differ, or the chances of obtaining them? Where the accounts predict probabilities, compare the distributions of complete observation histories, including the verdict in question, under each feasible way of checking. If the distributions agree throughout, those observations cannot favour one account over the other. If the means used still matter, look for evidence of the step on which they differ. Before seeing the verdict, derive the warranted answer or range of answers from independent grounds. Compare each verdict with its own grounds. A checker can give opposite answers and get both wrong. For a judgement, recover who can decide and what grounds they would use. Leave genuine disagreement visible.

**What controls the verdict?** If this remains in doubt, look for a success and a failure the checker must distinguish. Change a fact that decides the answer, keeping the question fixed. Control other differences that could explain a change of verdict. If the checker also has to interpret different questions, keep the facts fixed. For a definite Yes or No question, negating what is asked reverses the warranted answer. Rephrasing it without changing its meaning preserves the answer. Where admissible, derive the answers on a success and a failure for the original question and each of these two changes. A weakness may affect just one kind of answer. [Compare the answers across the two cases](https://fpf.tools/C.41.QC:5). For broader reliance establish why the comparison carries over (§4.3).

**Would the same verdict leave different work to do?** One sufficient objection can settle whether to return an item. Before reading the findings, establish which conditions the recipient must restore or preserve. Start with a decisive fault and a way to repair it. Could another fault coexist with it and survive that repair? If so, the verdict can stay the same. What else must the recipient now be able to discover and correct? If detection is under test, leave the location and number of faults for the checker to discover.

Keep the visible failures and the recipient’s resources fixed. Vary which failures one correction would remedy. Starting from the report and the means the recipient will have, derive a timely repair or find where one could fail (next paragraph). Trace the effect on every affected use. For actual repairs, check what was done and recheck those uses. Accept a different correction if it meets the same obligations. If following the advice leaves a fault, it fails as a complete prescription. Can the recipient still use the report to find and fix the fault with the information and authority available to them?

For a single repair decision, find the permitted corrections that work in each case. If any case has none, better reporting alone cannot save it. Otherwise, group the cases the recipient cannot yet distinguish. A guaranteed repair requires at least one correction common to the whole group. A common correction suffices if the recipient can identify and carry it out in time. If none exists, find what the checker could tell them or what they could still learn themselves in time to make the choice. If they can test and revise, find a first action they can take throughout the group, then choose by what they can tell after it. Test the resulting instructions together on every possible course. Reconsider the earlier choice if it closes a necessary option. [When must the report distinguish the cases?](https://fpf.tools/C.41.QC:5)

Distinguish what the checker could inspect, what it identified, what reached the recipient and what the recipient did (A.10 §4.6b). To credit the report for a successful repair, establish what the recipient used and obtain grounds for what they would have done without it (§4.1). To extend the qualification, repeat the argument for the knowledge, means and authority of the other recipients. Where actual performance matters, use evidence of their work or obtain a further observation if needed.

**Should we group questions or combine answers?** Recover the effect of each answer on the decision. Can an unrelated success hide a decisive failure? For an equally weighted average, replacing one scored item by several gives the group as many votes as there are items, while every unchanged item keeps one. If that division serves presentation alone, aggregate the contributions within the original condition on its own terms and retain its original weight. Check missing answers, duplicate contributions and any condition with a veto.

For a combined verdict, derive the verdicts the evidence warrants. Substitute a possible erroneous answer to one question and recompute the verdict. Try joint errors too, allowing only combinations that can arise together. For a complete assessment on a finite list, account for all those combinations by argument or, if still needed, by exhaustive comparison with the warranted verdicts. When can single failures settle a guarantee? Suppose each combination to be excluded contains a fault sufficient on its own for rejection. If each such fault alone blocks acceptance, show from how the check works that adding faults can never restore acceptance. Every combination at issue then still blocks it. A check that rejects only when exactly one fault is present agrees on all single faults and would let two through. For each unwarranted verdict recover the errors that produced it. Could one missing source, wrong instruction or shared judgement account for those errors together? Two reviewers can repeat the same mistake when they rely on the same faulty evidence. If grouping may save effort, compare each answer with its grounds both alone and in the proposed group. For the same case, keep the evidence fixed across the two presentations. Then look for another case that calls for a different answer to just one question. Compare the presentations again on that case. Allow for variation within each arrangement before attributing a difference to grouping. Compare consequential errors and total effort.

Where a numerical aggregate is needed, [FPF A.19.ULSAM](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a19ulsam---unified-lawful-scale-aggregation-mechanism) governs the admitted measures and lawful aggregation; a convenient average does not supply its justification.

Use a direct comparison when it settles the question. For interpretation or relative merit, consider a selective rubric or a pairwise judgement. For an absolute judgement, check each candidate separately against what would enable the intended use, what the parties agreed to supply or the applicable rule, as the question calls for. Give the grounds for each conclusion. Qualify the arrangement on evidence independent of the answer being assessed. Include the cost of obtaining those grounds as well as any cost per judgement.

Broader reliance may call for representative cases, independent judgement, executable observation or a field trial through [A.3.1.WT](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31wt---design-and-interpret-a-method-work-trial). Recover what must be independent. Trace the judgements to the observations and those observations to their sources. If a conclusion depends on a second observation at the source, a fresh judgement on the first observation leaves that condition unmet. If it depends on independent judgement, establish how each evaluator reached their answer and what they could learn from one another beforehand (§5).

**Could an improved score conceal a loss?** Find what the performer can change to earn a higher score. Trace which of those changes also preserves each result the recipient needs. Look for a permitted substitution that improves the score and removes one such result. Recover evidence of the work beyond the signal used for selection. For repeated tuning, compare earlier and later results on the same basis (§4.1). Establish which grounds for the gain still hold in the intended setting. If transfer depends on actual performance, use evidence from work there independent of tuning, obtaining fresh work where needed. When a rubric changes, compare both versions on the same work wherever its evidence permits. Check each changed verdict against what the user needs, the agreement and the applicable rules. Identify newly admitted failures and newly excluded successes on each basis. Even on a second refusal, can the recipient still find and repair every fault the review was to identify? If the rubric also directed the work, recover what each performer saw before choosing. [What could the earlier questions have prompted, screened out or left unobserved?](https://fpf.tools/E.23:4.1a) Rescoring the answers can settle a difference in grading while leaving open how the work would have changed.

A stronger second model can help investigate disagreement, but its score needs grounds and does not become ground truth by rank.

#### C.41.QC:4.3 - State the bounded result and a return condition

State which decisions the qualification supports. A grounded check on one item can settle the disposition of that item. When relying on a checker across a class of items, establish why its observations and decision rule detect the differences that matter throughout that class, or bound the claim by the evidence available. Testing one checker on one kind of item and another checker on a different kind establishes what happened in those pairings. To use them interchangeably, examine the untried combinations that matter or establish why the change cannot affect the answer the recipient needs. If the intended decision permits a rate of error, evidence about that rate must cover the population and operating conditions to which it will be applied. Report detected defects and remaining uncertainty where they change what the recipient can accept or needs to inspect.

If the criterion misses a work question, return to C.41. If the form corrupts its meaning, return to C.41.TF. If access or capability is missing, return to C.41.OF or its supplier. A false pass, a false rejection or a failure to return a needed answer can justify withdrawing the checker from that use or limiting it to conditions for which adequate evidence already exists. Before relying on a repaired or replacement checker, establish that it gives the answer the criterion calls for under the affected conditions. Repeat the affected challenge if that evidence is still missing. Compare the gain with the qualification and operating cost through [C.11.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option).

Keep the qualification separate from subject answers. C.41.UA establishes what is true of the subject on its occasion.

Reopen qualification when a material criterion, model, tool, observation route or operating condition changes, or when a new counterexample defeats its scope. Changed evidence, instructions, criterion grouping or verdict combination can trigger this even with the same model and criterion.

Retain qualification for the unaffected observations and inferences. Complete any required checks. Stop optional investigation when no attainable improvement in the intended reliance justifies the cost. State the limit on the claim.

