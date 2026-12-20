---
chunk_kind: "child"
pattern_id: "B.5.QD"
pattern_title: "Develop a Question from a Result or Construction"
section_id: "B.5.QD:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD/B.5.QD__005_solution.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "B.5.QD — Develop a Question from a Result or Construction"
  - "B.5.QD:4 — Solution"
line_start: 52638
line_end: 52767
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

For a failure, locate its scope. A counterexample to a lemma can expose a defect in one argument while leaving the main conjecture undecided. A counterexample satisfying the main conjecture's premises refutes that conjecture. A program's failure on a case may instead concern its implementation. Recover the relevant reasoning under B.5.RA or B.5.RR when this difference is unclear.

For a success, recover what can be done with the result. Explain its inputs, output and application conditions. A computation that produces cumulative totals, for example, may provide a way to answer many interval questions. Its reusable contribution is the relation between those totals and the intervals.

Keep independently supported results available. They can supply the construction, limiting case or partial answer for the next question.

#### B.5.QD:4.2 - Find the relation that can change the question

Follow the earlier result back to a consequential dependency, or forward to an operation it enables.

If a description gives the same information for cases that need different answers, construct two such cases. Their difference identifies information a stronger question may need. If an inference depends on an unproved step, state the missing step as a possible question. If an operation succeeds, ask which other inputs, outputs or combinations preserve its useful relation.

Use variations that have a reason in the work. The following are common ways to construct them.

| What the work reveals | How to form the next question |
|---|---|
| A counterexample identifies a failed condition. | Ask which condition would support the needed conclusion, or which construction identifies the cases where it fails. |
| A successful construction produces more information than the first answer used. | Ask what further result can be obtained from that information and by which operation. |
| Different cases collapse to one description. | Ask what additional distinction determines the answer, or what bound remains possible without it. |
| An argument needs an unavailable intermediate result. | Ask for a lemma, witness or construction that supplies that step; state how it would be used. |
| A familiar operation becomes available in another setting. | Ask whether its required relations hold there and what receiving task it can serve. |

Ask what the variation preserves for the earlier question. A counterexample on a tree can refute a claim about all graphs. A theorem for trees can settle a request about all graphs if a valid reduction carries its conclusion back to every graph at issue. Without such a connection, keep the broader claim open. When research direction is yours to choose, you can pursue the tree question for its own mathematical interest. When the broader answer was requested, identify what remains due or obtain agreement to a different result.

These variations can be combined or repeated. Their purpose is to expose a useful answer.

When requirements appear incompatible, B.5.QD.CF recovers the premises producing the conflict and asks what other construction could satisfy the retained need. It distinguishes changing an assumed means or representation from changing a requirement, and can return a useful impossibility when the conditions must remain.

**What did I decide by asking the question this way?** Which replacement would you accept or rule out without checking? Why? Can each method do the other’s job? Try both directions. If you would permit both exchanges or rule out both, could one method do both jobs and the other just one? If you always choose the higher rating, what useful ability could you lose? Look for a substitution on which two plausible rules give opposite answers. What would you do differently depending on the answer?

**Example of developing a question about how to choose methods.** You know a method that serves one task and a second method that serves another. You have established why the first method cannot do the second job. Can the second method do the first job? Try two conjectures about which methods can serve which tasks. Keep the tasks, means and permitted adaptations fixed.

* *Which kind does the task call for?* Give each method and each task one label. Suppose a method can do a job exactly when the labels match. Methods that share a task can then do all the same jobs. This rule predicts **no**. The two successful pairs need different labels, or the first method would also suit the second task.
* *How much can the method do?* Rank all the methods on one scale. Suppose a method can do a job exactly when its rating reaches the task’s minimum. This rule predicts **yes**. The second method reaches a minimum the first misses, so it clears the first task’s minimum too.

For instance, you are designing a portable instrument from a finite kit. You may add modules but cannot remove or replace any already chosen. The first task is to rule out some impossible selections while keeping every one you can complete. What could no addition put right? Excess mass. A quick check of the mass so far lets you discard selections over the limit.

The second task is to decide for any selection whether you can complete the design. Consider two selections of the same mass, both within the limit. You can finish the first. The second still needs a compulsory module heavier than the remaining mass allowance. The quick check gives the same answer for both.

Suppose you can check all possible completions against all the design limits in the time available. Can this exhaustive test also do the first job? Yes. Discard a selection when no completion works. Matching one label would have hidden this use.

Now add a third task. Do the same preliminary screening under a deadline only the quick check can meet. Each method can do a job the other cannot. Each would have to rank above the other. To speed up the second task, try the mass check first. Examine the possible completions of every selection still in doubt. Does the time saved on rejected selections cover the cost of weighing every selection? Will you finish on time even when the quick check rules nothing out?

**What carries over.** Test the disputed substitution on its merits. What can the method deliver, for whom and at what cost? One failed attempt can leave that question open. A result can rule out one conjecture while leaving the other to be tested elsewhere. If one method serves both tasks, what gives it that advantage? If each does something the other cannot and you need both contributions, how could you combine them?

##### B.5.QD:4.2.1 - Which substitution should we investigate?

In §4.2 we chose two methods and supplied three answers. How would you find a revealing question in a longer, incomplete record? If you only need a way to do one job, a known suitable method may suffice. To choose a rule for future substitutions, look for a pairing on which the rival rules must disagree.

Make a table with one row per method and one column per task, using finite lists of both. Keep the means, deadlines and allowed adaptations for each job fixed. Enter **yes** or **no** where you can establish whether the method can do the job. Leave the rest open. If a matching service withheld a method because of its name, what evidence do you have about its suitability?

Suppose the known answers are all you have to go on and each further test settles just one yes or no under the same conditions. Can each rule in §4.2 account for the record? Choose labels, ratings and minima freely.

* **Labels.** For each known yes, link the method and task. Follow the links in either direction. All the methods and tasks you can reach from one starting point must share a label. A no within any such group rules out matching. Otherwise give each group its own label, including each isolated method or task.
* **Ratings.** For each task put every method with a no below every method with a yes. A chain that puts a method below itself rules out a single scale. Otherwise rank the methods from bottom to top, each time taking any remaining method with none still below it. For each task set its minimum at the lowest rating known to suffice, or above all ratings if it has no known yes.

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

**Back to the choice of question.** Check how the earlier work established the answers your prediction depends on. A record showing why a method was excluded may save you a test. If the answer could still change the decision, find out who can establish it in time. Pass on which alternatives the result excludes and why. A tighter deadline for testing can change which question a successor should ask. A tighter deadline for doing the job can change which methods qualify. Recheck the affected answers before using them to choose a test.

#### B.5.QD:4.3 - Give the question an answer form

Say what would answer the question: for example, a construction, an explanatory relation, a bound, a counterexample or a condition under which an operation works. State the objects, allowed changes and premises that can alter the answer.

Connect that answer to its possible use. “Find a partition” and “return a partition or an odd-cycle witness” make different contributions: the second also explains failure. “Predict the position” and “bound the reachable positions” may serve the decision at different effort.

Separate a proposed answer from the question. “Does this procedure always terminate on finite inputs?” remains a useful question when the proposed positive answer is false. The failing case can open the question of a termination condition or another procedure.

If a question combines several missing contributions, make the dependency visible. For a physical calculation, you may first need a model that determines a quantity, then a computation of that model, then an interpretation for action. B.5.MPC coordinates those contributions. Name the first unresolved connection so a person, AI agent or group can work on it using the available subject knowledge and tools.

#### B.5.QD:4.4 - Find an entry that reveals what the question requires

Choose an entry that exposes what must be done. A small case is useful when changing one condition reveals an obstruction or a lost distinction. If the relevant dependence already follows from an argument or a construction over arbitrary admissible inputs, use that reasoning directly. To distinguish two possible explanations of an occurrence, seek grounds about that occurrence. A new hypothetical case can show how the explanations differ.

Use the result to improve the question. A successful case can expose a reusable relation. A failed case can identify a missing premise, an incompatible demand or an operation to be developed. If two admissible cases give different answers from the same supplied information, ask for the missing distinction or a result valid for both.

A case establishes its result. A broader mathematical claim needs its derivation, and applying a physical model needs the relevant physical basis. The question can be useful before those answers are established: the first attempt should make the next contribution more identifiable.

Begin with available reasoning and information. Obtain further evidence only when its possible answers can change the useful inquiry enough to justify the effort under C.11.DUA. An existing bound or conditional answer may settle the use.

#### B.5.QD:4.5 - Choose an attainable inquiry

Compare the few questions that remain candidates. Ask what each answer would enable and where work could begin with the available capabilities, collaborators and resources. Include the cost of learning or obtaining a missing operation when it affects the choice.

A worthwhile first question may be narrower than the eventual aim: establish a limiting case, find one witness, recover a missing lemma or test a proposed connection. Explain how that result would contribute to the larger question. If the contribution is available, use it and select the next unresolved step.

E.10.INT helps distinguish useful interest from novelty, surprise or a local scoring heuristic. A question can be worth pursuing because it opens further constructions, changes what can be explained or makes another question approachable. Its eventual practical destination may remain unknown. When problems and ways of solving them must develop together, use C.40; retain a promising alternative when its prospective use justifies doing so.

Continue with the chosen question, the contribution that makes it attainable and the dependency it is meant to resolve. Stop when the requested result is in hand. In an open inquiry, a better use of the available effort can justify changing direction. For a fixed assignment, a reason to stop investigating identifies a limit on the answer unless the work already meets the assignment or its holder has changed it.

#### B.5.QD:4.6 - Separate question recognition from answer assurance

Recognize the opening from a changed possibility of inquiry. One worked counterexample or a useful new operation can be sufficient to begin developing the question.

Judge the question by whether it has a recoverable meaning, a possible contribution and a workable point of entry. Judge its proposed answer by the claim it makes. A conjecture, a proven relation, a simulated result and an observed physical effect support different uses. Apply their subject Methods and B.3 when the receiving use needs that assurance.

Reuse the question while its purpose and conditions remain applicable. Reopen it when a result changes its premises, available operations, attainable scope or intended use. A solved question can open another valuable one; an adequate answer can also end the present work.

