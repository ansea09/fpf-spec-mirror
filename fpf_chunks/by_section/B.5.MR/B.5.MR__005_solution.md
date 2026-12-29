---
chunk_kind: "child"
pattern_id: "B.5.MR"
pattern_title: "Compare Models by Refinement and Abstraction"
section_id: "B.5.MR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MR/B.5.MR__005_solution.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "B.5.MR — Compare Models by Refinement and Abstraction"
  - "B.5.MR:4 — Solution"
line_start: 55204
line_end: 55291
dependencies:
  - "B.1"
  - "B.5.FM"
  - "B.5.TC"
  - "C.2.1"
  - "C.37.MM"
keywords:
---

### B.5.MR:4 - Solution

Begin with one question that both models answer. Which designs, executions or other alternatives does each model admit? To refine a model, choose something it leaves open. Show that at least one alternative remains and that every remaining alternative satisfies the earlier assertions under the chosen interpretation. To abstract a model, decide what to leave open and apply the same test with the starting model on the concrete side. The answers tell you whether the difference is strict and which conclusions still hold.

#### B.5.MR:4.1 - Recover the assertions and the answers left open

Identify the modeled entity or the range of candidate applications left open, the inquiry, and the conditions under which each answer will be read. Keep the force of the claims explicit when it matters. Permitted values, predicted values and observed values answer different questions. For a claim-bearing model recover its content, EntityOfConcern and effective interpretation under C.2.1. For a physical model establish which observations on it warrant which inference about the target. PHY.1 in Physical Thinking gives the similarity conditions for transferring a selected observable across changes of scale or operating conditions.

Recover what the model asserts about the participants: which quantities may vary, which relationships must hold, which designs qualify or which performances a Method permits. The relevant subject Method supplies their types and grounds. A stated condition may be an assertion of the model or an assumption under which it applies; distinguish these when they change the answer. If the expression leaves its assertion unrecoverable, use F.19 before treating it as a model at a higher abstraction level.

A **completion** is one way of settling what the model leaves open for this inquiry while satisfying its assertions. A candidate design, a possible behavior or a structure satisfying stated axioms can serve as a completion. The inquiry determines what answer can be read from it. Several different designs can give the same answer. A completion need not have been observed, built or authorized for use. Two models may allow the same outcomes yet assign them different probabilities. To preserve a lower bound on the chance of an outcome, check that every remaining distribution meets it under the same conditions. If the use requires the exact probability fixed by the earlier model, or the new model must refine it, preserve that value. A range of probabilities can still preserve a lower bound.

#### B.5.MR:4.2 - Test preservation and strictness

Identify the completions each model admits. Call the proposed refined model C and the model whose assertions it must preserve A. When their languages or detail differ, explain how every completion of C is read in the terms used for A's answer, and why that reading serves the inquiry. Test that a completion of C exists and that each completion of C, so read, satisfies A's assertions. When these tests hold, **C refines A**, and **A is an abstraction of C**, for this inquiry and interpretation. The two names give converse directions of the same comparison.

This relation includes equivalent answers. To establish **strict refinement**, also identify an answer admitted by A that no completion of C can produce. Only with this strict difference call C **more concrete** than A and A **more abstract** than C. Show a surviving completion of C so that exclusion cannot be attributed to inconsistent assertions. See [§5](https://fpf.tools/B.5.MR:5) for a strict change that leaves a guarantee intact.

If a model admits no completion, examine which assertions make it infeasible. If both models admit none, neither supplies a feasible answer. When each admits at least one completion, equal sets of observable answers establish agreement for this inquiry. If each admits an answer the other excludes, the models are incomparable by refinement. They may still share answers. If they share none, their assertions conflict under the common reading. When feasibility or the correspondence is unknown, identify what would settle it.

To express the order, write **C ⪯ A** for “C refines A”. In a common interpretation, let S(M) be the nonempty set of completions satisfying model M. Then C ⪯ A exactly when S(C) ⊆ S(A). On model descriptions this is a preorder: distinct descriptions can preserve one another. On the distinct sets of completions it is a partial order by inclusion. Reading it in reverse gives abstraction. A proper inclusion can still leave all the inquiry’s answers available. For a strict step *for that inquiry*, identify an answer the restriction removes.

Within a chain of models that pass the feasibility and preservation tests under a common interpretation, models that admit the same answers share a level for this inquiry. On different branches, models can give the same answer and impose incompatible constraints. Test preservation separately for the pair in question. A different inquiry can distinguish models the first one treated alike. Before composing comparisons across languages, establish how their interpretations compose.

**Can we refine the parts separately?** Suppose the whole admits exactly the combinations satisfying the parts’ assertions and the [conditions linking them](https://fpf.tools/C.37.MM:4.2). If each part preserves its earlier assertions and the links are unchanged, every new combination still qualifies. There may be none. Exhibit a joint completion. Recheck the whole if the links change or if a rule compares the alternatives to select one. Removing a competitor can change the selection.

A claim of greater accuracy needs a reference and an error criterion. A bound can establish accuracy against a mathematical reference. For a claim about accuracy on an actual system, use observations under the relevant conditions. Refinement alone supplies neither empirical accuracy nor evidence of actual performance.

##### B.5.MR:4.2.1 - Refine a model for a further decision

Choose a value, design decision or permitted performance the next decision needs settled. Obtain grounds for binding it and apply §4.2. An added assertion may already follow. If the new model admits a previously excluded answer or contradicts an earlier assertion, reconsider the claim of refinement.

**What do we need to find out?** Keep the earlier answer fixed. For an exact answer, look for two completions giving different answers to the next question. To choose one action, can you find, for every candidate action, a completion that would defeat it? If so, no action will work throughout, even if each pair of completions allows some common action. Which further assertion would rule out the difficulty? Find out who can establish it for the relevant occasion. If it is a constraint you can impose, check what still qualifies after imposing it. A prescription and evidence of its fulfilment can settle different questions ([§5.1](https://fpf.tools/B.5.MR:5.1)).

**Which restriction would let us offer a method?** Keep the success criterion fixed. Narrowing the range of possible situations can enlarge the choice of methods guaranteed to work (C.39:4.3.5). Restricting what your generator can produce can remove a suitable method.

Suppose you can specify any nonempty subset of a finite range S and must choose one method before learning which situation will occur. For each of the finitely many methods you can supply, find its range of success R within S. A restriction to nonempty T works with that method exactly when `T ⊆ R`. Find **all the maximal ranges** without trying every subset. Keep the nonempty ranges that no other method’s range strictly contains. Each works as it stands. Every feasible T fits in one of them, since the family is finite. If only some restrictions can be imposed, find the maximal permitted subsets inside each range before comparing them.

To support one specified range T, try a method you have. Seek a case in T where it fails or a bound establishing success throughout T. Keep the method with the argument. When comparing many implicit ranges, an unresolved inclusion cannot justify discarding a method. Before losing access to a generator, compare the ranges for methods you can still build. A discarded range may now be maximal. If S describes existing conditions, excluding a case calls for evidence. See [§5](https://fpf.tools/B.5.MR:5) for a change in what the generator can supply.

##### B.5.MR:4.2.2 - Construct or select an abstraction

Which conclusion, choice and grounds must remain available? Hold the proposed summary fixed and vary everything it leaves open, including how the parts fit together. If two completions require different answers, find what the summary concealed. An exact answer can be recovered from the summary alone only if it is constant throughout each such group. If it is, assign that answer to the group. For actual use, how can the recipient obtain it from the summary in time? To choose an action it can suffice that the group admits one action that works throughout. To justify the choice, preserve the premises from which that guarantee follows.

**Could I still make the change?** A design can remain admissible while the only way to reach it has disappeared. Compare the permitted changes from the same starting model. [Trace the updates](https://fpf.tools/C.37.MM:4.4) to see which alternatives you can still reach. If you must be free to revise again in any order, [compare what the editor must leave possible after every further revision](https://fpf.tools/C.37.MM.IE:4.1).

Apply §4.2 with the starting model as C and the abstraction as A. Include every new possibility A admits, even one with no counterpart in C. Try the omissions together. If either of two grounds alone entails the conclusion, removing each in turn from the original can hide what is lost by removing both. To repair a loss, take a newly admitted possibility that defeats the conclusion. Which earlier relation excluded it? Restore a justified restriction and check what else remains possible. Even if the chosen conclusion survives, which others no longer follow? Repeat the comparison for each receiving use.

**Which assertions could we leave out together?** Start with a feasible model. Suppose you can retain any selection of a finite list of assertions. All must hold in the starting model. Keep the subject, interpretation and background conditions fixed. For each completion of that background that defeats a required conclusion, which listed assertions does it violate? At least one of those assertions must stay. An empty list of violations shows that even retaining them all would not suffice.

Conversely, if a selection rules out every such completion, the conclusion follows. Every original completion still qualifies. Start with no assertions selected. To look for a defeating completion at any stage, take a required conclusion and try to satisfy its negation together with the background and the assertions retained so far. Check the other required conclusions if this one cannot fail. Branch on which one of the violated assertions to retain, following each choice until the conclusion holds or no choice remains. Every successful selection has to include a choice at each such fork. If no further defeating completion is found, establish that none exists before accepting the selection. Drop redundant assertions. Compare the resulting models by §4.2. The fewest written assertions need not leave the most answers open. See [§5.2](https://fpf.tools/B.5.MR:5.2).

If the action is still to be chosen, try the guarantee for each available action as the required conclusion. Compare the summaries that permit a choice. When all remaining completions look alike at the time of action, a different remedy for each would leave the chooser without instructions. If several actions must stay open, check their guarantees together.

Leaving a variable open does not establish that a result at one value holds at every newly admitted value. Wider claims need their subject grounds. Clearer wording with the same assertions leaves this order unchanged.

#### B.5.MR:4.3 - Read the levels of model abstraction and refinement

Read **L0 → L4 as levels of model abstraction** and **L4 → L0 as levels of model refinement**. Both names describe one order. A more concrete model preserves the earlier assertions and rules out an answer the more abstract model allowed. Abstracting a model or refining a model is the work of constructing or selecting the model on the chosen side of that comparison. In a chain of applications the five names below identify what each model specifies.

**What survives a change of level?** Start from a result for an arbitrary admissible case. Find the relations the argument actually uses. Which choices may vary? Which must stay linked? Which alternatives must someone be free to select or exclude? In each receiving discipline identify the things and operations that play those roles. Establish the required relations there and interpret the result in the work of that discipline. To use a formal construction in practice, show how to obtain its inputs and carry out its operations.

To go back, release the local choices together. Try to derive the same conclusion for what the wider model admits. At a step that fails, can you replace the local premise with a relation that suffices wherever it holds? Establish the result under that condition and show how a practitioner could tell when to rely on it. If the result fails for an admitted case, narrow the claim or seek a weaker conclusion that survives. [Section 5.3](https://fpf.tools/B.5.MR:5.3) shows where a bound survives the loss of an exact answer.

| Level, from more abstract towards more concrete models | What the model specifies |
| --- | --- |
| L4, foundational | A formal or computational construction and the choices its own conditions permit. |
| L3, transdisciplinary | A principle interpreted across eligible disciplines. Bind it to the construction wherever that interpretation is warranted. |
| L2, disciplinary | A subject discipline and the professional method, constraints or interpretation used there. |
| L1, local | Conditions shared by a particular setting or recurrent local population. |
| L0, individual | The identity of the particular entity or occurrence being modeled. Its unobserved characteristics can remain open. |

**Use the levels when deciding what a result establishes.** Identifying an occurrence at L0 leaves open which assertions about it have evidence. Separate what was required or intended from what could be expected on the evidence available then. To establish what happened, obtain evidence of the event in relation to the requirement in force. Even a bound can settle compliance. To assess a guarantee for every application of an L2 rule, derive the result throughout its range or exhibit a permitted application that defeats it. For a probability claim test the promised probability (§4.1). A claim about how often the result was achieved calls for evidence about the eligible population and period. An argument about what follows from the rule also leaves its authorship open. C.39.QR:4.2–4.3 connects each claim to its grounds. See [§5.4](https://fpf.tools/B.5.MR:5.4).

Check each pair for one inquiry under §4.2. Establish which earlier assertions every remaining design or permitted performance satisfies. Show that at least one remains. If the step is strict, name an answer that can no longer be obtained. The same test applies to two models of one design or method, including when both are disciplinary models.

Do the refinements lie on one chain? From a shared model, different restrictions can leave the same number of answers without admitting the same ones. To show that neither branch refines the other, find in each a completion that violates an assertion of the other. An answer on each side that the other excludes suffices ([§5.5](https://fpf.tools/B.5.MR:5.5)). When answers agree, look for differences in how the models allow them to be obtained.

**At what level is the choice made?** A local model can establish that a disciplinary rule applies here. If the rule keeps its interpretation and the local model imposes no further constraint on the action, the action is still specified at L2. The fact of local adoption belongs to L1. Test the action separately from the scope of adoption. Selecting one permitted alternative can be a refinement. Dropping one of several simultaneous obligations can admit a previously forbidden performance. Several strict refinements can also occur within one named level ([§5.5](https://fpf.tools/B.5.MR:5.5)).

Distinguish what the method prescribes, the local conditions on its use and what someone did. Evidence that the work occurred and followed the rule must come from that performance. Two models of a system can also stand in strict refinement at the same physical scale. Moving to a constituent invokes the constructive relation under B.1. A change of composition scale gives a refinement claim only if the models can also be read for the same inquiry and pass §4.2. Use C.39.SA:4 if choosing which constituents and which model distinctions to keep is itself part of the work.

Core, DPFs and LPFs supply models that can participate in such comparisons. A publication or discipline does not itself have one abstraction level. Binding a parameter can refine a model without changing its language; changing professional vocabulary can preserve all its admitted answers. A richer representation language can also express a model applicable to more situations. Compare the interpreted assertions for the inquiry.

#### B.5.MR:4.4 - Compare models of models by the same test

A metamodel states conditions on admissible models, such as which field or relation can occur and how it is interpreted. Conformance asks whether a particular model satisfies those conditions. Refinement **of a metamodel** compares two such sets of conditions for the same inquiry about admissible models. A model can conform to both editions. A model conforming to a metamodel and that metamodel conforming to higher-order construction rules gives two separate conformance judgements. C.37.MM helps keep their participants and governing editions recoverable when the models are passed on.

