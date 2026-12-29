---
chunk_kind: "child"
pattern_id: "B.5.QD"
pattern_title: "Develop a Question from a Result or Construction"
section_id: "B.5.QD:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD/B.5.QD__005_solution.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "B.5.QD — Develop a Question from a Result or Construction"
  - "B.5.QD:4 — Solution"
line_start: 55849
line_end: 55991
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

State the earlier question and what the work obtained. Identify the part that matters: a counterexample, an unresolved inference, a constructed object, a computational operation or a distinction the earlier description omitted.

**On failure**, locate its scope. A counterexample to a lemma can leave the conjecture open. A case meeting the conjecture’s premises but violating its conclusion refutes the conjecture itself. A program can fail even with a sound algorithm. If the scope is unclear, recover the argument (B.5.RA) or trace a changed premise (B.5.RR).

**On success**, recover the inputs, operation and conditions of use. Even if you needed only a grand total, the running totals can answer other questions (§5.3).

Keep independently supported results for the next construction or partial answer.

#### B.5.QD:4.2 - Find the relation that can change the question

Follow the result back to a dependency or forward to something you can now do.

If an inference lacks a step, ask for it. If an operation succeeds, where else would the same relation hold? When two cases look alike but need different answers, their difference suggests what to seek.

**What choice could have escaped every check?** Compare what practitioners can vary in their work with what the method lets them vary. Start where one practice can change a contribution the other takes as given. Who decided to hold it fixed?

* **Looking for another explanation?** Change that contribution. Which finding would change? Try to restore it by changing another contribution. Follow the effects through the other findings, including those you just restored. If all the findings stand, what would the two accounts explain or predict differently? Would that affect an answer or action? Can you still observe the difference?
* **Looking for another way to build something?** What does every available alteration preserve? Try changing that feature directly under the actual requirements. If you succeed, find the operation that imposed the restriction. Could you replace it? A feature shared by the examples might vary in the very next proposal. Check the generating rules.

**Can a hidden change reveal a missing operation?** Suppose the reports give totals for specified groups of quantities. For each quantity introduce one unknown change. Set the sum of changes within each reported group to zero. To investigate a particular missing total over unrestricted real quantities, set the sum over its group to one. Solve these simultaneous linear equations. Any change affecting that total could be scaled to give one, so inconsistency rules out all such changes under these assumptions. With restrictions on values, seek a nonzero difference allowed by the restrictions. Two possible arrangements with identical reports and different required totals establish that the reports cannot settle the question.

Now suppose each permitted operation adds the same amount to every member of one such group and leaves the rest alone. Use the hidden changes as weights on the quantities. Every operation changes the weighted total by the amount added times the sum of the weights in its group, hence by zero. A desired operation that changes this total requires another means. Look for a group whose weights do not sum to zero. Measuring it distinguishes the two arrangements. Allowing a nonzero uniform change on it breaks this particular restriction. Either result can leave other obstacles. The two lists of groups can differ. Check the cancellation for the list that governs each inference (§5.3).

Use variations that have a reason in the work. The following are common ways to construct them.

| What the work reveals | How to form the next question |
|---|---|
| A counterexample identifies a failed condition. | Ask which condition would support the needed conclusion, or which construction identifies the cases where it fails. |
| A successful construction produces more information than the first answer used. | Ask what further result can be obtained from that information and by which operation. |
| Different cases collapse to one description. | Ask what additional distinction determines the answer, or what bound remains possible without it. |
| An argument needs an unavailable intermediate result. | Ask for a lemma, witness or construction that supplies that step; state how it would be used. |
| A familiar operation becomes available in another setting. | Ask whether its required relations hold there and what receiving task it can serve. |

What does the variation preserve? A counterexample on a tree can refute a claim about all graphs. A theorem for trees needs a valid route back to *every* graph at issue to settle that claim. Otherwise leave it open. Pursue trees for their own interest if free to choose. If the broader answer was requested, say what remains due or agree on a different result.

Combine or repeat variations that expose a useful answer.

When requirements seem incompatible, use B.5.QD.CF to recover the conflicting premises. Could you change a means or representation and meet the same need? If the premises must stand, a proof of impossibility may suffice.

**What did I decide by asking the question this way?** Recover the rule that would make a method eligible. Derive a question on which two plausible rules require opposite answers. For substitutions, keep the tasks, means, deadlines and permitted adaptations fixed.

Take two methods, each known to serve its own task. The first cannot do the second job. Can the second method do the first job?

* **Matching.** If eligibility means that method and task carry the same label, the answer must be no. Each successful pair shares a label. The two pairs must carry different labels since the first method cannot do the second job.
* **Ranking.** If eligibility means reaching a minimum rating for each task on one common scale, the answer must be yes. The second method reaches a minimum the first misses, so it also clears the minimum for the first task.

Look for the missing answer in the work. A failure to find a method tells us little if the selection rule itself excluded it. A change of deadline can change eligibility. To refute a single ranking, find two tasks that require opposite strict rankings of the same methods. To refute matching, find a shared task and a task on which those methods differ. Either result can leave other rules in contention. Compare [three tasks](https://fpf.tools/B.5.QD:5). At review, screen out some impossible candidates while retaining every feasible one, or decide every case correctly. Suppose there are impossible candidates and the complete procedure finishes in time for review. It can do both jobs. Now require the screen earlier. If only the quick test can perform that screen correctly by the earlier deadline and only the complete procedure can decide every case, the two tasks require opposite rankings. If combining the tests, allow for the time spent on both when the first excludes nothing.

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

For example, suppose you can settle only whether P can do X. Starting at either no in the table leads you to ask about Q on Z or R on Y. Both checks would take too long.

| Method | Task X | Task Y | Task Z |
| --- | --- | --- | --- |
| P | ? | No | Yes |
| Q | No | Yes | ? |
| R | Yes | ? | Yes |

Matching predicts **yes**. Follow the links from P through Z to R and on to X. Ranking predicts **no**. Task Y puts P below Q, and even Q falls short of X.

Now suppose the service merely withheld Q for X and you have no other grounds for that no. Change it to a question mark. Rank P below Q below R. Set the minimum for Z at P’s rating and for Y at Q’s. You could set the minimum for X at R’s rating or lower it to P’s. Both choices fit the remaining evidence, yet they disagree about P on X. A no for P on X still rules out matching. A yes now leaves both rules possible.

To see what two tests together could establish, allow time to check both P and Q on X. Matching still requires P to qualify and Q to fail, since Q shares Y’s label and P cannot do Y. Ranking allows either answer for each method separately. But Q ranks above P. If P qualifies, ranking requires Q to qualify too. Start with P. After a no you can stop. After a yes, check Q. Either answer rules out one rule.

**Back to the choice of question.** Why was a method excluded? Its record might save a test. Who could settle a consequential doubt in time? Pass on which answers exclude which rules and why. Less time to test can change the best question. Less time to do the job can change which methods qualify. Recheck those premises.

##### B.5.QD:4.2.2 - What can I ask when everything works?

**Turn an operation into a way of asking.** Take a question you can settle. Choose something you can do to the subject. Ask *before* acting, “What would the answer be *after* that?” Now you have both a question and a way to investigate it.

*What do I treat alike? → What can I do to both? → What could I tell afterwards? → What would I need to know now to predict that? → What else could I do with that knowledge?*

**Find the distinction without guessing its name.** Where do you drop information? Recover two ways of reaching the same outcome. Choose an operation that uses something you left out. If only one start permits it, ask about feasibility. If both permit it, try it on both in thought, on a model or in the work. Where would a difference show before a correction hides it? In §5.2, letting time pass lets us investigate motion by reading position again.

**What if everything works separately?** Which jobs might draw on the same resource? If each unit can serve only once, vary the overlap while keeping the numbers available to each job fixed. Use up all the units that can serve one job. What can still be done alongside it? [Which two jobs should I try first](https://fpf.tools/C.29.1:4.4.1.3) if all I know are the counts?

If the answers must differ, the old account cannot predict both. If they can vary, compare the chance of the same answer after the same action. Two different readings alone could be chance variation. What could explain the divergence? Vary that while protecting the old answer. Where would a rival explanation predict otherwise (B.5.2)?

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

