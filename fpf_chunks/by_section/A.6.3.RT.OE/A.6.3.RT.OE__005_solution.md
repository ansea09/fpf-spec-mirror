---
chunk_kind: "child"
pattern_id: "A.6.3.RT.OE"
pattern_title: "Construct an Operative Expression"
section_id: "A.6.3.RT.OE:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.RT.OE/A.6.3.RT.OE__005_solution.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "A.6.3.RT.OE — Construct an Operative Expression"
  - "A.6.3.RT.OE:4 — Solution"
line_start: 21245
line_end: 21450
dependencies:
  - "A.6.3.RT"
  - "B.5.RA"
  - "B.5.RC"
  - "B.5.RR"
  - "B.5.WN"
  - "C.2.8"
  - "C.37"
  - "E.5.2"
keywords:
---

### A.6.3.RT.OE:4 - Solution

Recover the next operation, prepare its participating parts under an available representation language, arrange them around the relation the operation needs, and try that operation. Use its success or failure to keep or repair the expression.

**Recover the operation → identify participating parts → expose their relation → check interpretation → perform the operation → retain the usable expression.**

Construction and use may alternate. A partial expression can be sufficient to obtain the next part; a finished result need not exist before the expression is made.

#### A.6.3.RT.OE:4.1 - Recover the operation and the available content

State what the practitioner should do with the expression and what result would count as useful. “Understand the diagram” is insufficient when the work is to compare two paths, substitute a quantity, identify a shared prerequisite or enter a phrase at the right time.

Recover the givens, constraints, unknowns and partial construction used by that operation. Keep their status visible when it matters: a given equality, a provisional correspondence and a result just derived support different next steps.

Use the subject Method to recover an absent operation or premise. B.5.RC and B.5.RA can help recover a construction or argument. An expression can expose the missing contribution and provide a useful stopping point.

**Recover a choice hidden in an expression.** Start with what the words, marks or gestures say. Are you looking at an observation, a question, a proposal, an instruction? What would count as answering the question or acting on the instruction? Look for what has to stay the same across the cases and what you can choose afresh. A single word can settle that question for several later sentences. An earlier choice can still be in force when its name drops out.

Try to make two readings disagree. What could be true on one and false on the other? Use the rest of the expression and the practice in which it was made to decide between them. If both readings support the step you need, take it. If the next step depends on the difference, recover the missing choice or give the answers separately.

**Example of recovering an operation from scope.** I wrote “A method works for every task.” Do I mean that one method works for them all, or may the choice vary by task? Suppose there are just two tasks. The first can use only A and the second only B. Each has a method, but testing A and B in turn rules out both as common methods. To seek a common method in a larger collection, I can list the methods that work for the first task and strike out any that fail a later one. If each task gets its own choice, I can stop on finding one suitable method for that task.

**Back to the expression.** Which choice spans several cases? Show where it is made and where it can change. Try the operation again on a case where the readings would produce different decisions. Keep what the expression settles distinct from the procedure you devised to answer it.

**Who has to tell the cases apart?** When an expression says “if”, ask what varies. Can I always perform the action, with the effect depending on the state of the subject? Is the action available only in that state? Or am I to find out which state holds and choose what to do? Try following each version without access to the fact in question.

**Example of a choice introduced in rewriting.** A list service says “Send the name. The service adds it if it is missing.” I rewrite my note as “Check the list. Send the name only if it is missing.” With no other changes to the list, either method can leave the same names on it. Yet if I can submit names and cannot read the list, I can follow only the first instruction. My rewrite has given me an extra test to perform.

**Back to the expression.** For each test, identify who can make it and when. If the effect arises directly from the interaction, describe what produces it. If someone else makes the choice, keep their part in the method. [C.39:4.3.4](https://fpf.tools/C.39:4.3.4) helps you devise a method when you cannot obtain the information in time.

##### A.6.3.RT.OE:4.1.1 - Let a partial expression help obtain the question

Sometimes the available material reveals a difficulty before it supplies a definite question. Start with an attainable operation on that material: place two reports together, arrange events by their stated times, separate an observation from its interpretation, or compare a proposed outcome with what is available. State what this attempt could distinguish. A provisional operation can be selected while the final inquiry remains open.

Try the operation and inspect what its expression lets you see. An unanswered position can expose a missing observation. Two incompatible interpretations can reveal a conflated question. A row that cannot accommodate a second attempt can reveal that the chosen unit was too coarse. Change the arrangement when the available material warrants that change; obtain a missing contribution when rearrangement cannot supply it.

Give the discovered distinction a meaning in the subject work. If "duration" covers receipt-to-result time in one report and equipment occupation in another, separate their endpoints before calculating a difference. The new labels become useful through those definitions and the observed events. A visually convincing pattern alone does not supply a causal explanation.

Use the result to continue, revise the question or stop at the missing basis. B.5.QD and C.40.CD develop the next question when the expression's result changes what must be obtained. Preserve the earlier material that still has a supported interpretation. Replacing the first question does not require rewriting observations to fit the new one.

The construction can stop with a useful distinction or an explicit question. Before a later operation consumes its unresolved part as a fact, supply the missing premise or withhold that dependent result.

#### A.6.3.RT.OE:4.2 - Give recurring parts a stable interpretation

Identify which elements must remain recognizable across the expression. Use the selected language's names, positions, types, units, binding rules or temporal references to keep them connected.

When one part belongs to different groupings, retain its identity through the change of grouping. A line can be examined as a circle's radius and then as a triangle's side. A quantity can appear in two equations whose combination depends on it denoting the same value under the same conditions.

When similar marks denote different parts, distinguish them before combining their relations. For a formula with a bound variable and a free variable, preserve the binding scopes when renaming. For a repeated rhythmic sign, its position can distinguish occurrences even when the syllable is unchanged.

Use the amount of labeling the operation needs. Reuse familiar conventions; explain a local convention at its first consequential use.

A table also needs an interpretation for its rows and columns. A row may represent a case or relation with several participants, rather than one object. A column can ask for an object, quantity, condition or judgement. Explain what its entries denote and which combinations are meaningful before relying on alignment.

For example, suppose a local `BenchKind` admits physical test benches already identified as `U.System` individuals. A column headed "Bench" asks which of those benches a job used. The entry `B7` designates a bench; it is not the name of the domain kind.

`BenchKind` is a classification distinction, hence an individual of `U.Kind` under C.3.1, while B7 is classified by that distinction. These upper-kind, domain-kind and particular-object claims answer different questions. A table of kinds could instead contain `BenchKind` itself; it would need a different column interpretation.

Use those distinctions to catch a mismatch. Placing `BenchKind` in the job's Bench position would name a classifying distinction when the operation needs the used bench. Placing a duration there supplies a different kind of value. A "30" in an occupation-duration column still needs its unit and interval meaning. Domain membership and the relation to this job require their own grounds; a heading or a successful spreadsheet entry does not establish them.

Retain such annotations where the distinction changes inference, comparison or transfer. Familiar domain wording can be enough for an experienced reader. A computational validator can enforce the declared checks only when its implemented rules match this interpretation.

#### A.6.3.RT.OE:4.3 - Arrange the parts around the needed relation

Choose the arrangement from the operation:

| Needed operation | Useful arrangement | What must remain interpretable |
| --- | --- | --- |
| Combine two relations through a shared part | Place the relations together and keep the common part identifiable in both groupings. | Which occurrence refers to that part, and under which conditions. |
| Apply an operation to a compound expression | Make the grouping and scope available through the language's delimiters, layout or formation rules. | Which elements are arguments of which operation. |
| Compare quantities or alternatives | Use a shared order, unit, origin or other applicable reference. | The comparison relation and any transformation used to obtain it. |
| Coordinate a sequence with a recurring process | Place the signs against an explicit temporal or positional reference. | Start, duration, recurrence and what stays constant. |
| Continue a partial construction | Retain the earlier objects and expose the attachment or joining condition for the next part. | Which relations are given, constructed or still conjectured. |

An arrangement can reveal several possible analyses. Keep the one needed now available without destroying another analysis required by the next operation. The Euclidean case below uses the same segments in two radius comparisons and then in the triangle.

A useful relation may require an intermediate expression. Expand a shorthand, introduce a temporary name or separate a compound into parts when that makes the operation executable. Keep the rule relating the intermediate form to its source.

##### A.6.3.RT.OE:4.3.1 - Express and reconstruct a line of reasoning

**I can recover the structure. Could I work out how to reason with it?** Use this method if keeping the objects, the relations and even the answer could still lose how to reach, justify or revise the answer. You may be preparing a representation for your own next thought. Where any sound way of getting the answer will do, leave the choice open.

**When expressing a line of reasoning.** *What question will still be open? → What must I be able to work out for myself? → Which ways through the same structure matter, even if they give the same answer? → Where does each distinction arise, when will I need it and where will I return to it? → What does this form show, hide or put in sequence? → Where might I carry on as before? → How will I show the turn, its reach and the return? → Could I still follow the argument if I began elsewhere or a premise changed?*

**When reconstructing it.** *What am I following and taking for granted? → Where do I first need another operation? → On what objects and under which relation? → What shows me that, and what did I supply myself? → What other structure fits these signs? → Even on this structure, whose starting point, direction, operation or grounds could differ? → Would that change how I obtain or revise the result? → What should I ask for, show in another view or leave open? → Which questions should I now revisit?*

**Find the first place where the difference matters.** Start from the work as it stood before the answer was known. Use [Tracking structural coordinates in reasoning](https://fpf.tools/C.39:4.3.5) to identify the positions, the operations between them and the assumptions still in force. A branch can change with no change of grade. For example, compare replacing part A alone with replacing part B alone. The count stays at one. Neither set of replacements includes the other. Return to the original assembly before considering B, or you may be evaluating a two-part replacement. Here the alternatives differ under the same comparison.

The relation itself can also change. For example, stay with one part at the same scale and switch from its place in an assembly to its part in supplying power. Which assembly contains it? Which other parts could lose power without it? Here the starting object stays the same and the relation determines which connections to follow.

At a change of branch, try carrying forward an assumption peculiar to the previous branch. At a change of relation, try continuing under the old relation. Where would that lose a possibility, admit a spurious one or give the right answer on the wrong grounds? Work back to the first place that could lose the distinction, even if the effect comes much later.

**Choose what the expression will do at that place.** Show which participant, value or earlier choice stays the same. Show what now varies, who can vary it and how long that freedom lasts. If the operation changes, make its starting point and direction recoverable. If the grounds change, supply the new grounds or leave the question open. An extra marker helps when the needed relation is already available but the change is easy to miss. Omit it when the expression and the conventions already show the turn in time.

**Could I recover it in time to use it?** Stop at the choice the expression is meant to support. Which participant has to choose? Set aside what they could consult or interpret only later. At the time of the choice, which situations would still look alike? To guarantee completion, try an action they can take in all of them. At the next choice, identify who decides then. Group the possible situations by what that participant can tell, including earlier observations they can still use. For each group, find one action that works for the whole group. The actions can differ between groups. Repeat the comparison at each choice, including any branches that become indistinguishable again. If a later choice fails, try changing an earlier action. You can postpone a distinction if you still have a way to finish and can recover the distinction by the time you need it.

**Who sees the whole picture?** If several participants decide separately, try reading the account once for each of them. On each reading, keep only what that participant can use in time, including what they can recall or infer. Could two situations now look alike yet call for different actions under your proposed rules? Look for rules each can follow with their own information. Check that the resulting actions work **together** in every situation ([C.27.RTA:4.4](https://fpf.tools/C.27.RTA:4.4)). Giving the reader a joint view can hide the need for a message between participants.

If the distinction would come too late, work back from [the last opportunity to choose](https://fpf.tools/C.27.RTA:4.4). Where could the participant first recover the distinction from this expression? Move an available clue forward, give access to an earlier source or change the work so the choice can wait. Read forward again, allowing time to notice, interpret and use the clue. In a retrospective account, showing an earlier event sooner to the reader cannot give the participant earlier knowledge of it.

| Form | What could disappear or slip into the reading? | How to construct and read back the expression |
| --- | --- | --- |
| A sequence of signs encoding a structure | The order in which entries are written may be mistaken for precedence. Two references to one object may be read as two objects. | Give repeated references a recoverable identity. Express precedence in the notation meant for it. Parse the result and vary the order of entries where the syntax permits. Which operations would still be allowed? If a particular traversal matters, show its starting point and rule separately. |
| A view rendered from a scene or model | A hidden part can appear absent. An apparent contact may come from alignment along the line of sight. | Choose a viewpoint where the alternatives differ. If a second view is needed, establish which parts correspond and what stayed fixed between views. Identify what can still vary behind the visible surfaces. |
| An account unfolding in time | The order of telling can sound like the order of work. A change of viewpoint can let later knowledge enter an earlier choice. | Mark whose question is open and what is known then. Signal the change before it affects a choice. On returning, restore the earlier assumptions and identify which later findings can now be used (A.6.3.NAR:4.3.1). |

**Would another view settle it?** If two different histories give exactly the same record, applying the same rule to that record alone will give the same new view for both. Rearranging it may make a relation easy to see or a calculation affordable. To tell those histories apart, go back to a source that retained the difference or obtain another observation. Ask what connects the new evidence to the same subject at the relevant time. If you had to invent a missing step, test it as a proposed method. Its success alone cannot tell you how the earlier answer was obtained.

**Example of preserving the graph while losing the reasoning.** A finite decision tree shows which choices can follow which. Each fork belongs to one decision maker who knows the branch reached. There are no chance events. All preferences are known and each person strictly ranks the distinct outcomes.

To trace a recorded performance, follow the choices forward from the root. To recommend the first choice, suppose each person will choose the alternative with the outcome they prefer, taking subsequent choices into account. What outcome could the first decision maker expect on a branch they passed over? The record of the performance can leave that question open even when it shows exactly the choice you would recommend.

Where can you already compare the outcomes? At the last decisions. At each one, carry the outcome preferred by the person choosing there back to the preceding fork. Once you have an outcome for each alternative at that fork, compare them using *that* decision maker’s preferences. Continue to the root. If several choices give the preferred outcome, keep them all when the question calls for all the choices.

A serial record can preserve the whole tree of alternatives and outcomes while omitting who chooses at each fork. Try assigning a fork to someone with different preferences. Would the recommendation at the root change? Drawing the same record again cannot settle who chooses. When the tree already identifies each decision maker, “Work back from the last choices. At each fork use the preferences of whoever chooses there” can be enough. Now relax the assumption that each player knows which fork they have reached. For each player, group the forks they cannot tell apart. Which actions, if any, are recommended at every fork in the group? If none is, the player cannot follow the recommendation throughout that group. Find a way to distinguish the forks in time or reconsider what the players can achieve with the information they have.

**Return to the method.** Keep three questions separate. Can I recover the structure? Can I construct the intended argument on it, including the choices left open? What would establish that someone actually used that argument? Trace one complete line through the representation and look for other readings that it also permits. Check in the other direction for legitimate paths it rules out. Adjacent steps can each make sense and still draw on incompatible branches. If the task calls for all alternatives, account for the whole range, including how choices fit together.

#### A.6.3.RT.OE:4.4 - Check what the arrangement says

Read the prepared expression using the selected conventions. Compare its participating parts, grouping, ordering and reference with the source content.

Pay attention to a relation conveyed by position, enclosure, adjacency, repetition or timing. State its meaning when the convention does not already supply it. An arrow can mean implication, temporal order, a permitted transition or material flow; use the relation needed by this expression.

When a plausible alternative interpretation would change the operation, test a small case that distinguishes it from the intended reading. In :5.2, the continuation C distinguishes two groupings because one requires A first and the other permits C on its own. The test exposes a change in permitted work that a list of retained letters would miss.

When the expression is used as a replacement for another, A.6.3.RT compares the content carried between them. A coarsened or partial expression may still be useful for the selected operation; retain a way to recover a distinction that a later use needs.

#### A.6.3.RT.OE:4.5 - Perform the operation and repair the expression

Use the subject Method to perform the intended operation on the prepared expression. Inspect the transition: which parts were selected, how they were combined and what result followed.

If the operation cannot be followed, locate what is missing. The expression may hide a shared part, omit a scope delimiter or lack a stable reference. Repair that contribution. If the notation lacks a required distinction, return to selection or design of the representation language. If the subject inference or construction lacks a premise or operation, return to that Method.

**Try a change in each direction.** Keep the reasoning and express it another way. What do you now see at once? Recover the work it took to put that information there. Then keep the expression and try a different way of reaching the conclusion. Which observations, calculations or inferences would you repeat if the subject changed? Which could you keep up to date as you went?

**Example. Which methods work for every required task (§4.1)?** When every outcome is known, list the methods that fail each task, one row per task. Keep methods with zero failures. Suppose other rows stay fixed. Adding tasks can only shrink the list. When a task leaves, recheck the rows or deduct its failures using its row or a notice naming the affected methods.

**How far will a count take me?** A method fails `f` of `n` tasks. After removing `r` tasks, at least `max(0, f − r)` failures remain and at most `min(f, n − r)`. With only the count and the departing names, compare two assignments. Put as many failures as possible on departing tasks in one and on remaining tasks in the other. When the evidence allows these assignments, both bounds are sharp. One failure in two tasks could stay or go when one leaves. With at most `k` removals and no additions, stop counting at `k + 1` failures. At least one must remain (C.29.1 §4.4.2).

**Did the task leave, or did we lose its report?** Cross out the row only if the task leaves. Otherwise keep the task and reconsider its evidence. A surviving total can still prove at least one failure without identifying the task. If the evidence allows both success on every task and failure on some task, mark the verdict open. Would recovering a record settle it? A repeat trial can support a new judgement. It may leave the original outcome unknown.

**How much of a proof must the shorter record keep?** Try to finish the proof using only what the record will show. At the first gap ask which choice the missing entry could change. Can two different ways of completing the record settle the question differently? To find out, keep everything recorded and try to make the claim true, then false. Check each completion against the subject. If both work, look for a fact that separates them. Test what the answer to that further question would still leave open.

**Example of changing the question about one table.** The only methods are A, B and C. The only tasks are X, Y and Z. Each method either works or fails on each task. I shorten the full table by keeping a count and one failure per method.

| Method | Number of tasks it fails | One task it fails |
| --- | ---: | --- |
| A | 2 | X |
| B | 2 | Y |
| C | 2 | Z |

I can report “No single method works for all three tasks.” In fact, one failure per method already proves it. Can I also report “There is a task we cannot do with any of these methods”?

Each method works on just one task. Suppose A works on Y and B on Z. C could work on X. Then every task has a method. C could instead work on Y, leaving X without one. Both completions give the table above. If I have established that A works on Y and B on Z, I can now ask just “Does C work on X?” With only the table and a yes for C on X, A and B might both work only on Z. To conclude that every task has a method, I still need evidence that Y and Z are both covered.

**Back to choosing the record.** For a positive answer to “Can we handle each task separately?”, I can keep one success **per task**. For a negative answer, I can keep one task with grounds for excluding **every method** on it. In either direction, start with what a reply would have to exhibit ([C.39:4.3.5](https://fpf.tools/C.39:4.3.5)). Show which side you covered in full and which entries you selected. If the next question calls for the other direction, preserve a way to recover the missing facts.

**What if a note I can use now will disappear?** Continue the example with the table above. This time I know that B works on Z. A testing team has already tried one other method. Its report can read AY, AZ, CX or CY. AY means that A works on Y.

The team sends me a short signal based only on that report. With only that signal to tell me about the report, I choose a method by name and ask which task it solves, or I skip the question. If I ask, I get one reply in time, just the task letter. If they have already tried it, they give me the same result. Otherwise they run the test. The methods give the same results throughout. For each report, either outcome allowed by the table for the untested method is still possible.

I give my verdict later using only the evidence available then. I can always tell if I skipped the question. My question is still whether we can handle every task separately. Since B handles Z, I need A on Y **and** C on X.

| What the team knows besides B on Z | What I could do if I knew it too | What decides the answer |
| --- | --- | --- |
| AY | Ask about C | Does C work on X? |
| AZ | Answer no | One method cannot cover both X and Y. |
| CX | Ask about A | Does A work on Y? |
| CY | Answer no | No method covers X. |

**Suppose I can read the full report after asking.** The team can just tell me which other method it tried. I ask about the remaining method. I can then use both results. For now I may ask even if the team could already settle the question from its two results.

**Now suppose I will have only my question and the reply** in addition to the original table and B on Z. Try using the same early indication. If they tried A and I ask about C, a reply of X still leaves both AY and AZ open. One means yes, the other no.

**How could I invent a better indication?** Start where I have no choice of question. For AY the answer depends on C alone. Asking about A or B would tell me nothing new. For CX I have to ask about A. These reports need different signals. Can I fit the two remaining reports into the same two groups?

* Could AZ share the signal for AY? No. As we just saw, asking about C could give X in both cases. Try CY instead. With CY, asking about C gives Y for sure. Even if the report was AY, that same reply means no. So AY and CY can go together.
* Could CY go with CX? Asking about A could give Y in both cases, with opposite conclusions. But AZ can go with CX. A reply of Z to my question about A means no in either case.

**Read back what those groups say.** All the team has to tell me is whether the task in its report is Y. If it is, I ask about C and need X. Otherwise I ask about A and need Y. A reply of Y alone could mean success or failure. Even a complete early report cannot guarantee an answer if the reply is all that survives. After CX I have to ask about A, and Y means yes. After AY I have to ask about C, and Y means no.

**What does the record establish about my earlier thinking?** Under the two-signal rule, with the question and reply I can work out the verdict afresh. If I now wonder for the first time why I chose that test, what evidence survives of my choice? I might have followed someone else's instruction. If I meant to return to the inquiry while doing other work, where would I notice the reply in time? A reminder can bring me back in time even if I have lost the question I need to interpret the reply ([C.39:4.3.5](https://fpf.tools/C.39:4.3.5)).

**Could I avoid every unnecessary request?** Suppose I keep the question and reply or the fact that I asked nothing. By the time I give my verdict the team’s report and signal will be unavailable. This time I must skip the request whenever the report already settles the answer. Give AZ and CY a shared signal to stop and keep AY and CX separate. If I skipped the question, the answer is no. Otherwise I can read the reply as before. AY forces me to ask about C, CX about A, and AZ and CY force me to stop. That takes three distinct signals.

**Now allow extra tests again, keeping the same evidence for my verdict.** Both rules still work. Only one grouping into two signals works, yet the three signals **do not tell me which of the two earlier signals I would have received**. The signal to stop could stand for either AZ or CY. In the other direction, the two-signal rule groups AY with CY. From that signal alone I cannot tell whether I could spare a test. See [MATH.2:4.3.1](https://fpf.tools/MATH.2:4.3.1) for how to tell whether one adequate grouping can be recovered from every other one.

**When will I know what I have to decide?** Suppose the report will be available again at the verdict, but I have to choose a test before I learn which question about the table I will face. I want to be able to answer any such question. There are four possible tables, two choices for A times two for C. If the signal names the method already tried, I ask about the other one and recover the table. If it tells me only whether the report mentions Y, it groups AY with CY. Asking about A after AY repeats a known result and leaves C open. Asking about C after CY leaves A open. Skipping the test helps neither. Even with the report back, I could fail to answer a question about the untested method.

**Back to choosing a form.** For the coverage question, I can put the task first. I need only distinguish Y from the other two tasks, even if the report never returns. If I learn the question later and the report will return, I put the method first. Can I act on the first field, or does the parser wait for the whole record? If both fields are available in time, I can also tell when to skip a test.

Try the same comparison on a chart with a mark at the intersection of a method column and a task row. Which coordinate can I read from my position? Which part of the chart will I be able to consult when the reply comes?

**Return to the choice.** A representation of a method description may tell you how to choose, while the record of earlier work supplies the facts you need to choose now. Try changing each in turn. Can you still recover the rule? Can you tell which case you face in time to act? Use A.3.2 for the description, C.40:4.11 for developing the material together with its future revisions and C.39:4.3.4 when the method itself needs inventing or changing. To establish how someone actually arrived at an expression, seek evidence of that work (A.3.1.MR).

Keep a new conclusion with the construction or argument that establishes it. A diagram can make the argument possible while the argument still supplies the conclusion's justification. Drawing scale, apparent symmetry or a coincident mark supports a subject claim only through the applicable rules.

An inspectable worked operation shows how the expression is used under the stated conventions. It does not establish another recipient's fluent execution, learning or transfer. When those results or explanation quality are the question, select the corresponding assessment. Use C.2.8 for a recipient's recoverable structure and the relevant Explanation Design or learning Method for the needed change.

#### A.6.3.RT.OE:4.6 - Return the expression for its next use

Keep the expression, the conventions that another user needs and the relation to the content from which it was prepared. Include a changed assumption, omission or unresolved interpretation where it can alter the next operation.

The next use can continue the construction, communicate the result or apply it in another situation. Reopen the expression when that use requires a relation it no longer makes available. Stop preparing it when it supports the present operation adequately.

