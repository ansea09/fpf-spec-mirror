---
chunk_kind: "child"
pattern_id: "B.5.QD"
pattern_title: "Develop a Question from a Result or Construction"
section_id: "B.5.QD:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD/B.5.QD__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.QD — Develop a Question from a Result or Construction"
  - "B.5.QD:4 — Solution"
line_start: 56508
line_end: 56642
dependencies:
  - "B.5.MPC"
  - "B.5.RA"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.39"
  - "C.40"
  - "E.10.INT"
keywords:
---

### B.5.QD:4 - Solution

**Recover what changed → find the consequential dependency or new operation → formulate the question it opens → use a case, construction or argument to establish a useful point of entry → choose how to continue.**

Enter with the result that changed the inquiry. Reuse a known formulation or derivation when it supplies the needed step. Return to an earlier step if an attempted answer reveals that the question is ambiguous, underdetermined or more expensive than its use warrants.

#### B.5.QD:4.1 - Recover the contribution of the earlier work

State what the work obtained and recover the earlier question where you can. If the result came without one, inspect what it lets you distinguish or do (§4.2.2). Keep your proposed use separate from any claim about the original purpose. Identify the part that matters: a counterexample, an unresolved inference, a constructed object, a computational operation or a distinction the earlier description omitted.

**On failure**, locate its scope. A counterexample to a lemma can leave the conjecture open. A case meeting the conjecture’s premises but violating its conclusion refutes the conjecture itself. A program can fail even with a sound algorithm. If the scope is unclear, recover the argument (B.5.RA) or trace a changed premise (B.5.RR).

**On success**, recover the inputs, operation and conditions of use. Even if you needed only a grand total, the running totals can answer other questions (§5.3).

Keep independently supported results for the next construction or partial answer.

#### B.5.QD:4.2 - Find the relation that can change the question

Follow the result back to a dependency or forward to something you can now do.

If an inference lacks a step, ask for it. If an operation succeeds, where else would the same relation hold? When two cases look alike but need different answers, their difference suggests what to seek.

**What choice could have escaped every check?** Compare what practitioners can vary in their work with what the method lets them vary. Start where one practice can change a contribution the other takes as given. Who decided to hold it fixed?

* **Looking for another explanation?** Change that contribution. Which finding would change? Try to restore it by changing another contribution. Follow the effects through the other findings, including those you just restored. If all the findings stand, what would the two accounts explain or predict differently? Would that affect an answer or action? Can you still observe the difference?
* **Looking for another way to build something?** Find a feature the proposals so far have in common. Trace how each available operation affects it. Is it fixed by the way you generate proposals? Try changing the feature directly while keeping the outcome the recipient needs and respecting any rules that apply. If that works, look for the choice or combination of steps that kept the feature fixed and try replacing it. A new proposal may already vary a feature shared by your examples.

**Can a hidden change reveal a missing operation?** Suppose the reports give totals for specified groups of quantities. For each quantity introduce one unknown change. Set the sum of changes within each reported group to zero. To investigate a particular missing total over unrestricted real quantities, set the sum over its group to one. Solve these simultaneous linear equations. Any change affecting that total could be scaled to give one, so inconsistency rules out all such changes under these assumptions. With restrictions on values, seek a nonzero difference allowed by the restrictions. Two possible arrangements with identical reports and different required totals establish that the reports cannot settle the question.

Now suppose each permitted operation adds the same amount to every member of one such group and leaves the rest alone. Use the hidden changes as weights on the quantities. Every operation changes the weighted total by the amount added times the sum of the weights in its group, hence by zero. A desired operation that changes this total requires another means. Look for a group whose weights do not sum to zero. Measuring it distinguishes the two arrangements. Allowing a nonzero uniform change on it breaks this particular restriction. Either result can leave other obstacles.

**Can the reason no hidden change exists give us the operation?** For finitely many quantities and groups over the unrestricted reals, eliminate the unknown changes one at a time. Keep track of which multiples of the original equations you add or subtract. If elimination gives zero equal to a nonzero number, the equation for the wanted group must have entered with a nonzero multiplier. It alone had a nonzero right side. Scale the multipliers together until the wanted group has multiplier −1. On the left all terms cancel. So the remaining groups with their multipliers give exactly the wanted sum. Use the same combination on the reports. If the same groups can instead be changed by arbitrary signed amounts, add the corresponding multiplier throughout each group. The changes at each position add to one inside the wanted group and zero elsewhere, since those are its coefficients in the sum. If no contradiction arises, set free changes to zero and solve back for the others to obtain the hidden change.

The two lists of groups can differ. Work with the list governing each inference. Check whether the arithmetic and intermediate changes are allowed (§5.3).

Use variations that have a reason in the work. The following are common ways to construct them.

| What the work reveals | How to form the next question |
|---|---|
| A counterexample refutes the claim or a step in the argument. | Keep the premises the example satisfies. Follow the proposed inference to the first step it defeats. Ask what additional premise would justify that step, whether the job supplies it, or how to find the other cases where the step fails. |
| A successful construction produces more information than the first answer used. | Ask what further result can be obtained from that information and by which operation. |
| Different cases collapse to one description. | Ask what additional distinction determines the answer, or what bound remains possible without it. |
| An argument needs an unavailable intermediate result. | Ask for a lemma, witness or construction that supplies that step; state how it would be used. |
| A familiar operation becomes available in another setting. | Ask whether its required relations hold there and what receiving task it can serve. |

**What does the variation preserve?** When you restrict the question, a counterexample within the restriction can still refute the original universal claim. To infer that the claim holds, show how the argument covers every case left out. A result for trees alone may leave the question for all graphs open. If free to choose, you can pursue the restricted question for its own interest. If the broader answer was requested, say what remains due or agree on a different result.

Combine or repeat variations that expose a useful answer.

When the intended results and limits seem incompatible, even if every pair fits, use B.5.QD.CF to recover the conflicting premises. Could you change a means or representation and meet the same need? If the premises must stand, a proof of impossibility may suffice.

**What did I decide by asking the question this way?** Recover the rule that would make a method eligible. Derive a question on which two plausible rules require opposite answers. For substitutions, keep the tasks, means, deadlines and permitted adaptations fixed.

Take two methods, each known to serve its own task. The first cannot do the second job. Can the second method do the first job?

* **Matching.** If eligibility means that method and task carry the same label, the answer must be no. Each successful pair shares a label. The two pairs must carry different labels since the first method cannot do the second job.
* **Ranking.** If eligibility means reaching a minimum rating for each task on one common scale, the answer must be yes. The second method reaches a minimum the first misses, so it also clears the minimum for the first task.

Look for the missing answer in the work. A failure to find a method tells us little if the selection rule itself excluded it. A change of deadline can change eligibility. To refute a single ranking, find two tasks that require opposite strict rankings of the same methods. To refute matching, find a shared task and a task on which those methods differ. Either result can leave other rules in contention. Compare [three tasks](https://fpf.tools/B.5.QD:5). Keep the deadline for doing a job separate from the time available to find out who can do it. If a preliminary test can leave every candidate in play, allow for its cost as well as the complete procedure in that branch.

##### B.5.QD:4.2.1 - Which substitution should we investigate?

In §4.2 we chose two methods and supplied three answers. How would you find a revealing question in a longer, incomplete record? If you only need a way to do one job, a known suitable method may suffice. To choose a rule for future substitutions, look for a pairing on which the rival rules must disagree.

Make a table with one row per method and one column per task, using finite lists of both. Keep the means, deadlines and allowed adaptations for each job fixed. Enter **yes** or **no** where you can establish whether the method can do the job. Leave the rest open. If a matching service withheld a method because of its name, what evidence do you have about its suitability?

Suppose the known answers are all you have to go on and each further test settles just one yes or no under the same conditions. Can each rule in §4.2 account for the record? Choose labels, ratings and minima freely.

* **Labels.** For each known yes, link the method and task. Follow the links in either direction. All the methods and tasks you can reach from one starting point must share a label. A no within any such group rules out matching. Otherwise give each group its own label, including each isolated method or task.
* **Ratings.** For each task put every method with a no below every method with a yes. A chain that puts a method below itself rules out a single scale. Otherwise rank the methods from bottom to top, each time taking any remaining method with none still below it. Such a method exists because otherwise following predecessors on a finite list would revisit one and close a cycle. For each task set its minimum at the lowest rating known to suffice, or above all ratings if it has no known yes.

If a rule fails, the record already refutes it. Check any surviving rule against the work before relying on it.

**If both rules still fit**, look for a no with a yes in the same row and a yes in the same column. The first method can do another job. A second method can do the job the first cannot. Can the second method do both jobs? Look at the fourth corner of this rectangle. Matching predicts no and ranking predicts yes, by the argument in §4.2. The answer must still be open, since either answer rules out one proposal.

**If no such starting point exists**, mark every method and task with at least one yes. Imagine a yes wherever both are marked and a no everywhere else. This preserves every known answer. A conflicting no would have supplied the starting point. Both rules can produce this table. Give the marked items one label, unmarked methods a second and unmarked tasks a third. Or rate marked methods 1 and the rest 0, with minima of 1 for marked tasks and 2 for the rest. If this is how the work turns out, both rules survive every test. No order of questions about these pairs can guarantee a verdict from yes and no answers alone. The actual results could still settle the issue or tell you which method to use.

**When tests take time**, first ask what you could learn from one. For each pairing you can settle in time, try each possible answer in turn. Repeat the two checks above with that answer included. When one rule allows only yes and the other only no, settling this pairing rules out one of them. A disagreement between two particular assignments is weaker. Other assignments might agree.

If one test cannot guarantee a distinction, could several do it together? Try a first test in thought. For each possible answer that leaves both rules in play, add that answer to the table and try the tests you could still complete. Continue until a rule fails or you run out of tests or time. You can choose a different second test for each answer. For a guarantee, keep a plan that rules out at least one proposal in time on every branch (C.39:4.3.4.1).

See §5 for a choice between one test and a second test chosen after the first reply.

**Back to the choice of question.** Why was a method excluded? Its record might save a test. Who could settle a consequential doubt in time? Pass on which answers exclude which rules and why. Less time to test can change the best question. Less time to do the job can change which methods qualify. Recheck those premises.

##### B.5.QD:4.2.2 - What can I ask when everything works?

**Turn an operation into a way of asking.** Start with a question you can settle. If you have only a new operation, follow one permitted input through it. Find something its result lets you establish and make that your question. Look for a change you could make to the subject before using the operation again. Ask *before* acting, “What would the answer be *after* that?” Now you have both a question and a way to investigate it.

*What do I treat alike? → What can I do to both? → What could I tell afterwards? → What would I need to know now to predict that? → What else could I do with that knowledge?*

**Find the distinction without guessing its name.** Where do you drop information? Try changing an input the answer omits. If the answer changes, trace which other contribution might offset that change (§4.2). With two ways to reach the same outcome, look for an available operation whose inputs differ between them. If only one start permits it, ask about feasibility. If both permit it, try it on both in thought, on a model or in the work. Where would a difference show before a correction hides it? In §5.2, letting time pass lets us investigate motion by reading position again.

**What if everything works separately?** Which jobs might draw on the same resource? If each unit can serve only once, vary the overlap while keeping the numbers available to each job fixed. Try a permitted assignment to the first job on paper. Cross off the units it takes from the other jobs’ lists. Check whether the rest can still be assigned together. Compare reserving every eligible unit for the first job with reserving just what it needs, where both are allowed. If a needed unit has gone to the first job, try assigning that job a different unit. To rule out a joint assignment, show why every permitted selection for the first job leaves the rest unable to finish together. If each place needs a distinct unit with one specified feature and several places may require the same feature, [which two features could you combine in one request](https://fpf.tools/C.29.1:4.4.1.3) to see whether separate counts suffice?

If the answers must differ, the old account cannot predict both. If several responses are possible, first compare which responses each start allows under the same action. With probability models, choose an observable event, such as a reading above a threshold, and compare its probabilities. Try a limit used in the work, or vary the threshold and compare the probabilities of exceeding it. If the order of several responses matters, compare the chances of those sequences too. Two different readings alone could be chance variation. What could explain the divergence? Vary that while protecting the old answer. Where would a rival explanation predict otherwise (B.5.2)?

**Will asking spoil my next question?** A test can work before you know why. To infer the earlier condition, justify how the response depends on it. To compare two interventions, [recover what the second needs](https://fpf.tools/C.39:4.3.4.3). Otherwise you may learn only how the second works *after the first*. That can itself be worth asking.

**Still no difference?** Which earlier action could change the new answer? Build a longer experiment backwards. Agreement can last several steps. An unavailable trial, a missing observation or chance variation can leave the comparison open ([C.40 §4.2](https://fpf.tools/C.40:4.2)).

**When to change the repertoire.** Suppose that at every reachable stage the answers you keep settle which operations are possible and what those answers will be after each permitted operation. Then they settle the same things after any finite sequence, one step at a time. To discover a difference they hide, seek a new observation or an operation outside that repertoire. Ask [what another school can do](https://fpf.tools/C.39.SMS:4.3).

For a finite model with one outcome per available action, [split groups by where a step leads](https://fpf.tools/C.40:4.12.1). For each split keep the action and the question that separated the outcomes. Follow them back to a familiar observation or a difference in what you can do. This gives the experiment, provided you can tell which actions are possible. With a large or incomplete model, try a promising dependence directly. Incompatible predictions can settle insufficiency. Unsuccessful trials alone leave other possibilities open.

#### B.5.QD:4.3 - Give the question an answer form

State what you want to explain, build, bound or rule out. What can vary? Which premises matter? When failure of the construction matters too, ask for either a solution or an obstruction. Derive a condition every solution must satisfy, then see whether a failed step lets you recover a violation of that condition. To claim the procedure decides the question, establish termination and one of those two results on every permitted input.

A procedure that can run forever suggests “When does it stop?” or “Which one will always stop?” A failed answer can leave a good question.

Give the person, AI agent or group a start at the first missing contribution. For a physical calculation this could be the model, computation or interpretation for action (B.5.MPC).

#### B.5.QD:4.4 - Find an entry that reveals what the question requires

Try a change that exposes a dependency. If two situations fit the description but give different answers, what would distinguish them? What holds either way? A success can reveal a reusable relation. A failure can expose a missing premise, conflict or operation.

Use a general argument directly when it settles the issue. One counterexample can defeat a universal claim. A hypothetical case can separate explanations. To decide what happened, seek evidence from that occurrence. Check the model before extending a conclusion to a physical system.

#### B.5.QD:4.5 - Choose an attainable inquiry

Which answer would settle an outstanding question or change how you proceed? A bound, conditional result, witness or lemma may suffice. Weigh its contribution to the larger question against the cost of obtaining it, including any learning or help (C.11.DUA).

A question can open other inquiries before its eventual use is known. E.10.INT distinguishes this interest from novelty and local scores. [C.40 §4.6](https://fpf.tools/C.40:4.6) develops tasks and solutions together. Keep promising alternatives.

Pursue the question from the entry you found. Reopen the dependency if it changes. In open research, a better prospect can justify switching. Finish an assigned result or agree on a change with whoever can decide it. State what remains open.

#### B.5.QD:4.6 - Separate question recognition from answer assurance

One counterexample or a useful new operation can reveal an opening.

Judge the question by its meaning, promise and feasible start. Judge the answer on its own grounds. A conjecture, proof, simulation and observation support different claims. Where assurance matters, use the relevant subject methods and B.3.

Reuse a question while its purpose and conditions hold. Revisit it when the result changes the premises, means or scope. A sufficient answer can end the work or suggest another question.

