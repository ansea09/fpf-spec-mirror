---
chunk_kind: "child"
pattern_id: "B.5.MR"
pattern_title: "Compare Models by Refinement and Abstraction"
section_id: "B.5.MR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MR/B.5.MR__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.MR — Compare Models by Refinement and Abstraction"
  - "B.5.MR:4 — Solution"
line_start: 55855
line_end: 55950
dependencies:
  - "B.1"
  - "B.5.FM"
  - "B.5.TC"
  - "C.2.1"
  - "C.37.MM"
keywords:
---

### B.5.MR:4 - Solution

Begin with the question the models must answer. If you have only one model, try making the intended inference or choice with that model. Hold fixed what the model tells you for this question. Among the possibilities it leaves open, look for two that give different answers. For an action that has to work, consider each proposal in turn. Can you find a possibility in which it fails? Cover all available actions. Different possibilities may defeat different actions. To find what the user still needs, keep fixed also what else they can tell by the time they must decide (§4.2.1). Where the model leaves the decision open, trace the difference to a fact you could establish or a restriction you could impose. Try specifying it more closely (§4.2.1) or leaving a choice open without losing the inference (§4.2.2). Which designs, executions or other alternatives does each model admit? To refine a model, choose something it leaves open. Show that at least one alternative remains and that every remaining alternative satisfies the earlier assertions under the chosen interpretation. To abstract a model, decide what to leave open and apply the same test with the starting model on the concrete side. The answers tell you whether the difference is strict and which conclusions still hold.

#### B.5.MR:4.1 - Recover the assertions and the answers left open

Identify the modeled entity or range of candidate applications, the inquiry and how each answer will be read. Permitted, predicted and observed values answer different questions. For a claim-bearing model recover its content, EntityOfConcern and effective interpretation under C.2.1. For a physical model [work out what you can learn from it about the target](https://fpf.tools/B.5.FM:4.3). [PHY.1](https://fpf.tools/PHY.1:4) gives the similarity conditions for transferring a selected observable across changes of scale or operating conditions. Compare the resulting claims with the inquiry fixed.

Recover what the model asserts about the participants, including the quantities that may vary, the relationships required, the designs that qualify and the performances a Method permits. Use the relevant subject Method to identify them and establish the grounds. Distinguish an assertion from an assumption under which the model applies.

**Before calling a model more abstract, establish what the words allow.** Take a step the wording governs. Try changing who carries it out, when it happens or what it acts on, respecting what else the description specifies. For a description, try changing a value or relation it might leave open. If it is unclear whether the variation is allowed, seek the rule that settles the question ([C.2.3 §4.3](https://fpf.tools/C.2.3:4.3), F.19). Once the reading is settled, compare what the two models allow under the same interpretation. Replacing an ambiguous phrase with one of your own readings can settle a design choice that nobody gave you authority to make.

A **completion** is one way of settling what the model leaves open for this inquiry while satisfying its assertions. A candidate design, a possible behavior or a structure satisfying stated axioms can serve as a completion. The inquiry determines what answer can be read from it. Several different designs can give the same answer. A completion need not have been observed, built or authorized for use. Two models may allow the same outcomes yet assign them different probabilities. To preserve a lower bound on the chance of an outcome, check that every remaining distribution meets it under the same conditions. If the use requires the exact probability fixed by the earlier model, or the new model must refine it, preserve that value. A range of probabilities can still preserve a lower bound.

#### B.5.MR:4.2 - Test preservation and strictness

Identify the completions each model admits. Call the proposed refined model C and the model whose assertions it must preserve A. When their languages or detail differ, explain how every completion of C is read in the terms used for A's answer, and why that reading serves the inquiry. Test that a completion of C exists and that each completion of C, so read, satisfies A's assertions. When these tests hold, **C refines A**, and **A is an abstraction of C**, for this inquiry and interpretation. The two names give converse directions of the same comparison.

This relation includes equivalent answers. To establish **strict refinement**, also identify an answer admitted by A that no completion of C can produce. Only with this strict difference call C **more concrete** than A and A **more abstract** than C. Show that C still admits a completion so that exclusion cannot be attributed to inconsistent assertions. See [§5](https://fpf.tools/B.5.MR:5) for a strict change that leaves a guarantee intact.

If a model admits no completion, examine which assertions make it infeasible. If both models admit none, neither supplies a feasible answer. When each admits at least one completion, equal sets of observable answers establish agreement for this inquiry. If each admits an answer the other excludes, the models are incomparable by refinement. They may still share answers. If they share none, their assertions conflict under the common reading. When feasibility or the correspondence is unknown, identify what would settle it.

To express the order, write **C ⪯ A** for “C refines A”. In a common interpretation, let S(M) be the nonempty set of completions satisfying model M. Then C ⪯ A exactly when S(C) ⊆ S(A). On model descriptions this is a preorder: distinct descriptions can preserve one another. On the distinct sets of completions it is a partial order by inclusion. Reading it in reverse gives abstraction. A proper inclusion can still leave all the inquiry’s answers available. For a strict step *for that inquiry*, identify an answer the restriction removes.

Within a chain of models that pass the feasibility and preservation tests under a common interpretation, models that admit the same answers share a level for this inquiry. On different branches, models can give the same answer and impose incompatible constraints. Test preservation separately for the pair in question. A different inquiry can distinguish models the first one treated alike. Across languages, take any completion of the last model. Read it in the intermediate language and carry that reading into the first language. Establish that each reading applies throughout its required range, satisfies the receiving model’s assertions and preserves the answer to the same inquiry. If the comparison requires a particular direct reading, check the earlier assertions and the answer under that reading too.

**Can we refine the parts separately?** Suppose the whole admits exactly the combinations satisfying the parts’ assertions and the [conditions linking them](https://fpf.tools/C.37.MM:4.2). If each part preserves its earlier assertions, check what the parts must satisfy together. If only the parts’ assertions change and the links retain their meaning on the same objects, every new combination still qualifies. Across languages, trace the arguments of each earlier link through the interpretations used for the parts. Show that every combination the new whole admits, read that way, satisfies all the earlier links. Establish that at least one joint completion exists. Produce one if the task calls for one. Recheck the whole if the links change or if a rule compares the alternatives to select one. Removing a competitor can change the selection.

A claim of greater accuracy needs a reference and an error criterion. A bound can establish accuracy against a mathematical reference. For a claim about accuracy on an actual system, use observations under the relevant conditions. Refinement alone supplies neither empirical accuracy nor evidence of actual performance.

##### B.5.MR:4.2.1 - Refine a model for a further decision

Choose a value, design decision or permitted performance the next decision needs settled. Obtain grounds for binding it and apply §4.2. An added assertion may already follow. If the new model admits a previously excluded answer or contradicts an earlier assertion, reconsider the claim of refinement.

**What do we need to find out?** Keep the earlier answer fixed. For an exact answer, look for two completions giving different answers to the next question. To choose one action, can you find, for every candidate action, a completion that would defeat it? If so, no action will work throughout, even if each pair of completions allows some common action. Could the chooser already distinguish enough of these completions in time? Repeat the test within each group left open by all that information. One action for each group suffices for a single choice if the chooser can use the rule and the actions can be provided together. Where a group still defeats every action, which further assertion would rule out the difficulty? Find out who can establish it for the relevant occasion. If it is a constraint you can impose, check what still qualifies after imposing it. A prescription and evidence of its fulfilment can settle different questions ([§5.1](https://fpf.tools/B.5.MR:5.1)).

**Which restriction would let us offer a method?** Keep the success criterion fixed. Narrowing the range of possible situations can enlarge the choice of methods guaranteed to work (C.39:4.3.5). Restricting what your generator can produce can remove a suitable method.

Suppose you can specify any nonempty subset of a finite range S and must choose one method before learning which situation will occur. For each of the finitely many methods you can supply, find its range of success R within S. A restriction to nonempty T works with that method exactly when `T ⊆ R`. Find **all the maximal ranges** without trying every subset. Keep the nonempty ranges that no other method’s range strictly contains. Each works as it stands. Every feasible T fits in one of them, since the family is finite. If only some restrictions can be imposed, find the maximal permitted subsets inside each range before comparing them.

To support one specified range T, try a method you have. Seek a case in T where it fails or a bound establishing success throughout T. Keep the method with the argument. When comparing many implicit ranges, an unresolved inclusion cannot justify discarding a method. Before losing access to a generator, compare the ranges for methods you can still build. A discarded range may now be maximal. If S describes existing conditions, excluding a case calls for evidence. See [§5](https://fpf.tools/B.5.MR:5) for a change in what the generator can supply.

##### B.5.MR:4.2.2 - Construct or select an abstraction

**Design the summary around the work it must support.** Start with what the recipient needs to conclude, decide or justify. To propose a summary, follow the argument or operation to where it uses a detail or combines several. Try keeping just the distinction, quantity or relation needed there. For a deadline check, read the rule for arrivals exactly at the cutoff. Try keeping just whether the arrival met that rule. Check other uses of the same details. A later change of deadline may require the arrival time after all.

**Check what can be recovered.** Check that at least one original fits the summary. Group together the originals that would give the same summary. Vary what it leaves open, including how the parts fit together. If two completions require different answers, find what the summary concealed. An exact answer can be recovered from the summary alone only if it is constant throughout each such group. If it is, any compatible original will give the answer. Show how to obtain the answer in time, for instance by computing it directly from the reported values. To choose an action it can suffice that the group admits one action that works throughout. For a recipient who must justify the choice, include the premises and reasoning or give access to them.

**Could I still make the change?** A design can remain admissible while the only way to reach it has disappeared. Compare the permitted changes from the same starting model. [Trace the updates](https://fpf.tools/C.37.MM:4.4) to see which alternatives you can still reach. If you must be free to revise again in any order, [compare what the editor must leave possible after every further revision](https://fpf.tools/C.37.MM.IE:4.1).

Apply §4.2 with the starting model as C and the abstraction as A. Include every new possibility A admits, even one with no counterpart in C. Try the omissions together. If either of two grounds alone entails the conclusion, removing each in turn from the original can hide what is lost by removing both. To repair a loss, take a newly admitted possibility that defeats the conclusion. Which earlier relation excluded it? Restore a justified restriction and check what else remains possible. Even if the chosen conclusion survives, which others no longer follow? Repeat the comparison for each receiving use.

**Which assertions could we leave out together?** Start with a feasible model. Suppose you can retain any selection of a finite list of assertions. All must hold in the starting model. Keep the subject, interpretation and background conditions fixed. For each completion of that background that defeats a required conclusion, which listed assertions does it violate? At least one of those assertions must stay. An empty list of violations shows that even retaining them all would not suffice.

Conversely, if a selection rules out every such completion, the conclusion follows. Every original completion still qualifies. Start with no assertions selected. To look for a defeating completion at any stage, take a required conclusion and try to satisfy its negation together with the background and the assertions retained so far. Check the other required conclusions if this one cannot fail. Branch on which one of the violated assertions to retain, following each choice until the conclusion holds or no choice remains. Every successful selection has to include a choice at each such fork. If no further defeating completion is found, establish that none exists before accepting the selection. Drop redundant assertions. Compare the resulting models by §4.2. The fewest written assertions need not leave the most answers open. See [§5.2](https://fpf.tools/B.5.MR:5.2).

If the action is still to be chosen, try the guarantee for each available action as the required conclusion. Compare the summaries that permit a choice. When all remaining completions look alike at the time of action, a different remedy for each would leave the chooser without instructions. If several actions must stay open, check their guarantees together.

Leaving a variable open does not establish that a result at one value holds at every newly admitted value. Wider claims need their subject grounds. Clearer wording with the same assertions leaves this order unchanged.

#### B.5.MR:4.3 - Read the levels of model abstraction and refinement

For one inquiry, first use §4.2 to find which models form a chain. Read **L0 → L4 as levels of model abstraction** and **L4 → L0 as levels of model refinement** along such a chain. Both names describe one order. A more concrete model preserves the earlier assertions and rules out an answer the more abstract model allowed. Abstracting a model or refining a model is the work of constructing or selecting the model on the chosen side of that comparison. The five names below indicate what has been specified. Two models with the same label can still differ in the answers they allow (§5.5).

**Carry the argument to another level.** From a result in one case, work back to the relations the reasoning actually used. Replace a local choice by any choice satisfying those relations and try deriving the result again. Identify which choices can vary separately, which must stay linked and which alternatives someone must be free to select or exclude. Use the derivation wherever it holds.

In each receiving discipline follow the proposed use back to its inputs and the operations on them. Match what each supplies and needs to the corresponding roles in the argument (B.5.4). Establish the relations there and interpret the result in the work of that discipline. To use a formal construction in practice, show how to obtain its inputs and carry out its operations.

To go back, release the local choices together. Try to derive the same conclusion for what the wider model admits. At a step that fails, can you replace the local premise with a relation that suffices wherever it holds? Establish the result under that condition and show how a practitioner could tell when to rely on it. If the result fails for an admitted case, narrow the claim or seek a weaker conclusion that survives. [Section 5.3](https://fpf.tools/B.5.MR:5.3) shows where a bound survives the loss of an exact answer.

| Level, from more abstract towards more concrete models | What the model specifies |
| --- | --- |
| L4, foundational | A formal or computational construction and the choices its own conditions permit. |
| L3, transdisciplinary | A principle interpreted across eligible disciplines. Bind it to the construction wherever that interpretation is warranted. |
| L2, disciplinary | A subject discipline and the professional method, constraints or interpretation used there. |
| L1, local | Conditions shared by a particular setting or recurrent local population. |
| L0, individual | The identity of the particular entity or occurrence being modeled. Its unobserved characteristics can remain open. |

**Use the levels when deciding what a result establishes.** Identifying an occurrence at L0 leaves open which assertions about it have evidence. Separate what was required or intended from what could be expected on the evidence available then. To establish what happened, obtain evidence of the event. To judge compliance, compare it with the rule then in force. Even a bound can settle compliance. To assess a guarantee for every application of an L2 rule, derive the result throughout its range or exhibit a permitted application that defeats it. For a probability claim test the promised probability (§4.1). A claim about how often the result was achieved calls for evidence about the eligible population and period. An argument about what follows from the rule also leaves its authorship open. C.39.QR:4.2–4.3 connects each claim to its grounds. See [§5.4](https://fpf.tools/B.5.MR:5.4).

Check each pair for one inquiry under §4.2. Establish which earlier assertions every remaining design or permitted performance satisfies. Show that at least one remains. If the step is strict, name an answer that can no longer be obtained. The same test applies to two models of one design or method, including when both are disciplinary models.

Do the refinements lie on one chain? From a shared model, different restrictions can leave the same number of answers without admitting the same ones. To show that neither branch refines the other, find in each a completion that violates an assertion of the other. An answer on each side that the other excludes suffices ([§5.5](https://fpf.tools/B.5.MR:5.5)). When answers agree, look for differences in how the models allow them to be obtained.

**At what level is the choice made?** A local model can establish that a disciplinary rule applies here. If the rule keeps its interpretation and the local model imposes no further constraint on the action, the action is still specified at L2. The fact of local adoption belongs to L1. Test the action separately from the scope of adoption. Selecting one permitted alternative can be a refinement. Dropping one of several simultaneous obligations can admit a previously forbidden performance. Several strict refinements can also occur within one named level ([§5.5](https://fpf.tools/B.5.MR:5.5)).

Distinguish what the method prescribes, the local conditions on its use and what someone did. Evidence that the work occurred and followed the rule must come from that performance. Two models of a system can also stand in strict refinement at the same physical scale. Moving to a constituent invokes the constructive relation under B.1. A change of composition scale gives a refinement claim only if the models can also be read for the same inquiry and pass §4.2. Use C.39.SA:4 if choosing which constituents and which model distinctions to keep is itself part of the work.

Core, DPFs and LPFs supply models that can participate in such comparisons. A publication or discipline does not itself have one abstraction level. Binding a parameter can refine a model in the same language. A richer language can express a model applicable to more situations. Compare the interpreted assertions for the inquiry.

For the same models, compare separately what the notation lets a reader compute or check (C.2.3 §4.3). A check can recognise each admitted choice while leaving the choice itself open (§5). To establish the setting in effect, check the configuration at the time in question. For a claim about who chose it, trace it to the instruction, default or change that put it into effect. Leave the attribution open if that history does not settle it.

#### B.5.MR:4.4 - Compare models of models by the same test

A metamodel states conditions on admissible models, such as which field or relation can occur and how it is interpreted. Conformance asks whether a particular model satisfies those conditions. Refinement **of a metamodel** compares two such sets of conditions for the same inquiry about admissible models. A model can conform to both editions. A model conforming to a metamodel and that metamodel conforming to higher-order construction rules gives two separate conformance judgements. C.37.MM helps keep their participants and governing editions recoverable when the models are passed on.

