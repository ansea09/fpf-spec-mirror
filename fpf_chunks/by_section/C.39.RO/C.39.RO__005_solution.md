---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:4 — Solution"
line_start: 103160
line_end: 103265
dependencies:
  - "A.3.1"
  - "A.3.2"
  - "B.5.QD"
  - "B.5.RC"
  - "B.5.RR"
  - "B.5.TU"
  - "C.39"
  - "C.40"
keywords:
---

### C.39.RO:4 - Solution

*How did I get it? → What will vary? → How will I make that choice again? → Why will it work? → Where could it fail? → What can I keep, restrict or improve?*

#### C.39.RO:4.1 - Recover the useful construction

Try continuing with the old answer. Where could the next practitioner use it as it stands? They may need the same transformation on new material, an intermediate result or a way to adjust the construction. If the old answer suffices, stop. Otherwise trace the materials, operations and dependencies that produced what you need. Why did it serve? Recover hidden contributions with B.5.RC or the subject Method.

#### C.39.RO:4.2 - Separate case values from application conditions

What can the next user actually vary? Recover what each input denotes and how the practitioner obtains it. Take each value the old construction used. Who supplied it? If it followed from another value, keep the dependence and work out when to recalculate. If it was assumed, find the first step that would fail without it. Can the user establish it again, measure it or compensate for the change? Keep the conditions still needed, including common units and references, physical relations and permissions. Distinguish inputs outside the operation's scope from requests you can show to be infeasible.

#### C.39.RO:4.3 - Construct the reusable operation

* **Parameterise.** Recover the old rule where you can. Show the next practitioner which inputs it uses and how to obtain them (§4.2). If the value came from trial and error or you cannot establish how it was chosen, derive constraints on a replacement from what must be true after the step. Where several values work, recover what makes one preferable or leave the choice open.
* **Compose.** Prepare the inputs, perform the operation and interpret its result. Check meanings at the joins. Keep the order where it affects the result.
* **Replace.** When a step fails under variation, find another that gives its successor what it needs. Keep the steps whose conditions hold. Develop a missing step with C.39 or put theory to work with B.5.TU. What can you already get?

**I keep making the same correction. Where should I change the method?** Start with a correction you made or want to try. Trace the original result to the operation that produced it as far as you can (§4.2). Follow the original and corrected results into use. Try making the next decision, explaining it and revising it where the job calls for that. Look for the first difference that would affect the work, its timing, the grounds for a conclusion or the freedom to choose. Use those effects to identify what to improve and what each use still needs. Check which choices remain open under the applicable rules and commitments. Preserve the results and grounds that other uses still rely on.

1. Work back one operation. Try changing the inputs, the operation or both. For an input you cannot set directly, repeat at its source. Where could you or a supplier still change it in time? If you rely on a supplier, check what they could supply and when. Before counting on it, establish what secures delivery. Check any promises separately. If the input must stay fixed, try changing the operation that uses it. Can you still obtain the inputs together? Keep whole combinations where choices depend on each other. A different input and a different rule can give the same improvement. [What can you work out without trial?](https://fpf.tools/Library.Reference:7.3.3.3) Where would you still want the old rule?
2. Follow each proposed change forward into **other uses of the same choice**. Try the revised result in each. Work back from any loss to find what would let that user continue. Where the change helps one user and hurts another, try a way to provide for both. When you combine proposals, check what each still obtains. A later revision may have overwritten an earlier one. Try the construction from the start, including the decisions about which steps to perform. Changing an input or a rule can make a previously unused step decisive.
3. Where uses can occur together, try them together. Include what each takes from or supplies to the others. Treat that combination as one case. For each case keep the choices you have established will work. Where the same choice must serve several cases, keep only choices that work in every one. If that intersection is empty, check for untried options, choices still in doubt and limits you may have set too tightly. Once you have ruled out every common choice, find a group of cases that cannot share one. For a finite list, try removing one case at a time. Leave it out of the argument if the rest still cannot share a choice. Can you tell the conflicting cases apart when you choose? Where you may choose separately, use the difference as a new input ([C.39.INV §4.3.1](https://fpf.tools/C.39.INV:4.3.1)). Regroup all the cases by what the new input lets you distinguish and try again. If you cannot use the difference, consider delaying the choice, separating the operations or keeping a local correction. If **no** permitted combination of inputs can produce what you need, [work out what a replacement must supply](https://fpf.tools/C.39.INV:4.4.1).

**Which decisions can I reconstruct?** Compare the time and space needed to keep the inputs and intermediate results with the cost of obtaining them again. For a question about the original performance, establish that the same inputs, choices and conditions can be recovered. When you cannot repeat a choice or observation, preserve what the next correction will need before it disappears.

**What if I can get several proposals for the correction?** Before trying one, [can I combine the proposals](https://fpf.tools/C.39:4.3.4.6)? Where several later steps need the same answer, can I keep it, use it twice and still rely on it? Count each production once if so. Otherwise work back from the final use and charge each call for the calls it makes. A short instruction can require much repeated work.

**Can partial corrections give one procedure?** Suppose you can correct every pair on a finite list of at least two uses. Suppose also that you have an operation that combines any three of the proposed or intermediate corrections so the result suits any use that at least two of them suit. What justifies that operation? If each use has a unique correct answer and each correction returns an answer, can you tell in time when two returns give the same answer for that use? If so, compare the three in pairs and return an answer that occurs at least twice whenever there is one. With three different answers, return any of them. No two were correct together on that use. If different answers can both work, justify the combination on those terms before relying on it. In a procedure that evaluates all branches, each call must yield an input to its successor even on uses it need not solve. Check this for intermediate combinations as well. A missing answer can stop execution before the two good ones help.

[Combine overlapping intervals](https://fpf.tools/C.39.SMS:4.3.4) to share intermediate results. Put the uses in any order. For each interval of three or more uses combine the corrections for all but its first use, all but its last, and the pair of ends. Each use has two supporting answers. If each call repeats the work, the first two calls reduce the length by only one. Instead divide the uses as evenly as possible into three groups. Omit a different group in each call. Again every use has two supporting answers, and each call takes at most two thirds of the uses rounded up. Stop at pairs. Omit a third call only if the first two already settle what to return and nothing else needs that call. If trying one proposal uses up material needed by the others, what can you settle before trying it? Check that the material and time allow the chosen execution.

**Could I just fix it at the end?** Try one way for the finisher to obtain information. Check what they can obtain together in time to act. Hold that information fixed, including any request they receive. Would one available repair serve all the beginnings still possible? If so, compare its repeated cost with changing the source. If no repair works throughout, try another way to obtain information, preserve what would distinguish the beginnings or intervene earlier. In either place the practitioner must be able to find a suitable repair and carry it out in time. [Can the next repair still be made separately?](https://fpf.tools/C.37.MM:4.4)

#### C.39.RO:4.4 - Explain what the operation supports

For a deduction leave the inputs variable. Follow the branches, premises, exceptions and conditions for finishing. A bound may settle both the result and its optimality for a given criterion (§5.1).

**Derive the choice and its limit together.** Suppose one setting c must approximate each of a finite nonempty set of values on the same scale. Let m and M be the extremes. For absolute error at most T ≥ 0, each value v requires v − T ≤ c ≤ v + T. The common interval runs from M − T to m + T. It exists exactly when T ≥ (M − m)/2. Thus the midpoint attains the least possible worst error if it is available. With restricted settings choose an available point nearest that midpoint if one exists. Moving either way adds the distance moved to the worse extreme error. With a nonempty set of available settings but no nearest one, every available choice can be improved. For a fixed tolerance, test for an available setting in the interval even then. For an additive effect subject to variation, [derive the permitted range of the contribution you control](https://fpf.tools/C.39.INV:4.3.1).

For an empirical expectation give the observations and conditions for repetition. A physical change can invalidate the application of a sound calculation. Supply the grounds the use requires and carry out any prescribed checks. For an optional proof, model or observation, weigh the expected gain for the conclusion or its use against the cost (C.11.DUA §4.2).

#### C.39.RO:4.5 - Examine a changed use

Use the grounds for the requested range. If a consequential doubt remains, ask what would distinguish the alternatives. Try an input on which their results differ, or check the premise on which the conclusion depends. If the evidence falls short, state what it still supports and where the uncertainty matters. Demonstrate where readers need it and conduct commissioned trials. Calculation under a physical model gives a setting, bound or prediction. For actual delivery obtain evidence of what was delivered in the run.

**Can I tell when to act here?** For a prescribed answer, look for two possible situations that require different answers or different grounds for the same answer. If several actions could serve, apply §4.3 to all the situations you cannot yet distinguish. Every pair may share an action while all together share none. How does the new source of information represent the difference? Check the rule that reads the evidence against what can actually occur, including the possible reasons for an absent observation. Then find an action available here and establish what it changes. Check the reading and the ability to act on it separately ([§5.3](https://fpf.tools/C.39.RO:5.3)).

Would the result serve? Repair the dependent step or restrict its use when a premise fails (§5.3). One failure may leave other attempts open. To exclude a family find what defeats **every** member. A worked case can reveal a defect. A general conclusion needs its argument or empirical grounds.

Can you keep the operation but change where you use it? The best setting for a whole run may disappoint. Try the same rule on parts. How will you divide the run and handle the joins? If the limiting assumption is compulsory, reconsider the action or the question. B.5.RR revises the affected reasoning and B.5.QD develops a new question.

##### C.39.RO:4.5.1 - How often must we change a setting?

For each position in a known finite sequence find the settings that work there and that you can actually use. Suppose the initial choice is free. At specified gaps you can switch freely. Neither the choice nor the switch affects which settings will work later or when and how you can switch again.

**Where must the setting stay fixed?** Join positions across every forbidden gap. For each resulting block, keep the settings that work throughout it. An empty intersection rules out the plan. Any choice from the intersection works at every position in the block. Thus replacing blocks by single positions preserves both feasibility and the number of switches. For settings given by intervals keep the tightest lower and upper limits, respect excluded endpoints and check for an available setting between them.

If a setting still works at the next position, what could prevent keeping it? The next permitted switch may be too late. Before forgoing a switch check whether the setting works through the entire next block (§5.1).

**Back to the sequence.** Keep extending a group by whole blocks while some setting works throughout. When the next block would leave none, choose a common setting for the group and start again at that block. Finish the last group the same way.

**Why the fewest changes?** From the first block of a group through the first block that would not fit, at least one switch is necessary. These stretches share no gap at which you can switch. No single switch can count for two of them. Our construction uses one per stretch. Other placements may work.

When does a separate check on every pair suffice? Take a finite group of positions. Each admits a nonempty interval on the same ordered set of available settings. Each interval excludes settings below it and settings above it. The exclusions from below are nested, as are those from above. Choose a position excluding the most from below and one excluding the most from above, comparing by inclusion. A setting that works at both works everywhere. If one position supplies both limits, any setting that works there suffices. For arbitrary sets check the whole intersection. See [§5.1](https://fpf.tools/C.39.RO:5.1) for both kinds of choice and [C.40 §4.8.3](https://fpf.tools/C.40:4.8.3) for search weights.

**How few switching opportunities can we arrange in advance?** Suppose we can leave an opportunity unused. Choose one schedule of gaps for all the runs. Count the opportunities provided, even on runs that use fewer. Take a finite list of possible runs with the same positions and available gaps. The settings and switches we choose do not affect which settings will work later, which adjustments will be available or what reports we will receive. At each choice, the agent deciding can use [all the information available for earlier choices](https://fpf.tools/C.43:4.6) as well as the new reports received in time. If the role passes to another agent, establish what reaches that agent before relying on this assumption.

At the start of a group, put together the runs we cannot yet tell apart. For each such set, keep the settings that work on **every run in it throughout the group**. We must pick one of these settings and can do so independently for each set. As we extend the group, keep using the information available at its start. To act on a later report, we need a new opportunity.

Extend by whole blocks until some set has no setting left. End the group just before that block and start again there with the information then available. If all the remaining blocks fit, keep them together. If a single block fails even with what we know at its start, the plan is impossible. Why does the earlier proof still work? Any uninterrupted setting chosen earlier could also have been chosen at this start. We remember at least as much and can still make the same choice. Each group together with its first failing block therefore needs an opportunity within that stretch. As above, no gap can serve two such stretches. Check any separate limit on changes in an actual run. If earlier choices affect later offers or observations, [derive those continuations first](https://fpf.tools/C.40:4.8.3).

#### C.39.RO:4.6 - Make the operation usable at the receiving point

To **apply**, give the meaning of the inputs, how to check that the operation applies to those inputs here, how to obtain the output and what it settles. Include grounds for a sufficient bound or impossibility result. To **adapt**, show why it works, what the change affects and what can stay.

To credit **invention**, recover choices the practitioner made independently. What did a tool, colleague or example supply? Using a supplied operation shows application. Someone else can prove it works. If the author must justify the choices, obtain the author’s reasoning.

**Would even proof of the old result suffice?** Keep everything the next developer receives, including the grounds for any refusal. Vary the inputs.

* With each situation known, could the developer construct the result in time? Impossibility can settle feasibility. To deliver the result there, change the work.
* If each situation allows a construction, can the developer choose and execute one that works across the whole group? Then the missing details may be dispensable. Otherwise seek a timely observation. Reconsider the **whole** group left by each report (C.43:4.2). C.39:4.3.4.2 treats observations available in advance without changing the work. Where is the choice easier? Who has the means and authority?

**Should I ask for finished variants or learn how to make them?** Start with a choice the successful construction made for you. Change it. Trace where the old choice was used. Work out which other parts must change with it for the result to serve its purpose and comply with the applicable rules (B.5:4.2). Can you prove that every variant you produce this way works and that you can supply one for each revision you promised? If a supplier must finish the variants in advance, ask which revisions the *same* variant can serve.

**When is a stock of finished variants enough?** Take the cases to be covered, including any promised ones. Treat uses that one variant must serve together as one case. For each case mark all variants that pass the test in question. For a construction, test the result against the stated constraints. For a request, compare what the variant supplies with everything that was asked for. To judge usefulness, try continuing the recipient’s work with the result. Check compliance with rules and commitments separately. Keep the marks distinct when the answers differ. For actual use, keep only variants that serve the purpose and satisfy all binding terms. You need at least one marked variant for each case and a way to choose one in time. For each report the chooser could receive, take *all* the cases still possible on what the chooser knows. Find one variant marked in every one of them. A case can occur in several groups. Check that you can supply the chosen variants together.

**How can I design variants when a request calls for different conventions on two parts?** Take a construction with finitely many parts, each with the same two possible conventions. [Which parts must switch together](https://fpf.tools/C.40:4.11.1)? If any request would separate two of them, no variant can meet it. Otherwise count them as one. Check for remaining restrictions in just one direction. First solve the case of free choice of the remaining switches, with every combination working and all variants eligible for approval together. Initially all parts use the same convention. We know the eligible pairs of distinct parts. With no pair to separate, keep the original. Each request requires different conventions on the two parts of just one such pair, in either order. Suppose the recipient learns which pair in time to select a variant. If the recipient can edit and qualify in time, switch one member. If only approved procedures can be selected, how many extra ones must we supply?

**Build the variants together.** Give each part a row in a table. Add one column per extra variant, writing 1 where that variant switches the part and 0 elsewhere. To serve a pair, find a column where its rows differ. Thus rows must differ on every pair that could be named. To design the variants, design the rows first.

* If any two of `k ≥ 2` parts might be named, write the numbers 0 through `k − 1` in binary, padding on the left with zeros to the width of the longest row. Read each column as a procedure. Exactly `⌈log₂ k⌉` extra procedures suffice and fewer cannot work. With `b` columns there are only `2ᵇ` distinct rows. The original separates no pair.
* For a restricted list of pairs, join two parts by an edge if they might be named together. Assign a colour to each part so neighbours have different colours (C.29.1:4.4). For a first design take the parts in turn, reuse a colour absent from the neighbours already assigned and add a colour only when you cannot reuse one. Encode the colours instead. The fewest colours `χ` give the exact minimum `⌈log₂ χ⌉` because the distinct rows of any successful table also serve as colours. A colouring you can find cheaply already gives a construction. To claim the minimum, rule out all shorter codes.

**What if the recipient cannot tell which pair?** Keep the freedom to set the parts independently and approve any collection of variants. For each possible report, join every pair the recipient still has to allow for, given everything else they know in time. One variant must separate all edges of this graph because the recipient has to choose before learning anything more. Assign opposite conventions at the ends of each edge, propagating the choices through each connected component. An odd cycle makes this impossible. Otherwise the assignment is consistent, since two paths forcing opposite conventions at one part would give a closed walk of odd length and hence an odd cycle. Either assignment on each component works if all switches are free. Reuse one variant for several reports exactly when the union of their edges admits such an assignment. With a finite list of reports, try grouping them. The fewest groups that pass give the fewest variants. Each group can use its assignment, and any successful selection groups reports by the variant chosen (§5.2).

**Could a switch force another without being forced in return?** Draw an arrow from each switch to each one it requires. Apply the same direction to the rows. A 1 in the first row requires a 1 in the second in that column. When these are all the restrictions, every column obeying the arrows works. To separate two rows, try setting the first to 1, setting every switch its arrows reach, directly or by further arrows, to 1 and leaving the rest at 0. If this reaches the second, try the opposite direction. If both directions fail, the two must switch together.

For a chain of `k ≥ 2` switches with every pair eligible and separately identified, a column can only stay constant or change once from 0 to 1 along the chain. It can separate at most one adjacent pair. Thus we need `k − 1` variants. If the chain is the only restriction, putting the change at each gap in turn supplies them all. They separate every pair since every pair spans a gap (§5.2). For other restrictions or several possible pairs behind one report, keep only columns meeting the restrictions and check whole requests below.

**What if approvals restrict the variants?** The colouring bound still applies to the pairs that must be separated. The chain bound of `k − 1` applies when the implications along that chain remain in force and every adjacent pair still needs separating. Mark the pairs separated by each permitted column. If each column can switch just one part and every pair may be requested, at most one part may never switch. Switching all but one in separate variants suffices, so k − 1 are needed when those variants can be approved together.

For a fixed catalogue let a column represent any permitted variant. Mark all requests that it can meet. Starting with a column covering the most remaining requests can quickly yield an upper bound if you finish covering the requests. A poor first choice may block a solution when approvals interact. To settle a contested minimum, take any uncovered request and branch over the still permitted columns that can meet it. Every solution must use one of them. Keep approvals compatible. Stop a branch that cannot cover some request or already needs as many variants as a known solution. With a finite catalogue and freely omissible variants, exhaustion of the shorter choices proves the minimum. If approval can require a companion variant, test whether the selected set can be extended to an approved one. Count every addition. For the minimum compare all eligible extensions within the remaining allowance. Rejecting the first unapproved set can lose the only solution.

**Must several distinctions hold in the same variant?** Treat each whole demand as one request. The same test applies to the demands left open by a single report. Mark a column only if that variant meets every part of the demand together (§5.2). Compare the cost of preparing and approving variants with that of qualifying the recipient to make the change.

