---
chunk_kind: "child"
pattern_id: "C.40"
pattern_title: "Develop Branching Search from Reusable Material"
section_id: "C.40:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40/C.40__005_solution.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.40 — Develop Branching Search from Reusable Material"
  - "C.40:4 — Solution"
line_start: 93213
line_end: 94277
dependencies:
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.38"
  - "C.39"
keywords:
---

### C.40:4 - Solution

For a usable variant, start with available material and evidence that it meets the requirements. Return a sufficient variant when that answers the question. Otherwise make and examine a feasible change. For a search design, work back from the differences it must reveal to the means of generating and examining alternatives. Explain how a finding changes what to keep, try or return. A design can be sound before it runs. For an account of past search, recover the attempts and outcomes the question covers, including discarded ones. One success leaves the rest of that history open.

#### C.40:4.1 - Make one small development pass

1. **Recover usable material and the local question.** Identify the editable or executable input and the conditions for using it. State the difference you can examine and any selected receiving contribution. Keep an original when comparison or recovery requires it.
2. **Select and perform a feasible variation.** Use the available professional operation to change, recombine or use the material differently. State what is changed and what remains protected. If the operation is unknown, use C.39 for that local contribution. When several changing operations need selection from their continuing results, use section 4.11. An unperformed variation remains a proposal with its missing prerequisite.
3. **Examine the resulting difference.** Before testing, can you still [use the result afterwards](https://fpf.tools/C.11:4.2.2)? Protect what you will need first (§4.2). Compare what you intended with what you can establish. Include useful surprises. A result can help one purpose and fail another.
4. **Preserve the material needed for the justified next use.** Keep the changed artifact or result and the inputs, settings or explanation needed to continue. Retain a failed or mixed result when it changes the next question. A descriptor or favourable evaluation alone may not let another participant reproduce or develop the result.
5. **Choose continuation, retention or stop.** Ask what another attainable result could change, what producing and carrying it would cost, and what work that would displace. Continue only the branches that warrant that burden. A sufficient result or a lack of worthwhile continuation can close the search.

Several variations can share one pass when they answer the same local question and their outcomes remain distinguishable. No population size, fixed branching factor, archive, new hypothesis or exhaustive trial of every variant is required.

#### C.40:4.2 - Continue without losing the question or the material

**How knowledge accumulates in search.** A successful trial can leave us with a better answer and less ability to find another. Follow what made the answer possible. Which part could we change to find out why it worked? Keep a way to make **and recognise** the change. The next investigator can use it to improve the answer or invent a new way of searching.

*What succeeded? → What kept it working? → Where would we have seen a difference? → How could we bring it out? → What shall we change in the way we generate or judge variants? → What could that hide? → Who can try another way and teach others to do so?*

**What passes between attempts?** A *variant* can be a construction or explanation. “Always works” and “usually works” are different *hypotheses* about one construction. Runs with identical outcomes are separate *trials* (A.15.1). Grounds connecting an outcome to a claim make it *evidence* (A.10). Trace actual use (A.22 §4.1). One failure can supply material for two revisions. A technique can spread without its rationale or be rediscovered independently.

**Where can I find a new question?**

* Given an effect, propose [rival explanations](https://fpf.tools/B.5.2:4.2). What would each predict if we could vary one contribution alone? Keep the means of exposing that difference.
* Given a variation, [carry the old test through it](https://fpf.tools/B.5.QD:4.2.2). Which old successes might now part company? [Make prediction the new task](https://fpf.tools/C.40:4.6).
* Given tomorrow’s test, [work back through the change](https://fpf.tools/C.39:4.3.4.4). Which property of the parent would settle the result? Select for it where justified. Could we build it into generation? What would we lose the chance to see?

**When scores improve but the work does not**, seek a false success and a useful reject. What would a better test reward?

A singer follows the cue or recalls the usual starting pitch. The predictions agree when the pitches coincide. Transposing the cue while keeping the intervals opens the comparison (C.40.OD §4.9). More tunes alone might not. For correct intervals a transposed performance can pass. For correct intervals **and** entry it takes a performance with correct intervals and wrong entry to expose the weaker test. Can we generate it?

**Derive what selection must preserve.** Group hypotheses by agreement on all available trials and readings. Assume deterministic predictions. Include whole feasible sequences where trials change the subject.

* Open a comparison by splitting a group with a new trial. Even choosing among old trials adaptively would give the same readings throughout the group.
* To retain every comparison separately, keep a way to realise one separating trial per formerly distinguishable pair. Without one the pair agrees throughout. A substitute trial suffices. A single affordable investigation resolving everything may still be out of reach.

**Find the loss.** Take predicted effects as [features of diversity](https://fpf.tools/B.5.2.1:10). In a finite table of hypotheses by trials, sort rows by retained readings. Compare each full row with the first in its group. One difference identifies a lost contrast and the trial revealing it. This scan avoids listing pairs. Start with a disputed pair if needed. A guarantee needs coverage of the rest. A new column can separate rows. A new row can separate trials once taken as equivalent.

**From a missing comparison to a method.** In evolutionary search, which parents could supply the revealing trial (§§4.12.1–2)? In engineering, [refactoring](https://fpf.tools/C.40:4.11) can make independent variation possible. For a regression test secure reproducible inputs and independent grounds for the expected result. Rebuilding cannot establish what happened before.

Separate the Pareto front of undominated contenders from the diversity archive. Choose features by what we could generate or learn. Decide separately what to keep, develop and try next (C.18, C.19, §4.12).

**Which contrasts can we still show?** Group usable variants by what the comparison holds fixed ([C.39.SMS §4.2](https://fpf.tools/C.39.SMS:4.2)). Take one finite group. Suppose a variant qualifies if its score meets or exceeds a threshold chosen later. Scores can tie. To preserve every value of a feature above every threshold keep one representative of each maximal score **within each value** ([C.29.PO §4.2](https://fpf.tools/C.29.PO:4.2)). Every qualifying variant then has a substitute at least as good with that value. The same argument works for test results in [A.15.9 §4.3](https://fpf.tools/A.15.9:4.3). Fewer failures in the sense of set inclusion give a higher score.

**What if any contrast will do?** With totally ordered scores keep a winner and the best variant with a different feature value, if any. The two highest scorers could agree. Whenever two values qualify, at least one differs from the winner’s. The retained alternative scores at least that high.

With coordinatewise comparison, red at `(2,2)` and blue at both `(2,0)` and `(0,2)` require all three. Set each blue score in turn as the threshold.

**How few variants must we keep under additions?** Allow every score as a threshold and each of two or more feature values at every score in later additions. Keep scores, groups, feature assignments and usability fixed. At each threshold remember whether we can show **nothing, just one value (which?), or a contrast**. This suffices under union. It is also necessary. Losing a contrast matters immediately. Losing a sole value matters as soon as a different value qualifies.

Visit the distinct scores from greater to lesser, in either order for incomparable scores. At each score inspect what you retained strictly above it. Add just enough representatives at this score to restore the three-way answer here. With none above, keep one if just one value occurs here, otherwise two with different values. With a single value above, add one differing value if present. With a contrast above, skip this score.

Lower and incomparable scores cannot help here. Higher scores already have to preserve their answers. Taking their union fixes what they can supply here. This proves minimality, score by score. Every other threshold takes a union of these answers too. So teams can merge just their archives and repeat the reduction. A withdrawal, changed grouping or new scoring rule can require material we dropped.

**Which trial next?** If equal A readings always imply equal B readings of the same unknown, each A reading determines its B reading (C.39.SMS §4.3.1). Can we get A and derive B in time at no greater cost than B alone? With other effects equal, that makes A sufficient for every decision B could inform. If B alone supplies material for variation, reconsider both and their combinations (C.19 §4.2, C.11).

**When observations are uncertain.** If two models predict identical distributions of observation histories under each available policy, those observations cannot favour either over the other. Different distributions allow evidence without ensuring a verdict. In **active inference** a policy shapes what we can learn. Are we inferring states, learning parameters or comparing models? After observing the result, what can we update? What survives a reset? A model that predicts observations need not give us a way to invent a rival.

For a [one-step comparison](https://pmc.ncbi.nlm.nih.gov/articles/PMC8956124/) form each policy’s finite table of predicted probabilities for state s and observation o. For each positive entry calculate

`q(s,o) [ln(q(s,o)/(q(s)q(o))) + ln C(o)]`.

Here `q(s)` and `q(o)` are the marginal sums and `C` a fixed positive preference distribution. Sum over those entries to get mutual information plus expected log preference. With just these terms a larger sum means lower approximate expected free energy.

Take the two hypotheses about the singer as equally probable states. Suppose the singer follows one rule exactly and we observe the starting pitch. Giving the customary cue yields pitch x either way. Cueing a different pitch y reveals the state, gaining ln 2. The change in expected log preference is `½ ln(C(y)/C(x))`. With these terms alone, the revealing trial wins exactly when `C(y) > C(x)/4`. If the aim is simply to start together on x, giving x can settle the matter without identifying the rule.

**What can we discard?** Under one policy two models give probabilities p(x), q(x) for finitely many records after selection. Omit records impossible under both. A group preserves the likelihood ratio exactly when its pairs are proportional. Summing proportional pairs preserves their ratio. Otherwise one report would need different ratios (C.29.1 §4.4).

Test `p(x)q(y) = p(y)q(x)` against one member y per group. If a new policy or rival splits a group, can we recover the records?

Read the result back in engineering. Two failures can favour one model by the same factor. Save just the factor and we may lose both inputs to the next construction.

**When every attempt looks familiar.** *What do we keep fixed? → Who could vary it? → What could we now build or ask? → Who could try it? → Would that be worthwhile? → What must we generate, recognise and retain?*

**From invention to a new problem.** Transposition preserves intervals. Could groups with different ranges sing a piece together? In *C–K design theory* this is a concept while the answer remains open. Add a property. Each group keeps its part (C.40.CD).

For each part find the lowest and highest feasible shifts in whole semitones. If a part has none, this assignment fails. Assume every integer between its limits works. To preserve intervals between parts use one shift, from the greatest lower limit to the least upper limit. Crossed limits rule out that assignment. Can the arranger reassign parts? Find the limits for each pairing. One permissible assignment with a common shift suffices.

**Return to selection.** Fidelity to the original key could exclude the only workable arrangement. A winning key alone cannot guide reassignment. Pass on ranges or how to establish them. Can the arranger generate the alternatives? Distinguish improving a variant, enlarging a repertoire and changing how to improve either (C.18 §4.3a, C.40.NP, C.40.OD).

**How do I invent a test when I have seen only successes?** What always came together? A task and a prompt can both suggest the right answer. Or a later correction can make either answer look right.

* **Exchange partners.** Take two successful pairings with different responses. Keep one contribution from the first and borrow its companion from the second. Dependence on the first alone predicts the first response, dependence on the second alone the second. One exchange separates those predictions if feasible, with the relevant background fixed and the responses distinguishable. If neither fits, investigate their interaction. An exchange may itself break a necessary connection. To explain the earlier success, establish that the revealing response survives the intervention. Keep a necessary pairing or [develop interchangeable partners](https://fpf.tools/C.40.OD:4.9).
* **Find the correction.** Where could the responses first differ? Observe there or follow the difference to a later effect. Even with one success, what kept it from going wrong? Try predicting the **work of keeping it right** (§4.2.5). A cue can teach the answer during the test ([C.36.RP §4.4](https://fpf.tools/C.36.RP:4.4)).
* **Build the trial.** Start with a reply one account excludes. What could elicit it under the other? Check the move under both accounts, including whether you could choose it before knowing which holds. Which parent allows that change? Which filter could stop it? For uncertain replies compare the evidence as above.

**What to keep and what to pass on.** Work back from the next use. Can we reproduce what it needs before the choice closes? For that use, timely regeneration can replace storage. Try the proposed losses [together](https://fpf.tools/Library.Reference:1.1.7).

* **Reconsider a verdict.** Could old observations suffice (A.6.0 §4.10.1)? Can the tester supply a missing distinction (§4.2.4)? Repeating a trial may leave the old reason for stopping unknown.
* **Edit or vary.** A copy can suffice for development even when delivery needs the tested specimen. Can we regenerate the parent, vary the right parts together (§4.11.2) or change generators (§5.15)? Before widening the search, [seek a new variant the old test would wrongly accept](https://fpf.tools/C.39.RQ:4.1.1). What would the revised test wrongly exclude?
* **Devise another comparison.** Work back from a reading the successor could interpret and forward from what they can generate with their skills, rights and resources. Can they [produce and observe the same variation](https://fpf.tools/Library.Reference:9.1.1.1)? If either trial would settle the question, a generator limited to the first and an observer limited to the second can each replace an unrestricted partner, yet fail together. Move the observation before the difference disappears or vary the material until it shows. Check what the new reading warrants. Does the earlier reading predict what matters? Does the later one still reveal it? For an open question preserve the ability to move the observation.

For cultural transmission trace what guided learning and what the recipient could revise (§4.2.5). What independent attempts did early exchange displace (§4.12)? Even relearning can affect selection. Better designs can spread without understanding (§11). The same frequencies can conceal opposite effects of changing which examples we pass on (C.36 §4.2).

What could losing a method cost? For costs linear in one weight on two workloads, C.18 §4.4.4 gives the greatest loss over the allowed weights. Can a single preference guide generation or testing to all needed choices (§4.8.3)? After a source withdraws, can we still choose a parent (C.18 §4.4.5)?

**Where did an option disappear?** Do we need any satisfactory answer, a particular one or a choice of continuations (C.22.1:9)? An editor may reach every position while preserving a relation we need to vary. Can we meet the requirements while changing one contribution alone? Even if everything passes, [look for a missing edit and a change the tests could miss](https://fpf.tools/B.5.QD:5.3). Check conflicts sharing decisions (B.5.QD.CF §4.3). A refusal naming an incompatible pair can guide the next child (§4.11.1). Does its proof tell us where to intervene (C.39.RO §4.6)?

**Could two obstacles hide each other?** Inspect what the generator offers before filtering. Can we recover a withheld variant? If the construction itself excludes it, change the operation (§4.11) or generator. Independently give the examiner a suitable variant. If none is at hand, examine their rules separately. Could a design [break a rule of either method yet meet the requirements](https://fpf.tools/C.39.SMS:4.4)? A fruitless sample leaves this open.

A shop can span two metres with two one-metre panels and a tested load-bearing joint. No wider stock is available. A generator varying only a single sheet’s width cannot supply the design. Given the tested drawing directly, the estimator still rejects every joint. Permit both assembly and approved joints. Neither repair alone works. If a continuous sheet is required, neither should admit the pair. A fitting but weak joint tests whether the repair still protects the load requirement.

**Back to your search.** Justify the distinction independently (§4.6). Compare the old methods, each change alone and interacting changes together. Test the check directly and follow ordinary material through generation, selection and use. A few tests may establish that a set of designs covers every intended use. Adding a possible design can make an omitted test decisive when selecting a subset. [C.40.OP §4.4.1](https://fpf.tools/C.40.OP:4.4.1) shows how to find a selection passing every remaining test while failing that one, or rule it out.

**What did the explanation contribute?** A drawing may suffice for repetition. To judge a changed joint recover the load requirement, test and observation limits. For a new load secure the means and authority to redesign and test.

Trace what each developer had seen, including rejections (C.39 §5.3). What did they recognise, devise or rule out before a hint? Teach how you found a comparison or leave it open to see who can invent it. Compare with and without the explanation at comparable cost and access to the same repairs. Removing a record after learning tests further consultation. If the designer must still choose, provide that service or [enable independent choice](https://fpf.tools/C.40.NP:4.3).

##### C.40:4.2.1 - Which part of the search must we be able to change?

Two suppliers may offer exactly the same designs. After one supplier leaves, the team can meet a new order by changing its own check. After the other leaves, it also needs a change to a generator it cannot edit. How can the team tell which freedom to secure before accepting a handover?

**Work back from what must still get through.** Which proposals must reach the next developer or user? Which must stop? What will the developer need from the rejects?

Take a finite list of cases, each a proposal in its circumstances of use. Handle one at a time with no shared limit on how many may pass. Each proposal follows the same steps until someone stops it or it reaches the recipient unchanged. Include proposals the generator can construct but withholds. If it cannot express the design, start with §4.11.

At each step, what can the performer tell by decision time? Include indirect clues and arrival itself. For cases stopped earlier, work out what the performer would learn on arrival. Hold these inputs fixed per case. A **row** pairs a step with one distinguishable input there. A rule gives the same answer every time it uses that row.

**What if I have only the old outcomes?** Suppose you know which cases entered and which got through under one set of rules. Every other entrant stopped at its first refusal. All assignments of pass or refuse to rows that fit those facts are possible. Before treating an omission as a refusal, check entry and complete reporting ([A.16.0:4.3](https://fpf.tools/A.16.0:4.3)).

* Apply [what a pass forces](https://fpf.tools/E.13:4.5.1) with equality alone. Underline every row of every success. For each failure `x` let `U(x)` be its remaining rows. An empty set contradicts the outcomes or assumptions.
* **Could all rows in `T` have passed?** Underline them provisionally too. Passing just the underlined rows preserves the outcomes exactly when each failure retains a possible stop, `U(x) ∖ T ≠ ∅`. Otherwise every assignment passing `T` contradicts that failure. Remove the provisional marks after each question.
* To locate a possible first refusal, take `T` up to but excluding that step. Can this prefix pass together while the next row has no underline? Once a prefix cannot pass, rule out all later stops. Who chose the rule remains a [separate question](https://fpf.tools/A.3.1.MR:4.2.1).

**Which checks should I try separately before the supplier leaves?** Suppose some steps will let everything through. The others keep their rules and receive the same inputs if reached. Check this even when lifting a restriction. Removing the step that issued a certificate may deprive a later check of its input. You want to predict passage for each proposal of interest. Assume you can test any row separately under the old rule, even for inputs that never reached that step. Starting with only the old outcomes, decide which trials to book.

1. Take a proposal and a proposed change. Let `T` be its rows at the unchanged steps, omitting underlined rows. If `T` is empty, the proposal will pass. If `T` contains all of `U(x)` for **any** old failure `x`, the proposal will fail. The earlier refusal had to occur somewhere in those rows.
2. Otherwise request every row in `T`. Passage requires them all to pass. Across all proposals and changes of interest, ask once per distinct requested row.

**Why must we book that many trials if we choose them all in advance?** In step 2 the construction above lets all of `T` pass together. Change just one of its answers to refusal. No old success uses that row and every old failure still fails. The prediction changes. Omitting that row would leave the two possibilities indistinguishable. This counts individual answers. One refusal may settle a question early if you can wait for replies before asking again.

**How do I change the selection?** Work from the actual rules if known. Otherwise suppose you must choose one set of replacements now that works with every possible set of old rules. Assume you can replace an entire rule without reading it. Count that intervention even if the answers happen to agree.

1. You must be able to prescribe answers independently across editable steps and across distinct inputs at each step. Distinguish the old underlines from the marks for the new requirements.
2. Mark the rows of all required passes. Under [the same least approval](https://fpf.tools/E.13:4.5.1), any step where the old rule could refuse a marked row **must change**. With only outcomes any row without an underline could refuse. If any compulsory change is unavailable, the guarantee fails. At each compulsory change pass just the marked rows.
3. For each forbidden case that passes those replacements, could the unchanged rows pass **together**? With only outcomes take them as `T` above. If so, list the remaining editable steps with an unmarked row on this case. An empty list rules out the guarantee. [Different required cases can force its passage](https://fpf.tools/C.39:4.3.4).

4. In addition to the compulsory changes, choose at least one step from each list. Pass only marked inputs at the chosen steps too. Each newly chosen step already passed all marked inputs under every possible old rule. The replacement can only stop more cases. Every required case still passes and every forbidden case now stops. Conversely, if you change no step on a case’s list, some old rules let it through all unchanged steps. Every replacement on its path must pass it to keep the required cases.

**Which permissions will suffice?** List each compulsory step on its own. Permission to change at least one step on each list is necessary and sufficient for the stated choices. For a feasible change, a step listed alone must change. Any other step can stay because each list still has a choice. One step may serve several lists. For the fewest changes try sets of steps in increasing size until one meets every list (B.5.QD.CF:4.3). If the next order is still unknown, use §4.2.3. If the next selection will depend on feedback, use §4.2.4.

**When can the new rules be ready?** Suppose all changes can start together and proceed independently. For each step the preparation time is fixed. Then

`time needed = max over lists (min preparation time on that list)`.

Each list needs a finished change. Taking a fastest choice on each attains the bound. No lists means no change. If a performer can learn something different, rebuild the lists.

**Would any one of several proposals do?** Try each in turn as required, leaving the others optional. Compare the feasible results. With known rules any solution lets at least one through. With only outcomes, take any guaranteed solution. Keep its replacements and let the old rules pass only the underlined rows. This is a possible installation. At least one proposal must get through even there. That same proposal gets through under every compatible set of old rules. This argument fails if extra information rules out that installation. For example, knowing that exactly one of two proposals gets through can leave you unable to name either in advance.

**What needs its own trial?** Different edits at one step may call for different trials (A.15.1:12). With known rules, if every changed answer needs a trial, count rows instead of whole rules. First change only the rows that refuse a required case. For each forbidden case still passing, list the rows where we can stop it without losing a required case. Choose rows to meet every list. One row can serve several lists. Keep alternatives that differ in trials, timing or access.

**Will we finish testing in time?** Compare the feasible edits. Suppose one rig, once free, is reserved for these trials. Durations are fixed and positive. For each trial let `r` be the later of rig availability and input readiness. With no other constraints, take trials in order of `r`, one at a time, each as early as possible. All trials first eligible at or after any given `r` must fit from that time onwards. The earliest finish for a nonempty set is

`max over r (r + total duration of trials first eligible at or after r)`.

The last uninterrupted stretch starts when its first trial becomes eligible. It includes all trials first eligible from that time on and only those. So the schedule attains that bound. Compare finish times across selections. One shared trial can change the choice.

**Which trial slots must we secure?** One edit can stop several errors. Separate trials need distinct slots. For each set of edits try to place the trials by the deadline (A.15.5:4.2). If none fit, revisit the means or deadline. For each set that fits, mark every slot it could lose individually (C.32.MWA.PP:4.7.1), including unused slots.

If exactly one slot will be lost and all others stay open, [group possible losses by the notice available when choosing edits](https://fpf.tools/C.40.OP:4.4.1). Choose one set of edits per initial notice. For each later notice possible with those edits, can we place the trials avoiding every slot still at risk? If the lost slot is known by then, it suffices that the chosen edits have every slot in the initial group marked.

**How much advance notice?** Suppose we learn the loss before assigning trials. Our only earlier clue comes from a sender who knows it and can signal freely. For each loss list the sets of edits that survive it. An empty list rules out a guarantee. Otherwise the minimum number of distinct signals equals the fewest sets needed to cover all losses. Each signal must let us pick one set for its whole group. The sender can simply name the set. If one covers all losses, no advance notice is needed.

**Example of counting whole rules.** The shop offers the two-panel drawing for light loads with either standard or high-rated fittings. It must keep both uses and add heavy loads with high-rated fittings. Heavy loads with standard fittings must stay out. All four cases can arise and meet the other requirements.

The generator sees only the load. The checker sees load and rating. Three installations currently pass only the two light-load cases.

* The generator bars heavy loads. The checker already requires the higher rating for them. Change the generator.
* The generator offers the drawing for either load. The checker bars heavy loads. Change the check.
* Both bar heavy loads. Both must change.

Inspect both rules or try each step separately. In the first installation, suppose instead the checker passes both heavy cases. Opening the generator admits the forbidden case too. Only the checker can distinguish it from the required heavy case. Testing just the high-rated batch would miss that need. If the two changes take two and three hours, allow three in parallel or five in sequence. Activate the refusal before opening the generator.

**What if the checker sees only drawing and rating?** Both generator inputs are marked. So are both checker inputs, since either rating must pass for light loads. The list for heavy loads with standard fittings is empty even with both permissions.

**Change what one participant can tell.** Send the load with the drawing. Or have a service compare order and batch before generation. If it reliably tells the generator whether the fittings meet the load, the generator can withhold the forbidden proposal without seeing the rating. The checker can then accept both ratings. A reply after both decisions comes too late. Check all four cases again. Before the handover, secure the inputs as well as the permissions your solution uses.

**Recovering a refusal from a shorter record.** Suppose the generator saw only load and the checker only rating. This time the complete register has three entries. The light, high-rated case got through. Both heavy cases failed. Where did the heavy case with standard fittings stop?

Set aside the heavy, high-rated entry. Either step could have passed the heavy case with standard fittings, though they could not both have passed it. If it only has to stay out, keeping both rules suffices. Now use all three entries. The checker passed the high rating for the light case. So the heavy case with that rating must have stopped at the generator. It follows that the generator also stopped the heavy case with standard fittings. The checker never saw it.

**What to ask before losing access.** Suppose the generator will now pass everything. The heavy, high-rated case will pass. For the heavy, standard case only the checker's answer on standard fittings is still needed. Arrange a separate trial with that input. If instead only the checker will pass everything, the register suffices for the prediction. Both heavy cases still stop at the generator.

To admit all three without learning that answer, secure the right to replace both rules. To add only the heavy, high-rated case, open the generator and ensure the checker refuses standard fittings. That also excludes light loads with standard fittings, required in the four-case example.

**Return to your own cases.** If any old refusal could instead have been a lost submission, or if one proposal affects the next, recover those conditions before using the calculation. Check whether changing one rule forces a change to another. For example, two steps using one shared table cannot pass a proposal with inputs `(a, b)` and stop one with `(b, a)`. Passing the first requires both entries. Separate tables can refuse `b` at the first step.

**Can we move a check while proposals are on their way?** Now both procedures already meet the same requirements. For example, a generator takes over the estimator’s check for unapproved joints. Both switch at noon. A drawing with just that fault clears the old generator before noon and reaches the new estimator afterwards. Both let it through. Either complete procedure would have stopped it.

**Follow one proposal.** Several may be in progress together. Hold fixed which cases must pass and which must fail. Each step decides from its own rule and inputs fixed for that case. Suppose both complete procedures work. A required case passes every step either way. For a forbidden one, mark every step that would reject it under the old rules and every step that would reject it under the new ones. Any step in both sets keeps it out. Otherwise it gets through exactly when it meets the **new** rule at every former stop and the **old** rule at every new stop.

For two steps, let the generator switch at `a` and the checker at `b`. Each uses its new rule from then on. On one clock mark when each step commits to a rule for this proposal, at `t` and `t + d` respectively. Include any wait before dispatch if the generator has already made its choice. For a forbidden case with no continuing stop there are just two ways through.

* **The generator takes over a refusal.** The proposal gets through if `t < a` and `t + d ≥ b`. To cover every `t`, keep the old check until at least `a + d`.
* **The checker takes over a refusal.** Now the gap requires `t ≥ a` and `t + d < b`. Start the new check by `a + d`.

Suppose both groups occur and each case can arise with each of its possible delays at any time. Take the longest delay `D` in the first group and the shortest `m` in the second, using the supremum and infimum for unattained limits. One switch at each step works exactly when `D ≤ b − a ≤ m`. For one group use only its bound. Conservative bounds can establish safety. A conflict between loose bounds leaves the question open. For scheduled work, test the two gaps directly.

For example, if `D = 3` hours and `m = 1` hour, start the new check within an hour of the generator’s switch and keep the old one for at least three hours. In general, let the generator switch once. If the checker can freely choose when to start the new check and retire the old one, run both and refuse on either ground without changing which delays are possible when, the least overlap for finite bounds is `max(0, D − m)`. Both bounds are necessary. When `D > m`, start at `a + m` and retire at `a + D`. Otherwise switch once. Alternatively, match the check to the rule used for each proposal. Retire the old check when no proposal can still need it, including resubmissions.

**For a longer sequence,** take one forbidden case. Write `O` for the steps that would reject it under the old rules and `N` for those that would reject it under the new ones. If step `i` switches at `aᵢ` and would choose its rule at `t + dᵢ` on a run starting at `t`, the proposal slips through exactly when

`maxᵢ∈O(aᵢ − dᵢ) ≤ t < minⱼ∈N(aⱼ − dⱼ)`.

Each former stop gives a lower bound on `t` and each new stop gives a strict upper bound. Include steps the proposal would reach if allowed through. Use delays that can occur together on that run. A single step in both sets makes the interval empty.

**What else must survive the change?** For example, the estimator still rejects drawings with an unapproved joint. Only the duty to keep a copy of each submission moves from the estimator to the generator. With the old generator and the new estimator the drawing is rejected and lost. Apply the first bound to the times they choose their copying rules. It tells the estimator when to stop making new copies. Check access to earlier ones separately.

**Can we count submissions from the copies?** Suppose each submission arrives once. The new generator and old estimator both keep it. Exactly one copy by timing alone requires avoiding both mixtures. If every delay can occur at every `t`, we need `b − a = d` for every delay. With varying delays, prevent losses first. Given full coverage, add the two archives’ counts of distinct submissions and subtract the number common to both (A.9). To check whether each order has a suitable drawing, compare the union of the lists of orders with confirmed matches against the original list. Duplicates leave that union unchanged.

**Will at least one alternative get through?** Suppose either of two drawings will do. The old generator offers both and the estimator accepts only the first. The new generator offers only the second and the new estimator accepts either. The new generator paired with the old estimator leaves the job without a drawing. In general, can the timings that stop each alternative occur together? With independently variable timings, a guarantee requires one drawing that always gets through. Otherwise combine one failure for each. With a shared schedule, different drawings may cover different times.

**Would the old trials still rule out this design?** Who chose the requirement and who supplied the expected answers? If the checker took them from the design itself, agreement alone cannot establish compliance. When a requirement changes, follow its uses to the decisions that relied on it (A.10.1:4.4–4.5).

Hold the trials and actual answers fixed. A trial passes exactly when its answer matches the expected one. Start with two counts. The first list contains the `x` former failures. The second contains the `y` trials whose expected answers changed. A failure outside the second list persists. A former pass on the second list now fails. Trials outside both lists still pass. If every trial must pass, unequal counts already rule the design out. At least `|x − y|` trials are on just one list. Equal counts can hide different lists.

**Still need a count?** Ask how many trials appear on both lists. Call that number `r`. If the actual, old expected and new expected answers can only be yes or no, all `r` now pass. That leaves `x + y − 2r` failures. With more possible answers, a former failure might still fail. Ask the holder of the results how many of those `r` now match. If `s` do, the failure count is `(x − r) + (y − r) + (r − s) = x + y − r − s`. To locate the failures, identify the trials on just one list and the common ones that still fail.

**What must the next developer recover?** If the surviving records allow different decisions, seek the comparison that would settle the choice (A.6.0:4.10.1). To predict acceptance, rerun only trials that can still affect it. For a required demonstration, perform each mandated trial. Neither a prediction nor a new run establishes what happened earlier. If the generator now suppresses the proposal, who can recover it and the grounds for rejection? Who can change the rules and try again in time? Trace the revised tool into use (E.18.NET:4.7). Compare the procedures where their decisions differ. Inspect the recipient’s first proposed change and what they had seen by then. In the heavy-load example, a supplier who located both refusals may already have made the choice the recipient was to learn.

##### C.40:4.2.2 - Can the order of arrival hide every revealing trial?

A trial result may reach the checker when you submit it alone and disappear when you submit it with the rest. Could an allowed order of arrival hide every trial that would expose a particular fault?

**Start with the fault.** Derive the expected results from the requirement. Try the checker on deliberately faulty results (A.1.1 §5.1). Mark each trial that would expose this fault on its own. Check that it will still do so among the others. A selector in the running system may have no way to tell which trials you marked.

Suppose a service keeps the first arrival in each group and passes just those trials to the checker. You know the finite set of trials, their groups and the partial order of arrivals. Each trial arrives once. Any sequence that respects the required precedences is possible. Neither the groups nor the trial results depend on that sequence. The aim is to get at least one revealing trial through.

**Try to hide every revealing trial.** Work with the order at the selector. A later report may list the trials in a different order. Start with an empty list.

1. Among trials still to place, find those whose required predecessors are all on the list. From these, take any unmarked trial or any trial from a group already on your list. Append it to the list.
2. Repeat until you finish or cannot place another trial. If you finish, try that order. Each group starts with an unmarked trial, so the service will discard every marked trial.
3. If you get stuck, every permitted order delivers at least one marked trial. To see why, suppose some order could hide them all. Take its first trial still missing from your list. All its predecessors are already on your list. If it is marked, an unmarked member of its group precedes it in that order and is also on your list. Either way you could place the trial. You never need to backtrack.

**Example of a guarantee lost when one ordering requirement changes.** Two stations, A and B, each submit two trials. In one the command is still pending. In the other it has been acknowledged. The code under test reports every command as acknowledged. Either pending trial exposes this common fault. The service keeps the first trial from each station.

Suppose the pending trial from A must arrive before the acknowledged one from B, and the pending trial from B before the acknowledged one from A. These are the only restrictions. You cannot even start the list above. The first arrival must be a pending trial, so the checker will detect the common fault.

Now drop only the second restriction. Send A’s acknowledged trial, A’s pending trial, B’s acknowledged trial and then B’s pending trial. Both stations still contribute a result. The checker sees no error.

Could you still detect the fault with two checks? If the selector knows the actual feedback history, it can keep the first pending trial and the first acknowledged one. Grouping by the status reported by the faulty code would lose that distinction again.

**Back to what the selection must preserve.** To require a revealing trial from each station, repeat the argument with just one station’s revealing trials marked at a time. Even the original order constraints let B’s pending trial arrive first, followed by A’s acknowledged trial. Then A’s pending trial is lost.

**Revising the selection.** Recover which trials the generator can produce and which arrival orders the service allows. If a change can admit an order that hides the fault, give the next developer that order and the requirement that makes the loss matter. Could a different grouping keep a revealing trial using only what the selector can observe? Check it against each fault of interest. Reconsider the marks whenever the checker changes (C.40.OP §4.4.1). If processing a trial changes which trials can arrive next, or if only a combination reveals the fault, reconstruct the possible continuations and test their joint effects. Use §4.8 when a model can help you choose how to respond.

##### C.40:4.2.3 - Which selections can the successor still make?

After replacing a service, can a developer still obtain **each old selection on request**? Use the same finite cases under §4.2.1. For each arrangement recover fixed answers and independently editable rows (step, distinguishable input). A step may see different distinctions after transfer.

**Let every editable row pass.** Call the survivors `P`. For each editable row r find the group `D(r)` in P it alone would stop. Refusing at rows R delivers exactly

`P ∖ ⋃{D(r) for r in R}`.

Each loss occurs at the first applicable refusal.

**Test the replacement** on P and on each old single refusal in turn. Pass just the editable rows needed by the target cases. Check exact agreement. Every successful rule must pass these rows. No rule can rescue a target blocked at a fixed step or stop a surviving outsider while passing all targets.

If all succeed, combine the rules for P and the desired refusals. Pass each row exactly when all those rules pass it. This intersects the selections as required. Test both directions for equality. Inputs must stay fixed if reached. Permission for just one edit could preserve either refusal alone and lose their combination.

**What to keep.** For selections alone retain P and scan distinct nonempty groups smallest first. Drop any covered by smaller retained groups contained in it. Their union replaces it even in the test. Each remaining group is indispensable to generate exactly these losses by union. Otherwise proper subsets would generate it, each built from smaller original groups. Even n singletons give `2ⁿ` selections.

**Can pairs tell us which choices go together?** For each case x in P that an editable row can stop, compare the groups containing it. Is there one contained in all the others? If so, we must lose at least that group to stop x and can lose exactly that. If this holds throughout, combine these refusals. Individually possible decisions conflict only if one would keep a case another must lose.

**How to find the missing question.** If x has no least group, take two distinct groups minimal by inclusion among those containing x. Pass all of P, then try each refusal alone. Combine these three selections as in C.39.SMS §4.3.4. The repeated decisions would lose just the intersection. Stopping x needs a group containing x inside that intersection, impossible by minimality. Find which inputs would have to become distinguishable (§4.2.4).

**Before surrendering access**, secure the means to realize the selections. A redundant group can become indispensable when a step freezes (B.2.3 §5.2). Who can test a change and still cancel it when the answer arrives (C.27.RTA §4.4.1)? Hold irreversible decisions fixed and derive the choices again. For an actual refusal use §4.2.1.

**Which permissions suffice?** Suppose we learn the target before setting the rules. Each permission lets us set every row of one step independently or leave it alone. Take P and each retained group's target in turn. Require the target and forbid all cases outside it. Collect the lists in §4.2.1 using the new rules. An impossible target defeats transfer. Otherwise meet every list. Each is necessary for an old selection. Together they suffice by intersection.

##### C.40:4.2.4 - Which findings can share a signal for the next attempt?

A reviewer finds a missed fault. Can the same “revise” signal serve several findings?

For one round under §4.2.1 let each report specify what must pass, must stop or may do either. Keep cases and local inputs fixed. Before selection all k editable steps learn only the common signal about the report. Each can set its own rule per signal. Other steps keep known rules.

**Pool reports sharing a signal.** As in §4.2.3 pass just the editable rows needed by any required case. If this fails for one report alone, even full disclosure fails. Change the arrangement or the requirements.

**How many reports force a conflict?** One can expose a fixed refusal. For a forbidden case getting through, keep one report forbidding it and at each editable step one requiring passage at its input. These `k + 1` or fewer reports cannot all share a signal.

For example, only the generator (by input) and checker (by source of the expected answer) can stop tests. Try the two minimal refusals in §4.2.3 for a boundary test against the previous release. Each would also lose a test the other saves. This suggests three reports.

1. Keep the boundary test against the specification.
2. Keep the interior test against the previous release.
3. Exclude the boundary test against the previous release.

For 1 and 2 pass all, for 1 and 3 exclude the previous release, for 2 and 3 exclude the boundary. Together 1 forces the boundary through and 2 the previous release, defeating 3. Two signals suffice. Pass all on 1 or 2 and exclude the boundary on 3. Even the generator alone can do that if the checker passes all, though then 1 and 3 cannot share.

**Change what the generator sees.** Return to two editable steps. Let the generator also see the answer source. It can now stop just the forbidden test. All three reports can share one signal. Every pair could already share. Restore the original inputs for what follows.

**Why the bound is sharp.** Let each of k steps see its own bit. Forbid all zeros in one report. Each of k other reports requires a proposal with zero only at its step. Together they force every zero through. Omit one requirement and its step can bar zero. Omit the prohibition and pass all.

**Back to design.** Meet the permission lists (§4.2.1) for every group's pooled requirements. To minimize signals with fixed access try one, then two and so on. Assign reports one by one. Adding reports cannot repair a failure. Exhaust the remaining assignments at one count before increasing it.

**Which facts and permissions should we obtain together?** Before handover, choose which facts to receive and which steps to be able to change. For a finite set of reports, suppose each available fact has a known value for each report. The values we buy form the common signal. All editable steps receive them in time. Without permission each step uses its known rule. The offers are independent, with fixed nonnegative fees paid once.

1. Group reports by identical values of the chosen facts. Try the rules above for each group. If a fixed step blocks a required case, we must buy permission to change it. If unavailable, no purchase works.
2. If a forbidden case gets through, keep the conflicting reports from the `k + 1` argument. List each available fact whose value differs within **those reports**. Also list each available permission to change a fixed step where **none of those reports** requires passage at the forbidden case’s input.
3. Every solution must buy at least one item on this list. Otherwise those reports still look alike. At every step either a required case forces the input through or the rule stays fixed and passes it. An empty list rules out a solution with these offers. A compulsory permission in step 1 makes a list of its own.

Do this on paper before buying. Start with no extras. After each failure find a cheapest combination covering **all** lists so far, reconsidering earlier choices (B.5.QD.CF §4.3). For offers priced at `cᵢ`, minimize `Σ cᵢ xᵢ` with `xᵢ` equal to 1 for a purchase and 0 otherwise. Require `Σᵢ∈L xᵢ ≥ 1` on each list `L`. Regroup the reports and try again with the new editable steps. Each list excludes the combination that failed. With finitely many offers this ends. The current cost bounds every solution from below, so the first success at that cost attains the minimum. Finding a cheapest cover can be expensive.

**Do we need the exact price?** Under these assumptions we can try all offers together on paper. Ignore an extra fact or keep an old rule wherever useful. If the arrangement works, remove expensive items one at a time, keeping each removal that still passes the whole test. This gives a price we can attain. Take any disjoint collection of the necessary lists and add the cheapest fee in each. No single item can pay for two of these lists, so this gives a lower bound. Stop when the bounds settle affordability.

**Return to the three reports.** The generator is editable. The checker passes everything. The right to edit it costs 2. Learning whether the report concerns an interior test costs 1. Learning whether it forbids a test costs 4. Reports 1 and 3 require either the checker permission or the fact costing 4. With both steps editable, the three reports together still require some distinction. Pay 2 + 1. On an interior report pass everything. Otherwise exclude the previous release. If the interior observation will be unavailable, pay 4 instead. Have the generator exclude the boundary on report 3 alone.

**Back to the handover.** Who could still obtain these facts after the change (B.4 §4.4)? If acting changes what anyone can observe, follow the histories in C.43:4.3. For what the service actually received and used, see B.2.5:4.1.

##### C.40:4.2.5 - How does the capacity for further variation change?

*What can vary, and by what means? → Which differences arise during development? → Which differences matter to selection? → What actually contributes to the next generation? → What can now vary that could not vary before? → What can we now learn to judge?*

**Which evolutionary algorithm would work best?** If the goal is one winner, compare the methods at the required task and budget (C.11). If fitness improves during a run but the next population starts where the last one did, first ask what starts again. Is it an independent restart? Otherwise trace one generation. Which variants arose, which could pass and what did the successors receive?

Even an unchanged rule can generate new behaviours from different starting material. A new operation can also leave every score unchanged on the present test.

**What can give rise to a relevant difference?** To ask about *evolvability*, specify the material, its development and the variation that matters in the environments in question. Trace what passes on, what develops from it and what selection can detect. Work back from the desired difference to ways of producing it (§4.11). Stronger selection cannot supply a difference no variant can express. If variants already differ, can we tell?

For deliberate change hold the design fixed and vary the means, then reverse the comparison. Where they depend on each other try changing both. What must survive? Distinguish a design feature, an agent’s capability (A.2.2) and the effort required (C.25 §15.4). Physical possibility can still leave a device to invent and a way to restore it for repeated use. A new operation can make a change possible, a familiar cue make it frequent and a new problem make it valuable.

**How could two ways of changing give the same result?** Look for compensation. One contribution changes and another offsets it. Keep the achievement fixed and follow what had to adjust. For a known correcting operation, work back from the accepted result. Could two different first attempts require the same recorded correction and leave the same result? If so, seek an earlier reading. Otherwise the result and correction identify the first attempt among the possibilities. A record that an editor replaced a passage need not say what it replaced.

**Turn correction into variation.** Which change recurs? Try generating the corrected form directly. Where would the old proposal have been better? Use that difference to invent a test. If the new generator can no longer produce the old form, make the correction optional for study or preserve another source. Keep necessary protection in use. An improved generator can otherwise deprive its successor of the very comparison that would reveal when to revise it.

**Distinguish what formed the response from what sustains it now.** Compare different preparations in common conditions of use. Now keep the preparation and change those conditions. Where each preparation works in its own setting, exchange settings. If the better performer changes with the setting, compare keeping both with making one adaptable. A single exchange can refute universal superiority. It need not establish a reversal. To explain the difference, account for who survived to be compared, what they brought with them and what they learnt during comparison.

* In *eco-evo-devo*, the environment can affect both the formation of a trait and which forms persist. Compare how a genotype is expressed across environments (its *reaction norm*). Conserved traits can conceal changes in how they develop. Establish descent and evidence of inherited change separately.
* In *neuroevolution*, compare starts, then adaptation under like training. Equal starts on a test can hide different rates of learning. Even if learnt weights are reset, training can affect which parents contribute. Copying the weights opens another route.
* In *cultural evolution*, which demonstrations were available, what practice did recipients reconstruct and what could they demonstrate in turn (C.36 §4)? Change access during learning, then during use. Can the next group restore the conditions for learning? A practice may persist because successive groups keep rebuilding its support.

For one continuing agent ask what endures and what can now change. For population change trace contributions between generations (E.10.DEV §4.2). [Use the difference to invent a way to search](https://fpf.tools/Library.Reference:9.1.1.1).

**When the evaluator learns too**, separate the purpose of the test, the observations it uses and the way the evaluator judges them. A generator can expose a distinction the evaluator misses. If the evaluator learns to recognize that difference, a different set of starting points may survive for further variation. To claim that the two developed together, trace each influence on the other. If only the set of challenges changed, try the earlier evaluator on that set first. To claim better judgement, recover the grounds for judging the same proposals independently of the two verdicts. If the purpose has changed, find which observations still answer both questions (§4.6). Follow the change back to earlier decisions about what to generate, examine, retain or discard (E.23 §4.1a).

**Selection or transmission?** For the Price equation compare like scores. For example, estimate the chance of a useful new behaviour at given effort against a fixed repertoire, criterion, observation and support. Allow the operation itself to vary when it is inherited and at issue. Probabilities need evidence or a model. Reachability may need only the possible changes.

**Who supplied the next generation?** Trace what each successor received. Inherited material or a demonstration can earn its source a share where mere resemblance cannot. [Recalculate the old mean](https://fpf.tools/Library.Reference:1.1.9) as if predecessors were represented in proportion to those contributions. The difference from the old mean is the selection term. Compare successors with their own sources to recover change along the lines of transmission.

Let `uᵢ` and `vⱼ` be predecessor and successor scores, `pᵢ` and `qⱼ` their respective shares, each generation summing to one. Assign source contributions `cᵢⱼ ≥ 0` on the evidence, with `Σᵢ cᵢⱼ = qⱼ` for each successor. Predecessor i supplies `aᵢ = Σⱼ cᵢⱼ`. Inserting [the intermediate mean](https://fpf.tools/C.16.IR:4.4) `H = Σᵢ aᵢ uᵢ` gives

`Σⱼ qⱼ vⱼ − Σᵢ pᵢ uᵢ = Σᵢ (aᵢ − pᵢ) uᵢ + Σᵢⱼ cᵢⱼ (vⱼ − uᵢ).`

Reweighting and change along links can cancel. Given both means and the predecessor scores, the total contribution per **distinct score** suffices for the split. Moving credit between equal scores leaves H fixed. If credit could instead pass from a lower to a higher score with nothing else changed, the split is open even with both means known. Recover particular links to explain who influenced whom. Investigate surroundings and mechanisms separately.

Rescoring the same successors on a comparable scale adds `Σⱼ qⱼ (wⱼ − vⱼ)` for new scores `wⱼ`. A changed selection could have produced different successors. Reconstruct that selection.

If credit cannot be divided, try the joint source as a unit on both sides or keep just its dependencies. Do not invent ancestry for an independent discovery. For an unassigned share `rⱼ = qⱼ − Σᵢ cᵢⱼ ≥ 0`, centre all scores on the predecessor mean. Add `Σⱼ rⱼ vⱼ` in these centred scores to the right side. The assigned and unassigned terms now use the whole successor share. Missing attribution alone cannot establish independent discovery. If the scores no longer mean the same thing, name the newly possible change (§4.3).

**Across timescales**, what did the fast adjustments leave in the more persistent structure? Two histories can give the same present performance and leave different ways of adapting again. Can the retained state stand in for the history? For histories grouped together, check that the same choices and information remain available to the chooser. For each choice, derive the possible pairs of next observation and next retained state, or their joint probabilities when those matter. If they agree across those histories at every reachable step, the same update gives the same possibilities or probabilities for any finite continuation under the same rules of choice. This covers the distinctions the comparison preserves. Include hidden costs or loss of capability when the conclusion depends on them. At a divergence, recover the missing distinction (A.3.3.PI §4.2.1, C.40 §4.12.1). Reconsider the comparison when a new operation becomes available.

#### C.40:4.3 - Coupled problem-and-solution search

Enter here when problems and available ways need development together. C.40.CD supplies the full Method: recover a sought result and usable construction, form a consequential changed question, adapt the obtaining operation, establish what follows under the target conditions and use the outcome to choose the next question or use.

Keep the original receiving requirement connected to any narrower or exploratory problem. A partial target result may permit one useful comparison while another needed comparison remains unsupported. The next inquiry follows that remaining condition or another worthwhile use of the new construction.

Use section 4.1's material-changing and examination operations where needed. A sufficient existing answer can finish the work. B.5.QD constructs a missing question; C.39.RO constructs an operation for changed or combined use. C.40.CD connects those results through target application and preserves the conditions for a useful continuation.

When a construct's unfamiliar response must become a useful reproducible application, C.40.CU connects the needed probe, application, arrangement and receiving use. It can stop at a bounded response or conditional construction, and returns to this pattern for further worthwhile variation. Ordinary material development does not require that larger question.

#### C.40:4.4 - Use stronger claims only when they matter

A few explained variations need no formal archive or front. Use C.18 when retained exploration value, lineage, possibility-space change or a non-dominated front is claimed. That account records the relevant relations; it does not perform generation.

C.19 supplies continuation policy for a live search pool, while C.11 supplies a local choice. C.38 supplies comparison of complete-enough ways for one result. None converts material retention into current selection or permission to use the result.

For assurance-bearing use, identify the material, performed operation or still-proposed operation, examination basis and receiving conditions precisely enough for the claim. An observed difference, its evaluation, a proposed explanation and a claimed later effect need their own support.

#### C.40:4.5 - Develop against opponents that adapt to the current way

Use this branch when a useful way must respond to another participant's actions and a fixed collection of challenges no longer exposes its consequential weaknesses. A simulated opponent, a test generator or an authorized exercise team can search for those weaknesses. Prefer fixed representative trials when they already answer the question; maintaining adaptive opponents adds work and can reward behavior irrelevant to the receiving use.

Begin with the interaction that matters. Specify what each side can observe, when it acts, which actions are permitted, how the interaction ends and which outcomes receiving work values. Give the challenger a way to produce a meaningful difficulty within those conditions. A challenger that wins by exceeding the permitted load, seeing private future choices or exploiting a simulator error has exposed a setup defect unless that condition belongs to the intended use. Developing another participant's behavior changes the conditions faced by the candidate; it need not change what counts as a useful result.

**Build an informative first interaction.** Start with a challenge the available way can engage with, so different variations can produce distinguishable outcomes. If every attempt fails before the operation under development can act, simplify a named condition or supply the missing prerequisite. Retain the original receiving requirement while using that easier development case. Choose the challenger's objective separately from the candidate's objective: negating a candidate score can reward early termination, wasted effort or another event that teaches nothing useful.

**Alternate development with an intelligible comparison.** Hold the candidate fixed while finding a permitted response that defeats or strains it. Examine the failure mechanism. Then hold a selected set of challenges fixed while changing the candidate to address that mechanism. A search algorithm, a subject specialist or a team can construct the variation; the representation and changing operation must permit it. Several fresh starts, different initial conditions or different allowed strategies can expose weaknesses that one continuing opponent misses. If teams participate, examine the interaction of their strategies as well as individual performance. Alternation is an affordable default, not a requirement that every interacting population update in this order.

**Keep challenges for what they reveal.** Preserve executable opponents or sufficiently complete exercise instructions, initial conditions, observation rules and meaningful failure cases. Include earlier challenges that expose different weaknesses, even when they no longer defeat the incumbent. Recheck proposed replacements against them. Sampling from a growing collection limits recurring cost, but rare failures can disappear from the sample; retain protected cases when their loss matters. Remove redundant cases only relative to the candidate set and conditions used to establish redundancy. A later way can fail on an old challenge that today's way handles, so a presently weak opponent is not universally dispensable.

**Choose on a common basis.** Compare the incumbent and proposed replacement against the same declared opponents, conditions and outcome rule. For a stochastic interaction, use enough repeated trials to distinguish a useful change from the uncertainty relevant to the decision. Keep individual outcomes or failure classes visible beside any aggregate. A weighted average answers a question about that weighting; a worst-case requirement needs its own comparison. Cyclic advantages can make different candidates useful against different opponents without providing one best candidate.

Separate success against the latest opponent from success against retained opponents. Establish why the evidence or argument supports the broader claim. When empirical generalization remains uncertain, use opponents or situations outside selection that distinguish the relevant possibilities. A reserve repeatedly used to select replacements becomes part of selection evidence. It is no longer an untouched final test. Broader success supports the examined family and conditions; it does not establish superiority over every possible opponent or indefinite progress.

**Use the result and revise locally.** Return the usable candidate, the challenges needed to reproduce its strengths and failures, the comparison and its limits, and the next justified use or development question. A specialist can be retained for its supported situation while a more broadly useful candidate is selected elsewhere. Include challenge construction, repeated interactions, retained material and independent examination in the cost comparison. Stop when the receiving result is sufficient, no informative permitted challenge can be obtained at worthwhile cost, or the interaction has become irrelevant to the receiving need.

If the required outcome or evaluation procedure changes, use E.23:4.1a and A.19.ECS:4.5 for the affected comparison. If only the opponent changes, rerun the candidates against a common relevant opponent set before calling the score change improvement. If the challenger defeats the task formulation rather than the candidate, return that condition to C.40.CD instead of treating impossible demands as productive pressure.

#### C.40:4.6 - Develop a set of challenges and ways of handling them

**How do we find a new challenge when everything works?** Use this when what we learn by trying solutions can change which tasks we pursue. Keep a familiar test. Choose a change to the starting material. What would the test say after the change? If variants tied on all our readings part company, we have [a new question about the parents](https://fpf.tools/B.5.QD:4.2.2).

* **Select for the present task.** Suppose we must make that edit once, with a predictable effect. Either parent passes now. Only the first would still pass. Keep a way to obtain and edit the first. To investigate why the edit works, we may need both. For further edits [compare continuations](https://fpf.tools/C.40:4.12.1). Preserve the means to try and judge them.
* **Make prediction the task.** On which parent will this same edit work? Can we tell *before* consuming the material? Both parents can now teach us something. What can we see before the choice? If that stays the same while success changes, no rule on those observations alone can always tell. Seek an earlier sign. Another preparation or [an edit that works either way](https://fpf.tools/C.39:4.3.4) can solve the design problem while leaving the original prediction open.
* **Change generation and selection together.** Generate attempts that look alike to the predictor yet respond differently to that edit. Seek them among rejects too. A test that admits only successful edits can remove the very evidence of a mistaken prediction. Obtain the actual result independently. Use a fresh comparison before relying on a learnt rule. When selection starts using predictions, which attempts will stop providing evidence?

**Choose a challenge worth developing.** Start with one task and a way of attempting it. Recover the inputs, operation, intended effect, conditions and grounds for judging success. Vary something the field lets you change (§4.1), such as an input grammar or a tool available to the learner. Keep the original challenge and candidate until you can compare. Ask three questions.

* **Could we tell success?** If the generator also supplies the judge or reward, how could a candidate exploit the score? Does the task allow real success? Seek an independent requirement, contrast or model. Running the task establishes only that it ran there. Develop a missing evaluation (A.19.ECS) or retain the proposal as unverified.
* **Could we learn?** Try the inherited way or a cheap alternative. A partial construction, known prerequisite or reason for failure can locate a feasible next step. An intermediate score can guide selection. Even success half the time can reflect chance alone. Compare learning across attempts on common ground. Failure today can leave both feasibility and the task itself in doubt.
* **What would it add?** Which distinction, construction or transfer might we gain over what we can already do? A model’s estimate of interest helps only to the extent that it serves the intended use or someone’s warranted preference (E.10.INT, C.17).

Repair or drop an unworkable challenge within the effort limit. Vary a redundant one. Keep an easy one for regression or further variation. For valuable work beyond reach, recover the obstacle. Improve prerequisites, feedback or the candidate before raising difficulty. If we supply a prerequisite, credit the learner only for what remains.

**Try transfer before investing further.** Develop a way locally until you can interpret the result. Keep different successes and informative failures. Try a useful operation, artifact or starting point on the task it could help. Compare direct reuse where sensible, then an affordable adaptation, with what works there already. A person may need practice and support to act on a description.

Keep the incumbent, adopt the transfer for that use, retain alternatives for different conditions or return a missing contribution. If transfer makes the challenge easy, reconsider further effort. Keep the solution even if only for regression or as a parent.

**When one way must retain the whole repertoire**, compare that same candidate across the needed tasks before and after each change. An archive of specialists answers a different question. Look for gains, losses and noise under comparable conditions. Use a proof or decisive case where possible. Repeat uncertain trials where the answer could change the choice.

For a fixed receiving use, compare development results with performance there. Local gains alone may expose poor transfer or unrepresentative tasks. Success in use despite low practice scores may expose an unnecessary exercise. Keep representative trials in view and reserve independent material for claims that require it.

Keep the previous candidate for comparison or recovery if needed. Practise lost tasks again. Choose how much to practise new ones by the likely gains, costs and risk of forgetting. Reduce practice on mastered tasks only where retention permits. Renew stale results. Try the repair, recheck affected tasks and use, then revise the allocation. If gains keep displacing required skills, check for conflicting demands. Try a richer operation, learn when to switch or justify narrowing the use. Resampling alone cannot settle a conflict.

**Which tasks should we keep?** When task parameters miss important differences, compare the responses of the same repertoire under the same conditions. One way succeeding where another fails can reveal a new opportunity. Keep which way did what. Replacing a way can change which tasks look alike. Update the comparison even if the generator still describes tasks as before.

Keep the materials, outcomes, grounds, candidate and adaptation needed to continue. Use obstacles and the differences between successes to propose the next tasks. Separate the cost of retention (C.18) from funding active lines (C.19). Limit live tasks and transfers by their contribution and full burden. Stop when the result suffices, the next gain costs too much to acquire and retain, or a fixed suite, specification or curriculum already serves.

Use C.40.CD when the question changes, §4.5 when a challenger must respond during interaction and E.23 §4.1a with A.19.ECS §4.5 to revise evaluation.

#### C.40:4.7 - Develop a way by what its use produces

**Which should I keep, the result, the way of obtaining it or the means to vary that way?** Choosing a schedule and discovering a rule for making schedules on further inputs are different searches. Stop with a known solution, deduction or small comparison when sufficient.

**Connect generation to use.** Vary a heuristic, learning rule, loss, setting or program. How will you represent and change it (§4.11)? Tuning works within a form. A different formula, operation or connection can open another family. Start with consequential changes you can afford to make and examine. Include the current method if usable. For a missing operation use [C.39](https://fpf.tools/C.39:4.3.4). For comparison use C.38.

Apply each candidate to the task inputs. Keep the method, starting conditions, resulting schedule, model or other change, and judgement of its value distinct. Search uses that judgement to decide what to vary next. A proof or earlier result may already settle it. To investigate a response, choose trials on which the alternatives might part company.

What may the candidate see? What will you use for assessment? A learner may train on one collection and face other work in use. Cover important failures as well as aggregate performance. Repeatedly consulting a reserve to guide changes makes it selection material. Give grounds for reuse over the promised range.

```mermaid
flowchart LR
  A[Candidate way and starting conditions] --> B[Apply the way to task inputs]
  B --> C[Produced artifact or changed state]
  C --> D[Judge the receiving result]
  D --> E[Choose a variation, retain, or stop]
  E -->|continue with changed material| A
  F[Cheap forecast or reduced trial] -->|chooses what to examine| B
```

A forecast helps select trials. Judge proposals by what they produce. For prediction alone use C.29.

**What should change together?** Allow each form its own tuning where it would have that in use. Compare fixed, tuned and redesigned methods where it matters. More settings can cost more than they save. Include tuning, initialisation, data preparation and support on both sides. Pass on what the method depends on.

A training loss guides updates. The intended use supplies the criterion. A higher loss or slower early learning can still yield a better model. Repair faulty assessment (A.19.ECS, E.23) before optimising against it. If the requirement changed, revisit the task (C.40.CD).

**Why have useful proposals stopped appearing?** Try one known to qualify. If the recipient can use it, [check generation and assessment separately and together](https://fpf.tools/C.40:4.2). What displaced a proposal that passed? Repair the comparison or reference collection if it missed a useful contribution. If work still cannot start, check knowledge, access, authority and means. One successful repair can leave other obstacles. Compare with the cheapest sufficient repair.

For the next trial distinguish novelty against the archive, current suitability and promise for development. Promise may justify a trial. Credit an advance for what the construction or trial establishes, including its cost.

**When full trials cost too much**, use what you can derive first. Combine shortcuts only if their joint losses are acceptable.

| Arrangement | How it saves work or waiting | What must remain visible |
| --- | --- | --- |
| Restrict the representation | Try fewer implausible changes. | What useful failure would send you outside that repertoire? |
| Reduce the task or trial | Try more candidates. | Ranking can reverse. Justify transfer or compare at the intended scale. |
| Forecast from features or an early trace | Select costly trials. | Keep forecasts apart from outcomes. Revisit errors and changes of regime (C.29). |
| Resume a state | Reuse work. | Which advantages depend on the inheritance? |
| Use results as workers finish | Reduce waiting. | Faster lineages can get more chances. Would waiting change selection? |

**Which proposals might never get a hearing?** Fit the forecast on features available before the decision and completed outcomes in the relevant regime. Choose a trial, finish it and update the forecast. An early stop can hide late gains. A rule learnt on fast starters may keep excluding a whole slow family. Finish a revealing trial, allow for uncertainty or broaden calibration. Suspend reliance under changed conditions until justified. Rejecting a proved type error needs no forecast. To reuse a result, establish the required equivalence. Agreement on a sample covers only that sample.

**When trials run in parallel**, keep enough independent work ready. Track each pending candidate and returned result by identity, version, task, start and allowance. Compare like conditions, select parents and send replacements while others run. Small batches favour prompt adaptation. Larger batches can reduce the advantage of speed. For fixed trials compare waiting for a set count with choosing when to stop as reports arrive (B.1.5.RS §4.3). If different offspring get tried, follow that branch (§4.8.3). Refresh stale parents when they cost progress. Compare quality and total work alongside elapsed time.

**Where should the next trial start?** Work back from the claim. Comparing trained models can start with the models. Comparing learning rules from scratch includes initialisation, training and use under the agreed allowances. To improve the product, [inherit a successful state and vary the settings](https://arxiv.org/abs/1711.09846). A good finish can depend on the earlier rule. Pass on the trajectory or the means to resume it. Judge the final settings from scratch by a derivation, earlier evidence or trials covering that start.

**Why can a poor rule finish ahead?** If each update removes a fixed fraction of the remaining error, the final error is the inherited error times the fraction left at each step, multiplied over the steps. A small enough inherited error can outweigh slower improvement. Compare equal numbers of steps from the same positive error under this law. If you only need the known target value and can set it directly at lower cost, do so.

**Can I learn from a change and try another from the same parent?** [Keep the finding and recover the choice](https://fpf.tools/C.39:4.3.4.3). Keep the score for selection. To branch from a training run, preserve the weights and whatever else the next update reads. Equal weights can conceal different momentum. If the update uses it, restore it too or compare deliberate restarts. A changed architecture may need conversion. Copying instructions cannot reproduce a person’s skill, experience or fatigue. Use feasible preparations and method trials (A.3.1.WT) with people. State where identical starts are unavailable.

**Which parent can I let go?** For an improvement already specified, one affordable route may suffice. To learn *which change works better from that start*, can you still make both attempts and compare their effects? If the first consumes the only parent, keeping it until that trial is insufficient. Before selecting, protect another start, devise a return or find evidence that settles one outcome without spending the parent. [Limited means for testing offspring](https://fpf.tools/C.40:4.11.2) can leave the comparison itself a new problem. If you learn to reproduce the start, revisit discarded parents. A line of descent useful only for one contrast may now be the cheapest way to study it.

**Must the rule also sustain or repair what it produces?** Separate reaching a result, maintaining the required function and restoring it after specified disturbances within budget. The configuration may change. First try a known rule or small comparison. Otherwise run longer and judge the function at several times. A first success can vanish. A late success can hide a lapse.

**Develop from a pool of continuation states.** Long trials can cost too much, particularly when keeping a computation for a backward pass. Save states you can actually resume, including hidden state and conditions. A score or picture may be insufficient. If needed, provide a way to resume or use long trials. Restarting saves the earlier computation but can change the learning update.

1. Seed a bounded pool with permitted starts. Run the current rule on an affordable selection for a chosen interval. Judge the resulting states in use. Use that feedback to compare variations or update the rule if you can obtain the inputs to its learning procedure. A whole outcome can guide learning without prescribing local actions.
2. Feed states back as new starts. Include formed, incomplete and failed states where continuation matters. Select for the range you need. Easy successes can hide a failing family. If creation matters, keep training or testing from original starts too. Storing them alone changes nothing. Retain how each state arose. If its meaning or requirements change, rebuild or justify conversion.
3. For recovery, disturb some states as permitted. Keep undisturbed comparisons. Can the rule recover within budget and keep functioning? Test movement if that is what matters. A matching shape may fail. Change the rule or its support and retry affected starts. To extend a claim beyond development trials, examine further conditions. For indefinite persistence seek grounds such as an invariant.

If damage erases which restoration is needed, supply a target, surviving cue or qualified help. If it removes the means, restore actuation, material or energy. Training alone cannot supply them. Stop with a sufficient rule, supported continuation or the specific missing contribution.

**Learn from the histories the learner produces.** Even a small error can take a learner beyond the expert demonstrations. Keep a fixed dataset if sufficient or use a cheaper direct rule.

* Run the candidate in the permitted interaction. Keep the observations and actions it causes. At a consequential history, ask an expert, model or other qualified source for an action, distribution over continuations or component output. A correction changes the continuation. Obtain its consequences through a new run or justified model. The observed outcome belongs to the action actually taken.
* A teacher may see a simulator’s hidden state. Pair its advice with information the learner will actually have. If the learner forgot a telling observation, restore access or memory. If entire observable histories coincide but require incompatible actions, improve observation or assistance, or narrow the use. Fitting conflicting targets will not supply a distinction. Check that access and timing again in use.
* Fit a suitable learner and run it again. Obtain targets on the new histories. Retain relevant earlier work and protect required behaviour. Stop on adequate performance in use or when further learning costs too much.
* Can the teacher still help on these histories? Keep a teacher that suffices. If it needs adaptation and you can legitimately retrain it, try several continuations from the same history reached by the learner. Judge completed outcomes, use that feedback to train the teacher and return it to the next round. Repeat as the learner changes if worthwhile. Otherwise find another source or mark the gap. Better outcomes leave the accuracy of individual instructions open. Count collection, targets, fitting and interaction. A model trial covers its own setting. Examine physical use on its own terms.

**What did the search discover?** Return the trained product if that suffices. For a reusable method supply the construction, initialisation, support, settings or adaptation rule, comparison, important failures and grounds for its reach. What depends on the search setup? Prove a simplification preserves the computation or compare again under the conditions of use. A strange instruction can carry the gain. Remove a step or separate contributions only when the revised method still delivers.

Compare development cost, cost per use and delay separately. Count construction, short, full and repeated trials, tuning, prediction and its upkeep, saved states and examination in use. Collecting features can use up the saving. Less waiting can mean more work. Keep a sufficient method or conditional alternative when improvement costs too much. Reopen comparisons affected by new inputs, training horizon, help or criterion.

#### C.40:4.8 - Search for a way to act through a model of its consequences

Use this branch when actual trials of many action rules are costly, slow or harmful, but an obtainable model can help select a smaller number of worthwhile candidates. The search develops a **policy**: a rule choosing an action from information available when acting. A predictor instead estimates what follows from an action in a context. Choosing the prediction with the best number is not yet constructing, performing or validating that action rule. A small direct comparison, an adequate known policy or an exact solution can finish the work without this arrangement.

**Connect the action rule to the consequence account.** Name the contexts, allowed actions, outcome meanings and receiving choice. A context contains observations or remembered information available before the action. Distinguish controllable settings from conditions the practitioner cannot choose. For repeated decisions, preserve the transition, observation timing, resource use and accumulated consequences in the policy's state and update account. A fixed sequence and a rule reacting to later observations can produce different results.

Write the two roles as `a = π(c)` and `o_hat = P(c,a)`. The first returns an action; the second returns a modeled outcome, distribution or bound. Give π a representation that can be applied and varied: a table, conditional procedure, rule set, parameterized function or another suitable construction. Include an understood incumbent where available. The professional Method must supply how to perform each returned action; changing a policy description does not make new equipment, access or skill available.

Choose what P must return for the intended comparison. A one-step response can be iterated only with a sufficient update of context and relevant uncertainty. A predictor of total return already summarizes a continuation under its training conditions; repeatedly adding its outputs can double-count that return. A terminal score cannot supply an omitted trajectory constraint. For several outcomes, retain their trade-offs and any protected conditions. A penalty permits violations; an action restriction excludes them only insofar as its enforcing operation works. An aggregate improvement can conceal a loss in a context or for an affected party.

**Obtain a model for the receiving use.** Recover observations as matched context, action taken and resulting outcome, including timing, selection, censoring and changes of regime. Train or fit P with an applicable learning or modeling Method, retaining its required input meanings, fitting criterion and qualification conditions. When replacing an expensive simulator or source model, construct or obtain a cheaper response that preserves the comparison needed; state the substitution limits and the condition that returns an unsupported query to the source. Keep a source call when no adequate substitution is available. Preserve this distinction: agreement with a simulator supports the simulator's response, while agreement with observations addresses the modeled phenomenon. Neither automatically identifies what an untried intervention would do. Use C.28 and the corresponding subject model when that intervention claim matters.

Keep the inputs available during policy use separate from information used only for assessment. When a proposed action is available, record it separately from the action performed. Fit on the latter's outcome. An action chosen only in favorable conditions may appear better because of those conditions; merely adding more such records can preserve the error. Where the intervention consequence is unidentified, the useful output can remain a conditional model comparison or a question for a discriminating trial.

Assess the model where the search will use it. Compare relevant response errors, constraint crossings and ordering of candidate actions, not just an overall prediction average. Include withheld contexts, histories or regimes according to the claimed further use. For an iterated model, test the horizon and feedback operation as well as one-step error. Optimization can drive π toward poorly supported combinations even when P predicted historical behavior well. Restrict that use, obtain an informative source response, or retain its uncertainty; repeating the optimizer does not repair the missing relation.

**Develop and compare complete policies.** Fix a common set or distribution of contexts and a common model version for a comparison. For each candidate π, compute its actions and feed those actions with the corresponding contexts to P. In sequential use, carry the modeled state forward and apply π to the information then available; include the chosen horizon and terminal consequences. Calculate the agreed outcome profile and action costs. Retain nondominated candidates when the receiver has not selected one trade-off. C.18 supplies the stronger front and archive claims; a finite search usually returns the best alternatives found, not an exhaustive optimum.

Vary promising policies using the representation's feasible operations, and repeat within an affordable allowance. A rule for one context can be combined with a rule for another; a joint action can combine operations inside the same context. Those are different search spaces. Check their joint conditions: two separately allowed actions may share a resource or interfere. Keep a sufficient incumbent and useful diversity so that the next model update does not leave only closely related candidates. Direct enumeration is preferable when the candidate family is small enough; evolutionary variation is one obtaining mechanism for a large family, not a condition for model-assisted development.

```mermaid
flowchart LR
  D[Context, actual action and observed outcome] --> M[Fit or revise consequence model]
  M --> S[Apply and compare candidate policies in the model]
  E[Compatible expert behavior, when useful] --> S
  S --> Q[Retain a qualified policy or trade-off set]
  Q --> T[Choose permitted actual use]
  T --> D
  Q --> U[Query the source model when it supplies the response]
  U --> M
  Q --> R[Return a bounded model-based recommendation]
```

These arrows show result use. The return through actual use is conditional on permission, feasibility and the needed evidence; a recommendation can be the current endpoint. A simulator test supplies a source-model outcome, not the observed-world data represented by D.

**Use uncertainty to change the continuation.** Decide whether the uncertain comparison warrants a source query, a limited trial, a conservative alternative or an unresolved answer. With supported response bounds, propagate them into the policy comparison. With fitted predictive distributions, compare calibration and proper scores on relevant observations and retain the population, horizon and selection conditions. A nominal interval at one fixed query is not a simultaneous guarantee over all policies searched. Common model omissions can survive an ensemble, and a narrow fitted interval can be wrong outside its supported regime.

For a retained point predictor, a residual model is one possible addition. Pair its predictions with known outcomes, form residuals `r = y − P(x)`, and fit a model for those residuals using the context and the original prediction. The corrected point is `P(x) + estimated residual mean`; the residual model supplies a conditional uncertainty account. RIO realizes this with a Gaussian process whose kernel is the sum of an input kernel and a prediction-output kernel, fitting its parameters to residual data. It leaves the original predictor unchanged. Its [primary method, §§3–5 and Algorithm 1](https://arxiv.org/pdf/1906.00588v5), supplies that numerical construction and its assumptions. A practitioner using it must distinguish uncertainty of a latent response from variation of a future observed outcome, choose the corresponding prediction, and assess the resulting intervals. Near-zero fitted training residuals do not establish small further-use error. A simpler empirical correction, a justified bound or a direct source call can be preferable.

For a multistep forecast, propagate the joint uncertainty through the update. Sampling a modeled next outcome and feeding it into the next step is one possible rollout; sampling independently at each step would lose a persistent shared disturbance unless that disturbance is retained. Quantiles of such rollouts summarize that model, not all possible failures of it. When the result changes a consequential action, examine the omitted dependence or regime before relying on numerical precision.

**Use expert material without claiming to transfer expertise.** This optional branch is useful when several people or existing programs already supply diverse workable policies. First agree on the input meanings, available observations, action interface and outcome comparison. Obtain their prescribed actions on contexts that expose both ordinary behavior and consequential differences. Keep permission and confidential information conditions in the collection arrangement. The submitted program or action record can be reused. To attribute the capability to another holder, establish what it can do with that material under the intended conditions.

When the representations are incompatible, fit each policy's behavior into a shared evolvable representation with an applicable fitting procedure, or translate it exactly when the finite cases and semantics permit. Compare the original and translated actions, the resulting outcome profiles and important exceptions before using the translation as a seed. If the original uses unavailable information, repair the common inputs, keep that expert as a separate callable supplier, or preserve the failed approximation. An average imitation score cannot establish preservation of a rare safety condition. Ask the expert or the receiving use which distinctions must survive; use those in the comparison. When the learned translation changes the histories it subsequently encounters, use :4.7 to obtain and fit targets on those histories, then compare the resulting behavior again.

Seed the search with the usable translations and preserve the originals for comparison and possible return. Recombination can retain different specialists in different contexts or combine useful action parts within one context. Mutation can explore beyond the submitted behavior. A mixture that only chooses whole expert outputs cannot express every such combination; it can still be the cheaper adequate alternative. If direct translation already returns a sufficient policy, stop there. Track derivation when the receiver needs to inspect origins, but re-evaluate the child: its ancestry does not establish its behavior, safety or the causal value contributed by an expert.

**Return to use, then revise what changed.** Return an applicable policy or a qualified set, the observations it needs, its action realization, supported outcome profile, material model assumptions and fallback. The decision maker may choose a trade-off or change an action because of a fact absent from the model. Recheck the changed action's feasibility and modeled consequences where useful. Preserve the reason for the change so that the next learning pass does not mistake it for the original recommendation.

Choose an actual trial or deployment only within its permitted conditions. Observe what was done and what followed; compare that result with the prior prediction and incumbent under the claim being tested. A failed source-model approximation returns to the operation that constructed the substitute and its comparison with the source; a failed account of the phenomenon returns to the model construction and its subject evidence. A changed objective returns to the receiving choice, not automatically to retraining. If a model is revised, re-evaluate retained contenders on a common relevant basis before comparing their scores across versions. Continued policy evolution can reuse material; it cannot make the old and new scores commensurate by itself.

Count model construction, expert querying and translation, policy search, uncertainty calculations, actual trials, oversight and recurring use. Stop with a sufficient known policy, a conditional recommendation or a statement of which action remains unsupported when the remaining search cannot justify its cost or risk. This arrangement develops policies and their consequence models together; repair of what counts as a valuable outcome remains the separate evaluation-development question under E.23 and A.19.ECS.

##### C.40:4.8.1 - Try a continuation rule against a bounded recorded history

Use this branch when earlier search has left costly, reusable observations and the immediate question is which continuation or stopping rule deserves a new actual trial. A recorded history can supply a cheaper, restricted response mechanism for :4.8. It does not predict an unrecorded outcome. Prefer a direct comparison when a few affordable trials settle the choice, or when preparing and maintaining the replay would cost more than the trials it could usefully avoid.

**Construct the history that the rule can encounter.** Recover the initial material and the attempts, with their predecessor states, performed actions, observations, examination results and costs. Preserve the conditions that gave each result its meaning: the performer and available means, evaluation, observation interface, relevant environment and timing. A final leaderboard without this connection cannot reconstruct sequential choice. Mark what was available before each decision separately from what became known only after an attempt.

Choose a finite action interface whose responses the records supply. One simple construction opens root branches in their recorded order and permits a branch to continue only to its recorded next child. The new rule may choose among already revealed branches, request the next root branch, or stop. This changes the allocation and order of recorded attempts, not their content. Other recorded structures can support a different interface, but every permitted transition needs its own corresponding response and conditions. Do not manufacture a result for an action merely because a similar action occurs elsewhere in the archive.

Implement the replay as successive revelation. Start each run with the same initial observations, undisclosed outcomes and reset rule state. Ask the candidate rule for its next action using only the information then available; reveal the matching recorded response, charge its recorded trial cost, update the visible history and ask again. The person or program selecting the action must not consult future outcomes, final branch ranks or a summary derived from those outcomes. Where a recorded limit itself reveals information unavailable in use, do not expose that limit to the rule as a predictive feature. A rule may have been developed using other histories, but its decision inputs still obey the declared interface.

An action outside the supplied transitions, an exhausted branch, or a changed material condition returns **no supported response**. This is not a failed trial, a zero payoff or proof that continuation is unpromising. Stop the supported replay there, narrow the question, or obtain the missing response through an allowed actual trial or a separately justified consequence model. Do not let one candidate exploit an archive boundary as a free oracle. A partial run cannot be ranked as a completed equal-horizon run without a justified comparison of that missing continuation. If you need to choose between rules, you may still be able to establish which would do better without knowing either final score (§4.8.2).

**Check what can be reordered.** A saved branch state can support independent continuation when the changed order leaves all consequential conditions fixed or represented. If earlier actions change a shared resource, another participant, a future observation or the performer's learned state, simply replaying the old outcome in the new order drops that dependence. Restrict the permitted order, supply an adequate transition model under :4.8, or return to actual trials. Likewise, a batch of separately recorded attempts is not a recorded joint attempt when its members can interfere. Changing the working performer, its instructions, tools or evaluation usually changes the response question; the old history then needs a new justification, not just a new selector.

**Compare at the scope the history supports.** Fix the history set, initial information, trial allowance, horizon and outcome comparison. Use the same restricted response mechanism for each candidate, including any usable incumbent. Keep useful trade-offs between outcome, recorded trial cost and other protected conditions. Charge replay construction and execution, development and selection of rules, examination and the intended actual trials separately from the trial costs taken from the history. Reducing recorded trial calls does not by itself reduce total development cost.

Keeping the incumbent among candidates can ensure that the selected recorded value is no worse on that same fixed comparison. It says nothing by itself about a new search. Repeatedly selecting against a known history can fit its accidents. Use histories held out from rule development when the intended claim needs them, and return the selected rule to a bounded new actual search before claiming improved real performance. An actual result can extend the history; once responses or evaluation change, compare retained rules on a common relevant basis again. E.23:4.1a governs a changed evaluation and the evidence that its earlier choices helped produce.

**Worked construction.** An organization has archived four independent, unit-cost prototype tests. Opening the first root branch produces A with value 4; continuing A produces A2 with value 9. Opening the next root branch produces B with value 6; continuing B produces B2 with value 5. Values use the same stipulated evaluation, and the useful result of a run is its best tested prototype. Root openings must retain the order A then B. The table below is the replay designer's complete record; a candidate rule sees a row's value only after requesting that row.

| Recorded attempt | Predecessor and action | Revealed value | Trial cost |
| --- | --- | --- | --- |
| A | Initial state: open next root branch | 4 | 1 |
| B | Initial state: open next root branch after A | 6 | 1 |
| A2 | Continue A | 9 | 1 |
| B2 | Continue B | 5 | 1 |

With allowance 3, both candidate rules first open A and B. The incumbent then continues the higher-valued branch, B, and returns best value 6 at cost 3. A candidate rule reserves its third test for the earliest opened branch, A, and returns 9 at cost 3. That is a reproducible difference on this record. The candidate's instruction must be expressible without reading the hidden 9; choosing A because the designer already knows that number is not an information-respecting decision. Even an expressible rule may have been fitted to this example, so this result selects a further trial rather than proving its advantage on future prototypes. Stopping after two tests returns 6 at cost 2 and remains an alternative when that result is sufficient. Requesting A3 has no recorded response and cannot be charged as an observed failure.

If the prototypes compete for a shared rig whose temperature changes between tests, the independent unit-cost construction no longer answers the reordered-use question. Retain a permitted order or obtain the affected outcomes. A lower replay score cannot settle that missing premise.

**Practising diagnostic judgement.** A learner can use an old problem-solving trace to practise choosing the next diagnostic question before its recorded answer is revealed. The usable result is an explicit choice rule, a justified comparison of its choices on the supplied trace, or a question for new practice. Remembering the solution leaks future information; a different trace or an external participant may be needed for that exercise. The replay cannot restore the learner's former knowledge, fatigue or learning trajectory. It therefore does not show how that person would have learned under a different sequence. Test the proposed way on new appropriate work, and keep its support and acquisition costs under C.36.RP rather than treating the person's capability as a saved branch state.

##### C.40:4.8.2 - Can I compare two search rules when a trial result is missing?

When you cannot finish a replay, you may still be able to choose which rule deserves a trial. **What would have to happen for the proposed rule to do worse than the one I would otherwise use?** Ask first which choices could differ. What would each rule have its user try, what would each user know by then and what could they still deliver? Compare the same jobs under the same demands and resource limits. If the rule previously used is unknown, you can compare named alternatives now. To claim an improvement over the previous practice you must also account for which rule it could have been.

**Carry the same unknown through both arguments wherever the work warrants it.** For each possible account of the missing outcomes, follow both rules to the result that matters. Wherever both rules would have to use the very same missing result, give it one name and vary it once for both. If it could change a later choice, follow that choice too. A useful shortcut is to find jobs on which the two rules would make the same choices throughout. Would those choices produce the same result? Check the starting state, interactions and effects of earlier trials. The same test name or even the same distribution of scores need not mean the same value on two runs.

If you compare sums, subtract the two contributions for each job before bounding the total difference. Equal contributions cancel. In other comparisons work out how the shared result enters each decision. A common low score can defeat both rules when every job must pass. Where a difference matters, see how far the evidence lets it vary. Comparing the best total for one rule with the worst for the other can combine incompatible accounts.

**What can you conclude?** Check that at least one account fits the evidence. To guarantee that a rule does at least as well, show why the comparison holds for every account the evidence permits. Two such accounts in which different rules win outright show that the choice between them still depends on missing evidence. If neither argument succeeds, keep the question open.

**Example of choosing a rule before completing the archive.** On each of two jobs test prototypes A and B in that order. See both scores, then select one prototype for further development. Continuing A means testing A2. Continuing B means testing B2. Score the job by the best of its three results. The developer wants to maximize the sum of the two job scores at equal cost. Scores range from 0 to 10. For this example each prototype and variant has one fixed score per job, independent of which rule led to the trial. In this model, all values from 0 to 10 remain possible for the missing score. The table gives the developer’s evidence from comparable trials. The chooser sees a score only after the corresponding test.

| Job | A | B | A2 | B2 |
| --- | --- | --- | --- | --- |
| First | 7 | 6 | 9 | 5 |
| Second | 4 | 6 | 8 | Unknown |

Compare **continue the higher scorer** with **continue the last one tested**. In a tie continue B. On the first job the higher scorer leads to A2 and a best score of 9. The last one tested leads to B2 and a best score of 7. On the second job both rules lead to B2. Call the best score on that job y. It lies between 6 and 10. The totals could be 15 to 19 and 13 to 17 respectively. Could the second rule win 17 to 15? That would require the same job to contribute both 10 and 6. The totals are 9 + y and 7 + y. Continuing the higher scorer wins by two whatever the missing score.

**Change the alternatives.** The developer can also continue the first prototype every time. That gives 9 + 8, or 17. To match 17 by continuing the higher scorer, the developer needs at least 8 on the second job. A and B supplied at most 6 there. It is enough to learn whether B2 reaches 8. If so, continue the higher scorer on each job. Otherwise always continue A. At 8 either rule works. Try to settle the comparison from retained measurements before arranging another trial.

**Change the time of disclosure.** Suppose both initial scores now arrive after commitment to the third trial. The chooser must apply the same deterministic rule to each job in isolation. The chooser cannot see the job identifier or the order of the jobs and has no other way to tell them apart in time. Always choosing A or always choosing B remains possible. To reproduce the higher scorer's choices the developer would have to supply a distinction in time. If B2 on the second job scores 10, the higher scorer rule would yield 19. Neither fixed choice yields more than 17. Knowing the loss at design time does nothing by itself to help the chooser distinguish the jobs. If B2 scores 7, always choosing A wins even with early disclosure. For that comparison you can leave disclosure late.

**Back to development.** Look for a change in the missing result that would change the choice you need to make. What observation would settle just that distinction? Who can obtain it before the choice closes? If the evidence already settles the comparison, keep its grounds and the change that would reopen it. To use the rule elsewhere, establish which observations the performer would have and why the comparison would carry over. A deduction about two jobs supplies neither the outcome of an unperformed trial nor evidence that a developer found the rule independently.

##### C.40:4.8.3 - Which change of preference would make the search try something else?

When priorities change, which method will we develop or test next? Start with the **first choice that would change**. Later offers in the log might never arise.

**Recover one search.** Use one setting throughout. Identify each offer, assessments and tie rule. Include admission and replacement in the archive, choice of parents, edits, tests and stopping. With initial conditions fixed, the same choices must reproduce the observations, resources and offers up to the next choice. The setting determines choices from these inputs and affects the search only through those choices. For a randomized search this can describe one reproducible sequence of draws. It gives no frequency across runs.

1. Start with the allowed settings `I₀`. At choice `i`, assuming the earlier choices still hold, find the settings `Wᵢ` that would make the recorded choice. Carry forward `Iᵢ = Iᵢ₋₁ ∩ Wᵢ`. These are exactly the settings that reproduce the search this far. They reach this choice by the previous step and make it by construction.
2. The search makes its **first different choice** here exactly for settings in `Iᵢ₋₁ ∖ Wᵢ`. For a proposed setting stop at its first removal. To prepare for a range of settings, locate each such departure before losing access. Can the next developer restore the state just before it, obtain the alternatives and act in time? One earlier saved state can serve several departures if the intervening work can be repeated in time.
3. For a new choice, use observations for what follows it only where §4.8.1 supports that continuation. Seek a missing response only if the decision still depends on it (§4.8.2). To cover all settings in a bounded search, group them by the actual next choice and repeat on each resulting history. Even a short search can have many histories. Stop once the outstanding ones cannot change the decision (§4.8.2). If you must stop earlier, keep the settings already settled for each outcome and the ranges that still need a response or calculation.

**Can one setting produce a proposed method?** Work back from the operation needed to construct it. Which intermediate variants would have to survive and which trials would make them available? For a proposed sequence with known offers and assessments use the required choice in place of the recorded one at each step. An empty intersection excludes that sequence. To exclude the method, rule out every other way the search could produce it. An unknown offer or trial result can leave that question open.

A setting can also specify which test sources remain. For selection by the worst time across them, C.18 §4.4.5 solves the joint comparisons directly. If dropping tests frees resources that alter later offers, recalculate those offers instead of assuming the same history.

**Two workloads.** For costs `a, b` on two workloads, minimize `(1 − p)a + p b`, using the same weight `0 ≤ p ≤ 1` throughout and a fixed priority at ties. At each choice require the chosen cost to be no greater than each rival’s, strictly less for a rival with higher priority. Each comparison gives a lower or upper bound on `p`, permits everything or rules out the choice. Keep the tightest bounds so far and whether equality is allowed. Intersect that interval with the allowed settings. This takes one pass over the comparisons. To explain a conflict, keep the comparisons or limits that set those bounds. A single impossible comparison can suffice. To locate departures later, retain the log or record each tightening, including a lost equality, with its choice point.

**Example.** A search develops a method of testing a program with an integer input. The requirements table says to accept an input exactly when it reaches or exceeds an integer limit. The limit and its two neighbors are valid test inputs. At each round only the winner can be modified. Times in minutes on two workloads are known for each pair of methods offered.

* First choose T, which builds tests from a table, or R, which plays a fixed list and ends development. T takes `(1, 4)` and R takes `(2, 2)`. T wins ties. Continuing with T requires `1 + 3p ≤ 2`, or `p ≤ 1/3`.
* From T the generator offers A, which fixes the test inputs, and B, which keeps an adjustable boundary. A takes `(2, 2)` and B takes `(4, 1)`. B wins ties. Continuing with B requires `4 − 3p ≤ 2`, or `p ≥ 2/3`. The only further edit uses B to construct tests at a newly supplied limit and one unit to either side. The search then ends.

At `p = 0` the log shows T then A. Rescoring the second pair at `p = 1` gives B. Starting again at that weight gives R and no second pair. **No fixed weight lets this search make the final edit.** If instead A takes `(3, 3)`, the two conditions meet at exactly `1/3`. Giving A priority at equality closes even that possibility. If the search accepts only whole percentages, even priority for B cannot make `1/3` available.

**What could the developer change?** Restoring the choice between A and B lets a new weight favour B while preserving T. If the developer may change the weight after selecting T, one switch from 0 to 1 suffices. For a longer desired path, establish that each winning prefix exposes the next choices and the weight acts only through selection. Where the weight must stay fixed, intersect the winning intervals for that whole stretch with the weights you can set. C.39.RO §4.5.1 gives the fewest switches when the remaining gaps permit free changes.

**What if only the generator of children can change?** At `p = 0` and with T’s table and the new limit `L` available, offer one child in place of A and B. Test `L − 1, L, L + 1` expecting reject, accept, accept. At `p = 1` selection of R stops the search before that generator runs. Check the new method against the actual requirement.

**Which old trials do I need to open?** Keep the original times. Now R always qualifies, while T needs 76 successes on 90 designated trials out of 100. Only the old total of 85 is known (C.29.1 §4.4.1). To predict the first choice at `p > 1/3`, open none. R wins either way. At `p ≤ 1/3`, check the ten excluded results. One failure there qualifies T. Ten successes leave T with 75, so R wins. If every assignment of 85 successes is possible, ten individual reads can be necessary. To decide whether T could start another line of development, its eligibility can matter even when R wins.

Return to the first conflict in your own search. Can someone retain the required parent, change an earlier choice or construct the missing variation another way (§4.11)? For recombination of the second pair see §4.11.1. Trace who supplied the rule and who can change it. When the work calls only for comparing a fixed set of complete methods, use C.18 §4.4.4.

#### C.40:4.9 - Guide development with pairwise comparisons

Use this branch when comparing two candidates is obtainable at useful cost, while predicting each candidate's numerical outcome is unnecessary or unreliable. A workshop can compare two trial products, a computational search can learn which of two configurations its simulator favors, and an author can ask which of two explanations better serves one reader. The comparison can guide what to develop or examine next. It supplies neither an absolute outcome nor assurance that the preferred candidate is adequate. Use a small direct comparison or an already sufficient way when learning a comparator would add more work than it saves.

**Obtain the comparison the next move needs.** Fix the candidate meaning, context, criterion, judge or evaluating operation, and intended use of its answer. Comparing two complete policies under a common collection of situations differs from comparing two actions in one situation. Specify which is needed; one favorable local action does not establish a better policy. Preserve separate criteria when their trade-off is unsettled. Keep requirements for permitted trials and sufficient receiving results outside a relative preference.

Obtain initial comparisons from compatible existing observations, an evaluable source model or a competent judge. When numerical outcomes are available, derive the pair labels from outcomes obtained under comparable conditions and retain those outcomes for later magnitude or threshold questions. When only preference is elicited, retain whose preference, about which consequence and under what presentation. A preference is not automatically an observation of effectiveness. When these meanings still need work, obtain the values and consequence account for the receiving choice: whose consequence matters, what difference is preferred and what grounds connect each alternative to it. Retain an unresolved comparison when that required account is unavailable.

Distinguish a decisive preference, a supported tie, supported incomparability and an unanswered comparison. Preserve material disagreement between judges instead of treating it as repeated observations of one common preference. If presentation order may change a judge's answer, compare the pair in both orders. If answers change, compare with variation on repeats in the same order before attributing the difference to order. Dropping the comparison from a binary fit establishes no tie. Repeated agreement by the same fallible judge can leave a shared error untouched.

**Construct and examine an applicable comparator.** Represent an input as the two candidates together with the conditions that change their comparison. Obtain an effective learning operation for the obtained labels, chosen family and fitting criterion. For a small finite family of comparison rules, evaluate each on the labelled pairs, minimize the declared classification loss and retain tied rules when their disagreement affects the next choice. A parameterized classifier instead needs its fitting procedure. When the labels come from an expensive source model, qualify any substitute for the response and receiving comparison, and retain a return to the source where that qualification is insufficient.

Report a preference, a probability with its meaning, or an unresolved comparison. In a binary comparison with no ties, relabelling candidates in the same trial must also relabel their probabilities. Changing presentation order can change the trial. Model that effect or average over the intended orders. Symmetry guarantees neither accuracy nor transitivity. Where ties matter, model them or keep them open. A probability near one half can reflect uncertainty.

Examine errors on the pairs and conditions the search is likely to encounter, including contenders and consequential exceptions. Hold out candidates, contexts or judges when the further-use claim concerns those new objects: separating pairs at random can leave the same candidates in both fitting and assessment. Check whether the learned relation remains informative after variation produces unfamiliar candidates. A classifier's confidence and overall accuracy are insufficient grounds for dropping an unexamined family.

**Turn comparisons into a development choice.** A reliable transitive comparison can support ordinary sorting. An incomplete or noisy relation needs a different construction. Keep the obtained and predicted comparisons available while choosing among these useful arrangements:

- For a small set, obtain the missing decisive comparisons directly and retain an unresolved set if they cannot be obtained. Do not convert absence into a loss.
- A binary tournament can cheaply propose a parent or next trial. State how pairs and ties are chosen; with cycles, the order of encounters can change the survivor. A tournament survivor is not thereby better than every candidate.
- When a common reference set is meaningful and pair predictions are affordable, state and use an aggregate to prioritize investigation. For a finite set S of n candidates and binary predicted win probabilities p(i,j), one such score is t(i) = sum of p(i,j) over j in S, divided by n, with p(i,i)=0. It describes modeled wins against a uniform draw from that set. Ordering these scores is transitive even when the pair predictions cycle. This creates a different ranking rule; it neither corrects the pair predictions nor recovers the outcome's magnitude.
- With sparse, costly comparisons, use a fit to choose whom to compare next. Bradley–Terry assumes `p(i,j) = 1/(1+exp(−(u(i)−u(j))))` for one score per candidate. Fit the scores with a stated origin or prior. For independent binary trials with one score fixed, a unique finite maximum likelihood estimate exists exactly when there are [paths of observed wins in both directions between contenders](https://doi.org/10.1214/aos/1079120141) (Hunter, Assumption 1). Across a split with only wins in one direction, increasing that side’s relative scores always improves the fit. Without comparisons across the split the relative offset is free. Check reachability from one contender along wins, then against them. Seek missing comparisons or leave the contrast open. A prior can supply a ranking where the comparisons alone cannot.

For the aggregate construction, give every candidate the same stated reference basis. With m unknown entries in a row, treating each as ranging from zero to one yields the arithmetic interval [s/n,(s+m)/n], where s is the sum of that row's available entries. Overlapping intervals can leave the score order unresolved. These intervals describe missing entries in the proposed scoring rule, not uncertainty about the truth of its known predictions. Changing S or its sampling weights changes the question; recompute affected scores rather than call their change improvement in the candidates.

Locate the reason for a cycle. If the target is the strict order of one fixed numerical outcome, a cycle contradicts that target and calls for a data, condition or approximation repair. If different participants or context-dependent preferences are being combined, a single latent ordering may be the wrong target. Retain the separate accounts or an expressly chosen collective rule. A fitted total order is not a discovery that the disagreement has disappeared. Likewise, equal aggregate scores do not establish equal outcomes.

For several criteria, compute and interpret comparisons separately before any admitted trade-off. A partial nondominance result under the modeled criteria can guide search; it cannot supply an omitted constraint or the distances used by a numerical diversity metric. Preserve different constructions or use a declared diversity rule when those distances are unavailable. A.19.CPM applies only when its declared comparator and input conditions hold; it does not establish a lawful relation from inconsistent predictions.

**Choose an informative return and revise the comparison.** Name what the next comparison or actual trial could change: the proposed survivor, a decisive missing relation, a model failure, or the supported receiving use. Include promising candidates, disagreement and poorly covered but consequential cases according to that purpose. C.11 supplies the worthwhile local choice among feasible inquiries and current actions. Exploring every pair is unnecessary when the next decision is already supported; excluding every presently disfavored candidate can instead make a shared model error permanent.

Perform the selected comparison or permitted trial and retain what it supplies. Another judge answer adds evidence about that judge's preference. A source-model evaluation supplies that model's response. An observation from actual use can challenge the model of the phenomenon. Feeding the comparator its own previous predictions supplies none of these new grounds.

Add the new compatible observations to the learning material, revise the affected comparator or its target, and compare retained contenders on the same updated basis. If a source observation contradicts a prediction, preserve both the observed result and the obsolete prediction's identity rather than averaging them as equal-quality votes. If the criterion, participant or context changed, separate or reweight the old comparisons only on a stated relation to the new use. A change of the sought result returns to C.40.CD.

Use the chosen parent or retained set to make the next feasible variation through :4.1. A new candidate needs comparison grounds; its parent's rank is not inherited performance. Return the usable material, the supported relative result, the chosen next use and any missing absolute condition. Recognition of this branch needs only an affordable informative comparison; reliance on a learned ranking additionally needs a qualified judging or source operation, applicable learning and comparison assumptions, and evidence for the receiving claim. Stop with a sufficient result, a bounded comparative recommendation or a named unresolved condition when further work is not worthwhile. Exhausting a search budget can justify stopping work without establishing that its best-ranked candidate is sufficient.


#### C.40:4.10 - Make human contributions usable in continuing development

What can a person recognise, demonstrate or explain that your search cannot affordably obtain? Use their contribution to change a candidate, its training material, an examination or the branch you pursue. A direct correction, an existing construction or ordinary comparison may suffice.

**How can a search learn when to ask for help?** Recover an intervention that saved a promising variant. What would the search have seen just before discarding it? Keep a rival it was right to discard. If both look alike, [start an inquiry](https://fpf.tools/C.39:4.3.4) on that evidence. For a guarantee against overlooking a need for review, include every variant indistinguishable at pruning from any needing it. If you cannot inspect them all, seek earlier evidence, defer pruning or narrow the promise. To invent a new observation, ask what the contributor changed to expose the promise. Can the search try that change itself on a copy and recognise the effect before pruning?

For the present task protect a variant if losing it would cost the last affordable way to make or judge that change. Once the search can spot the need, try giving it a new job. Can it choose when to call on the contributor using only what it will observe? Reconsider the cost of the extra trials, losses on unfamiliar variants and which lines reach the contributor. Examine discarded variants too. Reviewing survivors alone can conceal every missed opportunity.

**Choose a contribution the person can supply.** Show enough behaviour to let them respond. A demonstrator may be unable to write a rule. Someone who explains an exception may need an implementer.

| Available human contribution | Make it operative | Examine the resulting continuation |
| --- | --- | --- |
| A useful demonstration | Fit a candidate to what the performer could observe before each action and the action taken, or translate the finite cases directly. For sequences keep prior state and order. | Try relevant starts and departures from the demonstrated path. Can the candidate recover from its own mistakes? |
| A local rule or correction | Express conditions, action and exceptions in executable form or integrate a compatible component. | Which inputs activate it? Check interactions and consequences. Can later variation change or discard the rule? |
| A more informative or approachable task | Change the environment, cases or intermediate reward. Restore omitted conditions as ability develops. | Does the easier task practise the response needed on the original? Try the original requirement. |
| A preference | Keep who saw which comparable alternatives and what they preferred. Select material or use §4.9. | Examine that choice in use. Judge aesthetic appeal, accuracy and admissibility on their respective grounds. |

Combine contributions where useful. A demonstration can suggest a rule. A failed rule can reveal a missing observation or suggest another task. If the later performer lacks a required fact, supply it there or change the candidate.

**What can the contributor edit?** For a policy keep §4.8’s meaning of actions in context and its limits on inputs. A table or short procedure may suffice. To inspect and revise conditional behaviour, try executable rules. Specify features and units, permitted conditions, actions and how to judge the result. Compare a feature with a threshold, another compatible feature or a remembered value. Check the cost and meaning of products, powers or delays before adding them.

What if several rules match, or none do? Taking the first, the strongest or all can give different actions. Preserve priority, aggregation, ties and fallback where needed. A “confidence” weight may evolve without ever estimating a probability. Bind inputs, translate and run the rules. Justify the behaviour you rely on. Compare access and editing costs in use.

Build rules directly, search permitted expressions or enumerate a small finite set. You can start from advice or an incumbent. Vary a feature or threshold, add or drop a condition, exchange or reorder rules, combine conditions for one action. AND narrows or preserves where a rule fires. Check overall behaviour including interactions and fallback. Reject malformed expressions. Protect required conditions during variation or report the failure.

Advice can seed a search that departs from it. For a binding restriction, exclude prohibited actions, protect the relevant construction or establish compliance to the required standard. A large penalty or repeated demonstration can still admit violations. Resolve conflicting advice and requirements with the responsible practitioner before training.

**What are you fitting?** Match observations to predict, match a program to copy its behaviour or act to obtain valued outcomes. Choose a learner and procedure for those inputs and that criterion. To copy an opaque incumbent, query it on jointly possible inputs relevant to use. Separate ranges alone can admit impossible combinations. Fit rules to the replies. Even without original data you can assess agreement. Correctness needs independent subject evidence.

For easier inspection compare simpler rules. Counting or penalising conditions can expose a trade between fidelity and size. Check comprehension separately. Preserve consequential exceptions. An unused rule may matter outside the sample. Removing a false condition can even make an impossible conjunction fire. To claim preservation establish it over the intended domain or limit the claim to the comparison made.

**Return the behaviour to the contributor.** Show a relevant input, the rule or construction used, the action and its supported consequence. Ask about the meaning of an input, an exception, another action, a trade-off or the objective. Preserve the conditions and action selection when explaining a rule. An explanation of an approximation applies to the original only where justified.

What did the edit change? Check preservation for a clearer expression, compare consequences for a changed policy (§4.8 or direct examination) and return a changed purpose to the receiving question (§4.3 for joint development). Compare with the retained candidate on affected and still-required earlier behaviour. Keep a qualified gain, repair or revert. Where use is appropriate, observe the action and result. Approval of a proposal leaves both open.

**Prepare a choice worth making.** If variants are trivial or alike, generate or vary them, retrieve useful examples or build a few with assistance. Novelty or structural complexity can guide preparation without measuring what people value. Can the person now distinguish or develop the small set? Otherwise change the preparation or use a simpler construction. If voluntary help falls short, agree what a paid contribution must yield and examine it in use. Payment establishes neither fitness nor shared preferences.

**Make continued participation affordable.** Seek help on a disagreement, an unresolved comparison, a poorly supported case or a failed correction. Supply context, small distinguishable batches, controlled variation and access to earlier versions. Count preparation, inspection and correction alongside computation. Compare with a fixed rule, a direct question or an unassisted search.

Share editable or executable work and conditions for resuming it. Let recipients branch without losing the original or averaging distinct aims. Check exposure, defaults and interface effects before inferring preferences from clicks, reuse or replay. If a contributor tires or leaves, stop, find a qualified substitute or report the missing contribution. A new rater or learned proxy can change the examination. What changed, what deserves retaining, and what grounds do you now have to continue or stop?

#### C.40:4.11 - Build the representation together with its changes

**What should a single change affect?** When a shared rule changes too much or a grammar excludes the next design, start with what you want to vary and what you must protect. Sometimes a direct edit or a better choice of starting material or operation suffices. For a family, follow each choice from editable material through the generator into behaviour. What controls the difference? What else has to change with it? Trace an edit or establish an invariant. [SYSE.23](https://fpf.tools/SYSE.23:4.1.2) follows the change through a system design.

* **Share a decision** where two parts must take the same value. To make a change propagate, give both access to its source. **Share a rule** when each use must work out its own answer ([C.39 §4.3.4](https://fpf.tools/C.39:4.3.4)).
* **Separate a decision** where the answers must be free to diverge. Preserve the old value on separation. For exceptions, let a local choice take precedence while present. Even an exception equal to the current default blocks its next change. Restore inheritance by withdrawing the local choice ([§5.14](https://fpf.tools/C.40:5.14)).
* **Preserve fit** through bindings, input and output kinds, stopping conditions or jointly admissible parameters. Recombine by role, binding or history. Carry required inputs and meanings, make forced replacements (§4.11.1), resolve clashes and keep a usable parent until you examine the child. [Which tests still apply?](https://fpf.tools/C.40:4.11.2)

**How far can I share?** Suppose each use always copies one editable value verbatim from a fixed source. You have the exact values required now and after each proposed revision. Group uses that agree now. Split each group wherever a revision requires different values. Feed each remaining group from one choice. This works if you can set those choices together for each revision and deliver them unchanged. Fewer choices with fixed groups would force agreement where you found a difference. Refine the groups as you read the revisions. You need no list of all possible groupings. This minimum covers the values examined. If an independent choice must survive even while values agree, keep it separate. For several acceptable values seek a joint choice. With local transformations, different answers may still come from one input. When uses are free to combine their options, [check the combinations](https://fpf.tools/C.39:4.3.4).

**Can I prepare a new variation without sacrificing what works?** In [refactoring](https://martinfowler.com/bliki/DefinitionOfRefactoring.html), preserve observable behaviour for existing uses while changing what the next edit costs or reaches. Offering callers a new choice extends the method beyond that refactoring. In [genetic programming](https://www.cs.mun.ca/~banzhaf/papers/GPTP_2016_Hu_2017.pdf#page=5), a neutral change can preserve the phenotype of interest while changing what a later mutation can produce. A tie in fitness alone need not preserve that phenotype. A neutral mutation may be inaccessible or useless. Compare the descendants you can actually generate, examine and retain under the allowance. Could selection discard the very preparation you need? [Trace longer continuations](https://fpf.tools/C.40:4.12.1).

**Where is a continuation lost?** Exhibit a permitted sequence, prove an invariant excludes the target or exhaust an affordable finite range. [Construct an excluded design](https://fpf.tools/C.39.SMS:4.4) from a restriction. If you may lift it, keep the rest in force and try again. Can you recover the parts, inputs and initial state? Knowing which readings to compare still leaves you to obtain them (C.29.PO §4.2.3).

Can you afford the sequence? Will search try it, intermediates survive and examination recognise success (§4.2)? A missed sample leaves reachability open. Try a known change on a copy. Check both the intended difference and the behaviour to protect. Vary the step or tune the partners within limits. Keep a separate branch if worth pursuing. Uphold hard conditions throughout. If a behaviour seems lost, vary access and activation (E.23.CAE). Recovery establishes availability there. Simultaneous changes can obscure the cause.

**Changing representation.** Rebuild from the old material. Check what the new decoder makes of old inputs. Compare the promised edits [before and after translation](https://fpf.tools/Library.Reference:7.3.3). Until you can account for any loss, preserve the original. Keep even an inactive part if needed to continue. What will recovery cost (§4.12.2)?

**When should we improve the generator?** Fit to useful examples, examine proposals on the receiving task and feed useful results back. Retain an affordable way to introduce differences the fitted generator excludes. A candidate can carry its own variation settings or procedure. Vary those too. Judge through descendants. Distinguish variation from selection even in one system.

**Compare starting material by further development.** Which change of task, useful difference or improvement of an inner search would favour another start? A construction may settle this. Otherwise compare candidates, inherited settings, sampling distributions or mappings from encoded inputs.

* Retain or reconstruct each start. Match tasks, inputs, support, permitted changes, examinations and allowances. Try the declared edits or sample from each distribution. Count generation and examination. Equal trial counts can hide unequal work. Include learning from the required start when judging what training produced (§4.7). Include an eligible unchanged candidate when tuning is optional.
* For each result keep difference, quality and admissibility together. Separate repeats, unchanged outcomes, useful variety, differences confined to failures and differences still unseen. Count failures and total work. For longer searches include later attempts, retention and selection. A first success can lead nowhere new.
* For variety, compare the kinds reached within cost and quality limits. For one adaptation compare success and burden there. Retain distinct advantages, including useful descendants (§4.12). Return findings to the starting material. The best child may lack the means of producing others.

Reopen comparisons when the task, relevant differences, admissibility, mapping, operations, initial state, retention or allowance changes. Reuse evidence within its reach. Stop when direct variation or a fixed generator suffices at lower total cost.

**When choosing the next operation, which trials can we use together?** If separate estimates cost too much, consider grouping operations with comparable effects. Which differences would change your choice? Keep the executable alternatives and the rule for choosing within the group. Record which one acted so you can separate them if their effects differ. Split by context only if you know it before choosing and have enough relevant trials. A fixed operation or mixture may cost less overall.

**What counts as one trial?** Fix the start, operation, settings, allowed tuning and examination. Compare the states reached under that allowance, including a candidate needing no tuning. Retain intermediate material pending the outcome. Distinguish inadmissible changes, unfinished trials and completed failures. Record the immediate effect separately.

**What improved?** Attach the result to the operation, start and continuation. For instance, measure gain over the parent for the same work allowance. A child’s score alone can reward receiving a good parent. When refinement revises a provisional observation, replace it or count only the added contribution. Repeated readings of one trial are dependent. The estimate guides selection without isolating a cause.

**How to choose again.** For comparable numerical gains, one heuristic starts with a completed trial for each eligible alternative. If you cannot afford that, reduce the field on stated grounds or choose another rule. For each new attempt, with probability ¼ choose uniformly among the alternatives. Otherwise choose the largest mean completed gain, breaking ties in a fixed order. For a group choose a member by its rule, for instance uniformly. The first observed gain starts the mean. With `n` earlier completed trials of mean `m`, a gain `g` gives the new mean `(n*m + g)/(n+1)`. A large repertoire can exhaust the budget before a rare operation shows its worth. Match exploration to the allowance. This heuristic guarantees neither an optimum nor enough exposure to a rare useful operation.

Is the experience still relevant after changing parents, representation, tuning, membership, sampling or examination? Use comparable recent trials or separate estimates. Drop unavailable operations and restore any needed capability. Keep adaptation only if it earns its cost over a fixed alternative in final use. More promising proposals or more passes may yield no gain there.

**What to retain.** If the generator responds during use, preserve inputs, state and reset conditions with the material and means of execution. One generated structure loses that response. Count repeated generation, interpretation, learning and examination even for a short encoding. Return the supported changes, protected properties and grounds for continuing or stopping (§4.7). Distinguish proof, exhaustive finite examination and selected trials. No encoding alone supplies a missing observation, operation, permission or capability.

##### C.40:4.11.1 - Which parts must I change together to obtain a compatible child?

*What do I want to take from one method and keep from the other? Which combination fails? What else must I take with the first change? Can I make those changes in stages? What did the refusal teach me to generate next? What will I still be able to build without the checker?*

Your search replaces one part of a method at a time and discards incompatible children. Suppose each of two replacements requires the other. Starting from the unchanged method, neither can ever come first. What operation could you add to the search?

**Derive an operation from the incompatibilities.** Start with two methods A and B that meet the same compatibility requirements. Call them the parents. Match corresponding parts by the work they do (§4.11). At each of the `d` positions where they differ you may take either version. Keep the rest fixed. Suppose a mixture is compatible exactly when all its pairs of parts are compatible. Start from A. You want the child to inherit B’s part at one specified position and A’s at another.

1. Whenever B at `i` cannot work with A at `j`, draw `i → j`. Mark the position you want from B. Follow the arrows from each newly marked position, marking every position you reach.
2. If you reach the position you must keep from A, the chain shows why no such child exists. Otherwise take B at the marked positions and A elsewhere. Every mark was necessary. This choice suffices because a forbidden pair must mix versions, and following the arrows has eliminated every such conflict. You have the smallest set of replacements. Now test the resulting method for its intended work.
3. **What operation should the generator acquire?** With the full set of arrows, group positions by mutual reachability. Two positions belong together if each can reach the other along arrows. In every compatible child these positions come from the same parent. Among the marked groups, replace one whose outgoing arrows to other groups all lead to parts already replaced. Repeat. Such a group always exists because a cycle would make its groups one. After each edit all requirements on pairs still hold. Suppose each edit can replace any parts up to a size limit and each intermediate must be compatible. The **smallest sufficient limit** is the size of the largest marked group. Smaller edits would have to split that group.

**Could we start elsewhere?** Before changing the generator, check every permitted starting parent for this two-parent search. To start from B, reverse the arrows. Mark the part you need from A and protect the one you need from B. With either start available, take the smaller of the two sufficient limits. The two routes can produce different children meeting the same request.

**Example of generating a test method.** Keep both methods A and B from the second choice in §4.8.3. This time we may combine them. A fresh search at `p = 1` misses both. They test the original integer threshold `L > 0` at `L − 1, L, L + 1`. In A, a file writer records the three inputs and a runner uses them directly. In B, the writer records offsets `−1, 0, 1` and the runner adds `L`. The settings service in A sends the limit only to the writer. Its counterpart in B sends it to both. Both runners pass the actual inputs and results to the same independent check against the requirement. Either of two report formats works. A uses one, B the other.

We want to reuse B’s file when the limit changes and keep A’s report format. A mixed writer and runner either omit the addition or add the limit twice. Each replacement forces the other. B’s runner also requires B’s delivery of the limit. These are all the restrictions here. Replace the settings service first, then writer and runner together. Three replacements, at most two at once. For another such limit `L` accept input `x` exactly when `x ≥ L`. As the runner adds `L` to each offset, expect reject, accept, accept. A program using `>` fails at offset zero. No number of compatible single edits from A can change the file convention.

From B we can obtain the very same child by changing the report format alone. Now suppose each report format requires its own reader and every compatible method has to match the report writer to the reader. Neither start works by single replacements. We can change the report writer and reader together from B, or the file writer and runner together after changing the settings service from A. Whether a running service can make the switch without interruption is a further question.

**What can I extract from a successful child?** Start with one replacement it contains. Follow the arrows. For compatibility alone you can restore A everywhere outside the marked set. For several wanted replacements take the union of their marked sets. Every arrow out of that union stays inside it. Keep the reasons for the arrows. A successful mixture alone cannot tell you which parts had to travel together.

**Try the operation on other work.** Establish the conflicts again. For example, assign the same jobs to distinct slots in two ways (C.32.MWA.PP:4.7.1). Each job must keep one of its two assignments. Giving a job its slot in B forces any other job occupying it in A to switch too. Follow those displacements to see whether you can free the slot while keeping another promise. Who devised this way of generating alternatives? Check the first proposal against the evidence and help available then. A supplied generator may already follow the arrows.

**What should a checker return?** Suppose the pair restrictions are hidden. You may submit any complete mixture for checking off line. You need one compatible child with the two specified choices or a definite refusal. Count checks for a guaranteed answer in the worst case.

* If each refusal names one genuinely incompatible pair, start by taking just the requested part from B. On a refusal mark the forced replacement and try again unless it must stay with A. Each refusal forces a new mark or settles impossibility. There are `d − 2` free positions, so at most `d − 1` checks suffice. On success the arrows explain why each replacement was needed. They can miss a reverse arrow that would force two parts to change together.
* Even that many checks can be necessary. Suppose all positions must use the same parent, so only the parents pass. Begin with each position in a separate group. On a mixed proposal report a pair drawn from different parents and join its groups. While at least three groups remain, avoid joining the two groups containing the specified positions. If a group is split by the proposal, report a pair within it. Otherwise, choose a third group and a specified group taking different parents. Such a pair exists on every mixed proposal with intact groups while at least three groups remain. With only two groups left, report any violated pair. Until the specified positions are joined, requiring agreement only within each current group would explain every reply and allow the requested child. Each reply reduces the group count by at most one.
* If checks reveal only pass or fail, the exact bound is `2^(d − 2)`. That is how many mixtures meet the two choices. Compare a rule admitting only the parents with one also admitting just one untested mixture meeting the two choices. To obtain the latter, require the positions taken from B in that mixture to agree on a parent. Require the same within the remaining positions. Taking B in the second group forces B in the first. These are pair restrictions, and only that mixture distinguishes the rules.

The counts assume reliable checks, no other clues and freedom to name any violated pair. Compare the cost of reasons with the checks saved.

**What if nobody told us the rule changed?** Take two passing mixtures. Combine them first with A, then with B, keeping repeated choices (C.39.SMS §4.3.4). With A we get the intersection of their sets of replacements from B. With B we get the union. If pairs suffice, both pass. Conversely, if both operations always preserve compatibility, so does taking the majority at each position. Take the union of the three pairwise intersections. Pairs then suffice by C.39.SMS §4.3.4.

For example, changes 1 and 2 pass separately. Try their union while you can still get a reason. If together they require 3, keep that joint condition. Neither change alone warrants an arrow to 3.

**Can we keep developing methods after losing the checker?** The same parents and parts remain available under fixed restrictions known to be pairwise. Suppose we have only the passing mixtures and one named pair per failure. Pick a part `i` from B. Which others must come with it?

* Mark `i` and follow the confirmed arrows, marking each part you reach. Every marked part must go with it.
* Start a separate list with all `d` parts. Look through the passing mixtures that take `i` from B, including B itself. Cross off a part as soon as you see it taken from A. Only parts left on the list could be compulsory. Each marked part must still be listed. Otherwise check the evidence.
* A part still listed but unreached is a real gap. Two rules fit every reply. One forbids just the reported pairs. The other forbids every mixed pair never seen together in a passing mixture. The first lets you take only the marked parts from B. The second forces every listed part. For failures without reasons, use §4.2.1 first. Give each mixed pair its own row and test whether **all** rows of the proposed mixture could pass together. A recorded failure can rule out the first explanation.

Before access ends, ask the checker about the marked parts alone, taking A elsewhere. A pass crosses off every unmarked part. A refusal supplies another arrow and forces another mark. Repeat until the list and marks agree. Even starting with just `i`, at most `d − 1` checks suffice, since taking all of B is already known to work.

**If access ends early**, use closure under intersection and union above while the pair rule holds. For each required B part intersect the recorded passes using it. Unite the results. This works if it avoids every position reserved for A. A confirmed path to a reserved position from a required one proves impossibility. Otherwise the record may leave the question open.

**Return to the test method.** With either report format allowed, suppose further restrictions may be hidden. Three refusals established that writer and runner require each other, and the runner requires B’s settings service. The three together passed with A’s report. Could changing just the service from A work? It might in turn require B’s runner. Test the service alone. A pass permits the two stages above. On a refusal the service must require the writer or runner, since it already worked with A’s report. From A all three must then change together. The same finished method was available in either case. After handover, who can still obtain the requirement? Copying the program’s own answers as the standard would hide the error (§4.2.1).

**What to hand on.** Resolve every starting part this way if any may be requested. Keep one list of compulsory replacements for each starting part. Parts in the same group share a list. Taking B at `i` while keeping A at `j` is possible exactly when `j` is absent from that list. For several parts required from B take the union of their lists. It must miss every position reserved for A. The lists give precisely the reachable positions, so use them as arrows to plan compatible stages. A table of `d` rows of `d` bits suffices however many mixtures were tried.

**What if a requirement changes?** Keep the reasons for direct restrictions. For example, `1 → 2 → 3` gives the same lists with or without a direct `1 → 3`. Even trying every mixture could miss the direct rule. Whenever it fails the checker could cite a broken link of the chain.

Suppose `2 → 3` depended on a condition now withdrawn. With just these restrictions, replacing 2 alone now works in either account. What about taking 1 without 3? Recover the rule from its source or arrange a fresh decision on 1 and 2 together. An independent `1 → 3` still rules this child out. Otherwise try it on the checker even if the generator still adds 3. Where both exclude it, change both (§4.2.1). Rebuild the lists from the surviving reasons. Erasing 3 from the list for 2 can leave it on the list for 1. Reconsider which edits must travel together.

**How could we discover the need to try 1?** For each arrow the generator or checker still enforces, start at its tail and follow the surviving requirements. If you miss its head, take B just where marked. For example, the generator may have stored `1 → 3` without the condition. With no independent reason for this arrow, start from 1. The surviving rule adds 2. Stop there. The generator would still force 3. See [why this works even for rules with several premises](https://fpf.tools/C.39.SMS:4.4). Try starting the revised generator with 1 alone. Does it now also take 2 from B and keep 3 from A? Will the successor still be able to change the operation when the answer comes?

##### C.40:4.11.2 - Which child can we test with the means we still have?

*What did each parent actually use to produce this answer? What can I change without losing both ways of predicting it? If I must run another trial, which combination makes that affordable?*

Keep the two parents, compulsory replacements and requested choices of §4.11.1. Some trials can no longer be run. For each, take the same trial input and establish two sufficient sets of parts (B.1.5.CM §4.1). Keeping A at every position in P preserves A’s answer to that trial. Keeping B throughout Q preserves B’s. Use only positions where the parents differ. The sets can differ because the parents consulted different parts. To require a predicted pass, use only predictions that pass the new check. With just one such record, require its whole set from that parent. With none, these records cannot justify a pass.

**Construct the child.** With both records usable, add an arrow from every position in P to every position in Q. Taking B anywhere in P loses the first justification and so requires B everywhere in Q. Conversely, obeying these arrows keeps one justification intact. In practice, the first mark in P marks all of Q in one step. Add the arrows for all such trials and follow the marks as in §4.11.1. If a mark reaches a position reserved for A, no compatible child meets the request by these rules. A different proof could still establish the answer. Keep the added arrows separate from compatibility so that restoring access to one trial can reopen choices.

If we can repeat at most one trial, try first to predict every answer. If that fails, drop the prediction requirement for one repeatable trial at a time, including choices forced by that requirement alone. Keep every compatibility rule. For each feasible choice we now have a child and know which trial to order.

For example, a selector at position 1 sends a request to part 2 in A and to part 3 in B. All combinations fit. With other conditions fixed, P is {1, 2} and Q is {1, 3}. Take B’s selector and part 3. We can keep A’s part 2. Requiring all three to come from one parent would discard this child.

**What if we can buy more trials?** Price the work of obtaining answers, whatever their verdicts. Suppose the agreed rule calls for one run exactly when neither record justifies an answer. Each run has a fixed nonnegative cost on a common scale. Other costs are equal across children and the runs can be supplied together. For one child add those costs once per trial, however many of its arrows would be broken (B.1.6 §5).

For example, combine a decoder, a classifier and an encoder. Every mixture fits. Take B’s decoder and A’s encoder. One trial isolates the first two stages, another the last two. Each record covers just the pair of versions tried together. A’s classifier requires repeating only the first trial. B’s requires only the second. If the first costs four units of computation at price p each and the second costs 3 in the same currency, switch to A’s classifier below `p = 3/4`. If the rules allow other proofs, could cheaper computation now justify checking a small finite domain exhaustively? Compare its full cost too.

**For many combinations**, find a minimum directed cut. Put positions taken from B on the source side and those from A on the sink side. Pay for arrows crossing from source side to sink side only.

1. Give every compulsory arrow a capacity greater than the sum of all trial costs. At that capacity draw arrows from the source to positions required from B and from positions reserved for A to the sink. Keep the prediction arrows compulsory for trials we cannot run. Check just these obligations by marking first. If infeasible, stop.
2. For each purchasable trial use two fresh points u and v in place of its prediction arrows. Keep any independent obligations. At high capacity draw `i → u` for each i in P and `v → j` for each j in Q. If A’s record is unavailable, draw `source → u` instead of the arrows from P. If B’s is unavailable, replace the arrows to Q by `v → sink`. Give `u → v` the trial cost.
3. Find a minimum cut, for example by a maximum flow followed by marking all points reachable from the source with positive residual capacity. Take B at the marked positions.

Why does this minimize the bill? A feasible cut costs less than any compulsory arrow. For a fixed choice, losing A’s justification forces u to the source side. Losing B’s forces v to the sink side. Losing both forces the cost arrow to cross. Otherwise put both points on the same side. Each trial has its own pair, so all these placements work together.

A new trial may still fail. Take any unconditional demonstration out of this calculation. Include its cost for every child and arrange the work. With one common setup fee, first try to avoid all runs. If impossible, add the fee once to the minimum. Revisit the model for competing uses of a rig or trials that change what gets tried next.

**Can we rule out every child before building one?** Keep the two parents and pair restrictions of §4.11.1. We may start only from A, which failed a trial. For each counterexample still valid under the new requirement, find a set P as above. Keeping A throughout P suffices to fail. To escape *all these proofs* we must take B somewhere in each P. Add a set of size one for each part required from B in the final child. We may use failures as parents and take any number of compatible steps. How many parts must we be able to change at once?

Group mutually compulsory replacements using compatibility alone (§4.11.1). Write each group’s size beside it, or infinity if any member must stay with A. Visit all groups, successors first. Raise each value to the maximum of its own and its successors’ values. Each position i now has `w(i)`, the largest size it forces or infinity for a forbidden change. This is the least capacity needed to take B there. Hence the least capacity to meet this list of demands is

`max over P (min over i in P w(i))`.

An empty P or infinite minimum leaves no eligible child. With no demands, zero suffices. Each set requires at least its minimum. Conversely, choose a position attaining each finite minimum. Combine the compulsory replacements (§4.11.1). Their union still avoids every reserved position and reaches no larger group. Make the changes in the order given there. Test the child on its merits.

For example, keep A’s report format in the threshold test. Choose how to prepare one file for two limits, L and L + 3. With A’s writer and runner the file prepared for L misses the new boundary even if we change the settings service. Here P consists of the writer and runner. Each forces the same pair, so a generator limited to single replacements cannot help. Allow two, and the settings change followed by the pair supplies the missing trial. Establish separately whether the program passes it.

**Can the same child keep the necessary predictions?** Suppose we need them only for the finished child. Apply the record rules above. Reserve any parts they require from A and add a singleton demand for each required from B. Now follow both compatibility and compulsory prediction arrows. In the formula replace `w(i)` by the largest `w(j)` over positions j reachable from i, including i itself. Every such j is required if we take B at i. Conversely, include all positions reached from our chosen replacements. Schedule these changes by compatibility alone. Opposite prediction arrows can force two parts to come from the same parent while still allowing separate edits.

**What if B also failed?** List the sets Q on which keeping B throughout proves failure. Reserve one position from each Q for A and repeat the calculation. Take the least feasible limit over these choices. Every child escaping all the listed proofs must keep A somewhere in each Q. An empty Q rules out escape. For instance, with two freely interchangeable parts, suppose keeping both from A proves failure and taking B’s first part proves another. Changing the second alone can escape both proofs. Changing the first cannot. If each version of one part suffices on its own to prove failure, neither choice works.

If we may also start from B, exchange the parents and compare the two limits. A group forced when moving from A can stay intact when starting from B.

**Return to the search.** To price repeats for a given start and limit, require predictions for every trial we cannot repeat. Let the cut price the others. Reserve for A all positions whose compatibility weight `w` exceeds the limit. Force one replacement per demand from A and one reservation per listed Q from B. Use the cut above for each such choice and take the least feasible cost. Every child escaping the listed proofs supplies one such choice. Conversely, each feasible cut now meets every demand by construction. The number of choices can grow exponentially.

**Can we stop before trying all those choices?** First solve the cut with the current reservations and without the remaining demands. Its price is a lower bound. If the returned mixture also meets every demand, keep it. Otherwise take one violated demand and branch only on the positions that could satisfy it. Each solution occurs in at least one branch. Drop a branch when its bound cannot improve a verified plan, if one cheapest plan suffices. On interruption return the best feasible plan found and the least bound still in play, including that plan's cost. If none was found, unexamined branches can still contain a solution.

To explain why escape is impossible, mark in each branch a demand whose minimum exceeds the limit. While their grounds and the construction conditions stand, each mark still rules out that whole branch. Revisit them first when requirements change. Can the successor generate the child and get it to the examiner (§4.2.1)? Requiring each intermediate to pass changes the problem.

##### C.40:4.11.3 - Can the team choose the parts without the supplier?

The team gets two methods A and B and all restrictions on combining them. Can its members agree on how to choose a compatible child for any order without the supplier’s instructions?

**One choice each.** Each participant selects A or B at one position. Orders come one at a time. For each possible order in a finite set, draw the arrows of §4.11.1 and mark all required choices, including any fixed by others. Suppose these are all the restrictions. Each participant can implement any rule based on what they know by decision time. The choices do not affect what anyone learns.

At each position, group the orders its chooser cannot tell apart (C.27.RTA §4.4). List each group in any order. Link successive copies of that position by arrows both ways. Start at all required B choices and follow arrows across orders too. A mark reaching a required A rules out the arrangement. Otherwise choose B wherever marked and A elsewhere. This works because the links force one answer per local input, just what each rule needs (C.32.LCA §4.4).

**Example.** Take the writer and runner of §4.11.1 with the limit supplied to both. Their versions must match. Order 1 requires B’s writer, 2 allows either pair and 3 requires A’s runner. One operator chooses the writer and cannot distinguish 1 from 2. Another chooses the runner and cannot distinguish 2 from 3. They can make all other distinctions. Order 1 forces B’s writer on 2, hence B’s runner on 2 and on 3, where A is required. Yet every pair admits rules. For 1 and 2 use B throughout. For 2 and 3 use A throughout. Both operators can distinguish 1 from 3.

**Which distinctions should we restore?** Distinguishing 1 from 2 at the writer lets both use A on 2. Distinguishing 2 from 3 at the runner lets both use B on 2. In general trace the conflict back. Who can supply a distinguishing fact in time? Would the supplier still be choosing for the team (B.2 §5.3)?

Suppose we can buy timely identification of the order for a participant, separately per group. Fixed nonnegative fees add and are paid once in advance. To minimize total fees, use the cut in §4.11.2. For each such offer replace the group’s links by the construction for one purchasable trial. Set P and Q **both** to the group of linked occurrences. Keep all other links and requirements compulsory. Buy identification where the group uses both versions. Exactly those groups force their cost arrows to cross. In the example at least one distinction is needed and either suffices. Pay the smaller fee. Reconsider the comparison if one message can inform several choices.

**Which trial records must we secure before we know the order?** For each order we want the team to be able to choose one compatible child and justify its answers from the parents’ trials (§4.11.2). The examiner will know the order. The supplier leaves before the order arrives. Which rights to use records and which distinctions should we buy together?

Return to the two operators. It costs 1 to let the operator choosing the writer distinguish orders 1 and 2, and 3 to let the operator choosing the runner distinguish 2 and 3. For orders 1 and 3 the team already has the evidence it needs. Order 2 requires access to the trial record for the pair actually chosen. Access to A’s record costs 6 and to B’s costs 2. These are independent, one-time prices in the same units.

* Choose A on 2. The first operator must distinguish 1 from 2. The second can choose A’s runner on both 2 and 3. Total 1 + 6 = 7.
* Choose B on 2. Now only the second operator needs the extra distinction. Total 3 + 2 = 5.

Either pair works. Buying the cheaper distinction first can cost more overall. To retain both plans for a later choice **before** the order is known, secure all four offers for 12. The operators must know which plan to use.

**Use the same cut for many orders.** Establish which records still support each prediction (B.3.4 §4.5). Suppose each trial requires one of the two predictions in §4.11.2. For each use of a record, specify all grants needed. Together they suffice and each is necessary. One grant can cover many uses for one parent. All grants and distinctions can be bought together at fixed additive nonnegative prices. Access to the reports gives the operators no further clue to the order. A grant secures timely use of an existing result. A repeat trial could give a different answer.

Each compulsory arrow requires B at its head if we take B at its tail. Use the source side for B and the sink side for A.

1. For each trial in each order, add a point t for the examiner’s choice of record. Draw compulsory arrows from every position in P to t and from t to every position in Q (§4.11.2). With t on A’s side all of P must come from A. With t on B’s side all of Q must come from B. For an unavailable record force t to the other side. Without either record this trial blocks the plan.
2. Use one point per grant across all orders. For A draw compulsory arrows from the grant point to every t where relying on A requires this grant. Price the arrow from the source to that point at the fee. For B reverse the construction. Draw compulsory arrows from the relevant t’s to the grant point and price its arrow to the sink.
3. Include the choices of distinctions above. Check compulsory arrows first, then cut as in §4.11.2, counting all fees when setting the high capacity.

Using A’s grant even once forces its point to A’s side and charges the fee once. Without such a use the point can stay on B’s side for free. The reverse holds for B. Thus every feasible plan gives a cut costing at most as much, and each cut respecting the compulsory arrows pays for a feasible plan. The minimum cut therefore gives the least total fee. For alternative access packages, list the minimal sufficient packages for each possible use. Try one package per use, still sharing fees across uses. Minimize over these assignments. Every feasible purchase contains such a package for each actual use. Choices for unused records incur no fee. A fee covering both parents needs a different calculation. If the examiner must choose earlier, link copies of that choice both ways across orders still indistinguishable then.

For a price bound, leave unassigned packages free in the cut. For an attainable price, choose compatible packages for the uses a plan actually makes and total their combined fees once per grant. The two prices may settle a spending limit before the cheapest assignment is known.

##### C.40:4.11.4 - Can I start a construction with what I would look for at the end?

*What did the old generator always do, even when it had a choice? Which admissible result does that now rule out? Where could I make a different choice? What would I have to find to show that it works? Could I pick that first? How many ways would I then have of producing the very same candidate?*

**Where would the first new proposal come from?** In §4.12.2 a developer keeps a slower method C for its editable parser. Suppose it has the parser of §5.5. It splits a link at the first literal `#`, then decodes the filename once. Keep that decoding. Allow `#` inside the filename but keep it out of the anchor. At the first new link, say `a#b#c` for filename `a#b` and anchor `c`, C splits too soon. What must hold to the right of the separator? No more `#` can follow. Split at the **last** one.

Now allow it in either field. Extend the catalogue so that `a#b#c` could mean filename `a` with anchor `b#c`, or filename `a#b` with anchor `c`. Both exist. Trying every split can find a match. No parser given just this string and catalogue can always recover the intended one. The same input would require two answers.

**Who still knows the split?** The writer does, while the two fields are still separate. Have the writer send the separator’s ordinal alongside the text. Split there before decoding. If each of the `k` occurrences can be intended in the same text with the same catalogue, the extra signal needs at least `k` distinguishable values and the ordinal suffices. Another convention could give the length of the transmitted first field in bytes under an agreed encoding. An editable parser alone supplies neither signal. If the writer and channel are fixed, look for a distinction that already reaches the parser, restrict the language or return the ambiguity.

**From repairing a parser to generating new methods.** Suppose we can build writers and parsers with different sets of conventions for conveying the split. Count a design by its two sets. For each convention we have matching implementations. We can combine them freely and set both programs to an agreed convention before use.

The old generator chooses one nonempty set and copies it to both programs. Now any pair with **some common convention** will do. Even after changing the test, the generator can never propose different sets. We could generate the sets separately and reject disjoint pairs. Can we devise a change that lets the two sets differ and still ensures a match?

1. What would the tester look for? A convention in both sets. **Choose it first.** Build it into both programs. Add any of the others independently to each. For example, suppose the smaller writer sending just the ordinal now wins. A successor must keep it and also read earlier texts that carry the byte length. A format tag reaches the parser with each text. Keep the writer and add the length convention to the parser alone. If the only remaining parser has fixed code for just one format, the proposal calls for a new implementation.
2. Return to the general construction with both sets free. Could we get every permitted pair? Take any one. Start with any member of its intersection and add the rest of each set. If a required implementation is missing, this argument about sets no longer gives us working programs.
3. What if the writer chooses freely at use and the parser must handle **every** choice? A common member no longer suffices. Give the parser the writer’s entire set, then add any further conventions to the parser. Check how it learns which convention the writer used.

**Back to your search.** Can you turn what the checker has to find into a parameter of construction? Which choices remain free? Who can set them? If the new test changes which parent survives, start with the material actually available at that first divergence (§4.12.1). Try the new operation there. Which property still needs examination on the resulting child?

**What will the generator favour?** A choice of convention can be just a way to construct a design. The same design can arise through several conventions. Count them separately if the search uses the chosen convention in its next step. Otherwise even a uniform choice among construction paths can favour some designs over others.

Suppose we want **equal chances for distinct candidates**. Take a finite nonempty set of first choices. With each choice `i` we can generate a finite nonempty family `Dᵢ`. Let `M = Σ |Dᵢ|` and let `N` count distinct candidates across these families.

* Choose `i` with probability `|Dᵢ|/M`, then draw uniformly within it. A candidate `x` in `d(x)` families has probability `d(x)/M`. Keep it with probability `1/d(x)`. Or keep it just when the chosen family is the first containing it in a fixed order. Either way each candidate survives with probability `1/M` per attempt. With fresh independent attempts the expected number to obtain one is `M/N`. A fixed allowance can run out.
* Can you find the sizes, draw within each family and check the memberships? Include this work. If you only need to enumerate candidates once, visit each family without internal repeats and keep each candidate on its first family as above. You need no sizes.

**Compare with generating first and testing afterwards.** Return to two freely chosen sets with at least one common convention. For `n ≥ 1` conventions there are `4ⁿ` pairs of sets including empty sets. Each convention belongs to neither set, either one alone or both. Avoiding “both” at every position gives `3ⁿ` disjoint pairs, so `N = 4ⁿ − 3ⁿ`. Choosing a common member first gives `M = n × 4^(n−1)` paths. With the correction above, compare `M/N` attempts on average with `4ⁿ/N` for uniform generation of all pairs and rejection of disjoint ones. Choosing a common member saves attempts on average below four conventions, ties at four and costs more above four. Compare the work per attempt too. If an incompatible pair must never be built, only the first route of these two qualifies.

**Can we dispense with retries?** Build both sets together, one convention at a time. For each of the four possibilities count how many ways it leaves to finish. With `r` conventions left, there are `4ʳ` if the sets already share a member and `4ʳ − 3ʳ` otherwise. Choose in proportion to these counts. Each step divides the count of completions after the choice by the count before it. Multiplying cancels the intermediate counts, leaving `1/N` for each completed pair. One uniform integer from 1 to `N` will also do. Divide that range into consecutive parts of those sizes and follow the part containing the integer, renumbering within it. This takes `n` decisions with integers of up to `2n + 1` bits. This assumes an exact uniform integer draw and joint control of the choices. Getting such a draw from fair bits can itself take retries.

**Can we avoid the repeats at source?** Require a submission to include at least one source from each of `n` disjoint pairs ([C.39.SMS §4.4](https://fpf.tools/C.39.SMS:4.4)). Choose one source per pair then whether to add its partner. This reaches all qualifying submissions. The full one has `2ⁿ` paths, each minimal one just one. Choose independently and uniformly at each step. Of `4ⁿ` equally likely paths, accepting just one designated path for each qualifying submission retains `3ⁿ` paths. The acceptance probability is `(3/4)ⁿ`. For uniform sampling without rejection choose first alone, second alone or both independently with equal chances in each pair. Each submission now has one path.

Overlapping pairs `{a,b}` and `{a,c}` yield repeats. Of the five qualifying submissions, four include `a` and one omits it. Split on `a`. With probability `4/5` include it and choose a uniform subset of the others. Otherwise take both others alone.

**What if the two developers must work independently?** They can agree on a signal first. After that, each sees only the signal and can choose any of their permitted sets. For access to every compatible pair, `n` possible signals suffice. Name the common convention. Fewer cannot work. Two pairs using different single conventions on both sides cannot share a signal. Crossing them would give a disjoint pair (C.39:4.3.4).

To give every compatible pair **the same chance without retries**, with the draws independent given the signal, we need `2ⁿ − 1` signal values. We can signal the writer’s entire nonempty set. Choose it with weight equal to its number of compatible parser sets, then draw uniformly among those. For a writer set of size `s`, the weight is `2ⁿ − 2^(n−s)`. No table is needed. Let the sender draw a pair by the count of completions above and signal only its first set in `n` bits. The parser developer independently draws a uniform nonempty subset of those `s` conventions and a uniform subset of the rest. For the first draw use the `s` bits of a uniform integer from 1 to `2^s − 1`. Every compatible response has exactly one such decomposition.

**Why so many?** Use a matrix with one row and column per nonempty set. Put 1 where they intersect, 0 elsewhere. The columns are linearly independent. In any combination giving zero, the row of the full set says all coefficients sum to zero. Subtract the row of the complement of any proper subset `Z`. The coefficients for nonempty subsets of `Z` sum to zero too. In increasing order of set size, each coefficient must therefore vanish. The rank is `2ⁿ − 1`. A uniform draw gives this matrix divided by `N`. Each signal contributes its probability times a product of two distributions, of rank at most one. Their sum needs at least as many terms as the rank. The same argument applies if every compatible pair must be possible under exactly one signal. Each signal then contributes the product of the two list indicators, and these products sum to the original matrix.

#### C.40:4.12 - Develop and use materially different continuations

Use this branch when progress in one direction is crowding out other possibilities, or when what you kept gives you no useful next move. What could you use, combine or develop next? A few well-chosen variants may suffice.

**What difference must we preserve?** Two constructions with identical behaviour may admit different edits (§4.11). Different encodings may give identical behaviour. Byte length can miss visual form and distance between parameters can miss differences in control. Describe what matters where the next operation uses it (C.17). Examine outcomes when necessary. Which input, response or trajectory would show the difference (§4.2)? If the observation misses it, change the observation before scoring. Retain consequential rare failures. One input leaves behaviour elsewhere open.

Name the kinds you need. A grid groups similar behaviour if the descriptors and resolution justify it. With neighbourhoods choose a meaningful distance and scale. Finer grids and extra dimensions can multiply examination and storage without changing a useful choice. An empty region may be unexplored or unreachable.

Could we regenerate the differences on demand? Compare separate variants, enumeration and a single construction taking the condition as input, such as a goal-conditioned controller. Include training, planning, observation and use.

**How can local competition protect variety?** In [MAP-Elites §3](https://arxiv.org/pdf/1504.04909) a better score in one cell cannot evict another cell’s winner.

1. Start from feasible candidates including a sufficient incumbent if available. Retain editable or executable material. Choose comparison conditions and quality criterion.
2. Choose parents. Vary or recombine them as allowed. A parent may come from a different cell. When none suffices, seek another starting point.
3. Determine behaviour and quality under those conditions. Assign the cell by what the candidate does. It can miss the requested behaviour.
4. Fill an empty cell of interest with a usable candidate. Replace an incumbent only if the collection better serves its use. Can we still make the next change or recover what it needs (§4.12.2)? When one winner suffices, prefer the higher score. At a tie or with incomparable scores, what would each allow next (§4.2)?
5. Choose another variation, use, re-examination or stop. Can we still carry out that operation with the material, inputs and conditions kept?

**Who gets to contribute?** For a parent to contribute an admitted descendant, we have to select it and let that descendant through. Under uniform choice each parent’s chance falls as the collection grows. Recent success depends on the collection and the operators tried. After moving a boundary, [whose trials should you count](https://fpf.tools/C.40:4.12.1)?

**What should we share early?** For the same proposals with fixed verdicts independent of the other proposals, selecting after union gives the union of the selections. Even reduced archives can preserve a chosen question (§4.2). Why, then, could timing matter?

* Exchange a test that exposes a known error. Independent lines can avoid it without adopting the same solution. Would the test reject an unfamiliar but sound proposal?
* Exchange a solution. Who could now combine contributions they lack? Who would abandon an independent attempt? A shared winner can remove the only alternative to reveal a defect.

Put both the known error and the same unfamiliar proposal, independently shown to work, to the original and revised tests. Keep protection against the error. For each test compare early and late exchange of the same material. Where did construction or selection first change? Which useful variants could still reach someone able to use them? A gain from revising the test at one time leaves the choice of time open.

**What justifies keeping a poor performer?** Protect its material and an opportunity to investigate a promising continuation. Even without an intended use we can ask what behaviour a region permits. Stop when finding out no longer warrants the cost.

Novelty search favours departures from a reference such as current behaviour and selected history. Choose observations, distance and how to update the reference. Recompute novelty when it changes. Exploring may need a longer history than using the results. Novelty alone gives no quality guarantee. Combine it with local competition where useful.

Crowding control and separated populations also depend on similarity, variation and exchange. Replacing each boundary variant with a slightly better neighbour toward the centre may steadily erase the range. Examine the collection. Did the line disappear through a missing edit, early rejection, neglect of parents or loss of an intermediate (§§4.7, 4.11)?

**What can the remaining material generate?** If parents have become too similar, try a restart around a useful result (*delta coding*). Fix that base. Generate permitted edits. For numerical deltas add each to the base. For other material supply the editing operation. Compare results with the unchanged base. Small changes can still be poor. Choose the range for the question and allow a wider search where useful. After a justified improvement fix the new base before restarting. A missing edit, uninformative test or exhausted question calls for a different response. Compare changing representation, starting afresh and stopping.

**Which lines could survive repeated contraction?** When too few kinds of descendants appear, consider thinning the experimental population and letting it grow again. Compare with a restart, uninterrupted search and direct trials of offspring (§4.11).

Suppose we draw `q` of `n` occupied groups (`1 ≤ q ≤ n`) uniformly without replacement and keep all their members. A line present in `r` groups survives if we draw any of them. At each draw after `i` misses the chance of another miss is `(n − r − i)/(n − i)`. Multiply for `i = 0,…,q−1`, stopping at zero. Subtract from one. Keeping one of four groups gives a line in three groups a ¾ chance of survival. A line in just one has a ¼ chance.

**What is the unit of selection?** Group size never entered that calculation. With uniform sampling of individuals, count individuals instead. Keeping one member per selected group or protecting a champion changes the calculation again (§11).

* Specify the groups, population, permitted reproduction and variation, population limit and interval. After contraction breed from survivors. Examine and admit offspring under the quality and diversity criteria. If admission normally replaces one member, allow growth under a temporary rule with the same essential requirements.
* Can they refill and spread before the next event? If regrowth fails, report why and revise the cycle or stop. Before each new draw use the current descriptors to regroup survivors and offspring. Resolve collisions and count occupied groups again. With fewer than `q`, revise the rule or stop. For selection to favour the *capacity* to spread, descendants must inherit means of spreading again (§4.2.5). One lucky spread or high present fitness leaves this open.
* Compare useful results over complete cycles including loss and rebuilding. Keep usable answers outside the experiment where possible. Reintroducing them changes the cycle. Stop when continuations cease to justify the cost.

**Revisit the archive.** Contraction can change the data used to learn the descriptors. A new map alone proves no gain in behaviour or coverage. A lucky trial can inflate both estimated quality and apparent coverage. Reserve effort for consequential observations. Keep the conditions and evidence. Repetition can refine an estimate while leaving a common defect or an untried situation open. Distinguish expected performance and repeatability.

Under changed observations or descriptors, characterise the affected candidates again. Recover observations, repeat examination where needed and possible, or leave the result open. Keep useful history. Remove obsolete memberships, reassign and resolve collisions. A new entry threshold leaves observations and historical admissions intact. Reconsider affected entries and rejections for a new selection. Alternatives to a failed winner cost upkeep and rechecking.

[Which losers would win now](https://fpf.tools/C.40:4.12.2)? Reopen affected rejections (§4.2). Even all the old losers can miss a new line (§4.12.1). Preserve a means of exploring beyond what the descriptor or generator learnt.

Try the handover before discarding evidence (C.18 §4.1). Can successors judge the earlier trial and choose and make a repair? Identical failures can need different repairs. Group possible findings of another trial by what the recipient could tell in time. For a guarantee find a feasible action per group with successful continuations throughout it. Repeat at each choice with the remaining means and time (C.43 §4.3). When failure is allowed compare the risks and gains with and without the trial, including displaced work (C.43 §4.4).

**Which contribution should reach the next operation?** *What made the difference? → What actually passes on? → What must recipients acquire or reconstruct? → Which operation would now fail? → What should we change in selection?*

* **To choose**, supply candidates, differences and conditions. Use the recipient’s method to choose. C.18 covers claims about the archive and front. C.19 covers continuing, narrowing, retaining or retiring lines.
* **To vary**, supply the construction and means to edit it. If two bits must sum to one, sampling them independently from `01` and `10` can produce `00` or `11`. Transfer the pair together (§4.11.1). That exhausts the allowed pairs. Seek variation elsewhere. For a learnt generator supply fitting and generation (§4.11) and examine proposals. How much training history should we retain? Weigh any reduction in loss against training, storage and reliance on stale examples.
* **To learn**, look for good local examples even among weak performers. Give the situation, actual action and outcome. Pass on how to select further examples. Can the recipient observe what matters, interpret the action and learn from it? Apply the learning method and examine the recipient’s behaviour (C.36 §4). For expert and human contributions also use C.40 §§4.8 and 4.10.
* **To combine**, specify how inputs reach each component and how a vote, average, selector or assembly of action parts produces an action. Averaging two ways around an obstacle can lead straight into it. Develop a missing selector (§4.7). Compare the whole with an adequate single method under common conditions.

**Can we select for something we do not pass on?** Yes. [Trace what survives learning](https://fpf.tools/C.40:4.2.5). If the encoding cannot carry the acquired change, how can descendants reconstruct it? Compare fresh and continued learning (§4.7).

**Which history does a component need?** An idle component can be out of date. One updated on its own imagined actions can have the wrong history. Supply the actual history or justify a state transfer. Can we redesign for the state available? Restart only where it preserves the use. Test switches and the combined trajectory including input availability at the instant of selection. Identify any remaining gap.

**Which partners make an improvement possible?** Judge compatible combinations. Relate outcomes to the participating versions, partners and connections. Compare a proposed change and the incumbent with the same partners. Vary partners to reveal complementarity. A weak component can improve the whole and a stronger one can impair it. An average over sampled combinations describes those occasions. It leaves individual causal contributions open. Use the results to develop parts together and retest affected wholes after a change in partners or selector. Diversity can still disappear.

Return the material and how to use it again. A sufficient direct answer may make the larger arrangement unnecessary. Include generation, repeated examination, learning, selector development, storage, recovery and recurring use in the comparison. We can stop a line and retain useful material until its use no longer warrants the cost.

##### C.40:4.12.1 - Which parents can replace one another?

*What can each parent produce? Which change can I choose and carry out? If I keep one parent, can I still make the next change from the result I actually get?*

Two parents can meet the same criterion, even match in every feature used for selection, and leave different continuations (§5.15). Start with the missing change. If renaming the parts carries every permitted edit to a permitted edit with the corresponding result, and back, carry a whole sequence across one edit at a time ([C.29.1 §4.3](https://fpf.tools/C.29.1:4.3)). Does the renaming also carry the right to edit a particular part ([C.3.5 §9](https://fpf.tools/C.3.5:9))?

**One goal already known.** Suppose you have a finite graph of the actual choices. A point gives the material and everything needed to determine its subsequent opportunities. Each arrow gives one selectable edit with its result, at unit cost. A child you can deliver but cannot use as a parent may be a goal. Give it no further edits. If the whole collection determines this, use collections as points.

Mark the goal states zero. From each layer give the next number to every unmarked point with an arrow into that layer. Each first mark is the least number of edits needed. Any shorter route would have entered an earlier layer. Keep a next edit towards the goal at each mark. With incoming lists, one scan of points and arrows suffices. Keep a starting point with the lowest mark if only the shortest route matters. If no starting point is marked, look for an edit into the marked region or another starting point. Unmarked means unreachable only with complete coverage.

**The next edit may be chosen later.** To preserve the available kinds of edit and where each can lead at every step, label each arrow by the kind of edit. The developer must be able to choose the actual arrow within that kind. Begin by grouping points with the same required observations.

1. For each point list the distinct pairs (edit label, group reached). Include an empty list for a dead end. Split each group by equality of these sets. Ignore order. Use the old groups throughout the round.
2. Repeat to stability, or for just the number of edits to be protected. The initial groups separate observations. A first split exposes a difference in moves to them. A later split can trace back to a difference several changes away. Use it to find the missing edit, permission or intermediate.
3. At stability any member of a group can match a step from any other into the same next group. **From the actual result**, find its own matching step. This proves preservation for every finite sequence. For a fixed horizon, after each edit use the groups from one round earlier. They match the remaining number of steps. No grouping with the required observations and this matching property can avoid any split. Inductively, matching into its own groups also matches into the coarser groups of the preceding round.

For `n` points and `m` arrows, allow at most `n` rounds including the last check. For a small graph, sort the pairs in each list, remove duplicates and compare lists within each group. Pairwise comparison scans each list at most `n` times per round. Budget for storing the graph and obtaining the arrows first. If only positive records survive, a missing arrow can mean that no one tried the change. Protect the distinct parents pending inquiry or rely on verified routes only.

This comparison preserves selectable alternatives. Sampling a child, matching the chance of obtaining it, and acting without knowing which parent you have are different questions. To use this result after handover keep the working material or a way to reconstruct it and the means to perform the matching edits.

**Which parent should I try after moving group boundaries?** Return to the trials in §4.12. Suppose every attempt changes one parent and the selection rule uses past admissions. Assign each attempt to the **new group of the parent actually tried**, even for a parent long since displaced. Recover its features at selection, before the edit. Count success by whether its child entered the collection **at that attempt**. If the same parent feature determines all new intervals along one axis, keep attempts and successes at each distinct parent value. Sum within the new intervals. Moving a boundary past just one value recovers its two numbers by subtraction, so exact answers at every such boundary require those distinctions.

Suppose the rule now prefers the larger historical success fraction between two groups that both have an available parent and partition the attempts, with at least one attempt in each. Out of `n` attempts, `s` succeeded. The first group has `a` attempts with `x` successes. It wins outright exactly when `x/a > (s−x)/(n−a)`, or `nx > as`. Give ties to the second. Test just the threshold `⌊as/n⌋ + 1` for `x`. If it exceeds `a`, the first group cannot win. With two earlier breakdowns of the same attempts and each attempt’s old and new group memberships, [C.29.1 §4.4.1.1](https://fpf.tools/C.29.1:4.4.1.1) can settle this comparison even if individual outcomes are missing. Check that the competing histories really could arise under the old selection rule before declaring a loss.

**How long will that choice stand?** Keep the groups fixed. Suppose only failures of the second group follow and we want the first switch. After `r` failures test `(n+r)x > as`. While the second wins, keep a countdown of `⌊as/x⌋ + 1 − n` failures if `x > 0`. At zero successes in the first group it never overtakes. For example, give each group four trials in advance. Success counts (1,3) and (2,2) both give four successes and select the second. With (1,3) it takes nine more failures there to switch. With (2,2) it takes just one. If a success or a new grouping is possible, return to the distinctions it needs (C.29.1:4.4).

**What if admission itself changes?** Suppose the archive keeps the method with the lower worst time across test sources. Use the timings in C.18 §4.4.5. Start with C, try B, then try A. Now withdraw X from scoring alone. Keep development resources and the other timings fixed. Which attempts succeeded?

* **Recount what happened.** B displaced C (80 against 85 seconds). A lost to B (90 against 80). Moving a group boundary can change where we count the success of the parent that produced B. The admission stands as a historical fact.
* **Compare the same attempts under the new rule.** Start with the revised initial archive. At each attempt compare with the incumbent **left by the previous comparison**. B loses to C (70 against 60), so compare A with C. A wins (30 against 60). Both counts show one admission, for different attempts. We need the timing evidence for the rejected A even if we can no longer build it. For a proposed series of admissions and refusals, follow that series to identify the required comparisons. C.18 §4.4.5 tests them all against one set of withdrawals.
* **Let admission steer generation.** Suppose we always edit the incumbent. The same first edit still produces B from C. The recorded A came from B. After B fails to enter the archive, we would instead make a second edit to C. What can that edit produce? Recover the permitted edit, starting material and observations that still apply (§4.8.1). For example, if that edit uniquely gives D and ties favor the incumbent, we need only establish whether D finishes every remaining test in under 60 seconds to decide its admission. A previous trial under the same conditions might suffice. If none settles it, seek the missing result only if it matters (§4.8.2).

Return to your search at the **first choice or change of state that could differ** (§4.8.3). Regrouping past successes can change the next parent while the archive still holds the same candidates. Conversely, an admission can change the archive even if the next parent stays the same. Carry the revised state forward. If a response is missing, what can you still conclude across possible continuations (§4.8.2)?

##### C.40:4.12.2 - Which losing variants might the next developer need?

*What could become possible if a restriction went away? What could win if we compared different groups? Can I still build it and make the next change?*

Start with a finite collection of ways to construct candidates. Include ways you can recover even though the present generator skips them (§4.2). The successor learns which restrictions have been lifted before choosing a way. For each way x find the restrictions R(x) you must lift to use it. Suppose it works exactly when all those restrictions have been lifted. Others can be lifted without spoiling it. Check that lifting just R(x) is allowed. Keep the constructions and their results fixed. Check that the successor can actually perform them.

**Which ways could we replace?** Try each under just its own permissions. Can the successor obtain the required result there with what you propose to keep? If so, the same construction works under every further relaxation. If no retained construction can do it there, that request defeats the handover. This is the same argument as testing a proposed derivation on the premises of the old rule (C.39.SMS:4.4).

For one result with interchangeable constructions, keep one for each inclusion-minimal set of permissions. A larger set contains a minimal one. At a minimal set only a recipe requiring that set can work. This concerns the given constructions. A new generator can encode many of them together. If the successor must be free to choose a particular method or edit, include that choice in the result.

**Which could win?** Suppose each group keeps one parent under a fixed strict total order after breaking ties. At the first opportunity for x, look for a better rival y in its group with

`R(y) ⊆ R(x)`.

That rival will still qualify whenever x does. Otherwise x wins when just R(x) is lifted. Keep or reconstruct the possible winners. Each excluded rival in turn loses to a better one until a retained winner is reached. For n constructions, at most `n(n−1)` pair checks suffice. Include the work of obtaining them and checking their requirements. If even the list is too large, use a shared construction where possible (C.39.SMS:4.4). A partial list establishes no absence of rivals outside it.

**What if the developer can move a boundary?** Suppose the values of one characteristic form a partial order. Allow any split into a lower group and its complement, independently of permissions. A lower group containing a value must include everything below it. Keep equal values together and allow either group to be empty.

Try x under just its own permissions. Its smallest possible lower group contains exactly the values at or below its own. Its smallest upper group contains exactly those at or above. Both splits are allowed. Keep x if it wins either comparison. If it loses both, every larger group on the corresponding side includes a rival that still beats it. Before discarding observations, check whether the rule for setting the boundary itself needs them.

With common permissions, keep the best at each value for the calculation. If the values form a chain, scan from each end and keep each new leader. **Incomparable values need separate comparisons.** For example, suppose the only three values present are pairwise incomparable. Each can form a lower group on its own. Putting the worst between the others on a line would lose it in both scans.

Use the diagram of immediate predecessors **among the distinct values present**. Two of these may be neighbours even if the full scale has intermediate values. Start each value with its own winner. Once all its immediate predecessors have contributed, pass the best so far to each immediate successor. This gives the best at or below each value, since every strictly lower value reaches it by such steps. Reverse the arrows and start afresh to find the best at or above. Each pass uses each arrow once.

For example, methods A, B, C and D use successively more memory. From fastest to slowest they rank B, D, A, C. With equal permissions the scan from A keeps A and B. The scan from D keeps D and B. At a cut just after B the winners are B and D. Moving it to just after A brings back A. No single cut brings back C. With two cuts we can isolate C, so now we need all four. Now suppose D alone needs an extra permission. Without it C wins the upper group at the original cut. If the original groups can only merge and eligibility stays fixed, comparing their winners suffices.

**Can we resume from the winner?** Recover the material, permission to change it and the means to perform the edit. A winner's name may settle a comparison. A parent that never wins might be the only way to produce a required child. For instance, C might be the only implementation with an editable parser. To add a new input format, retain C or a way to reproduce that parser. If the edit itself is missing, derive one in §4.11.4. Try it from the parent you can still use (§4.12.1). If a new winner changes which candidates get generated, stop using the fixed collection at the first such change. Rebuild from there.

