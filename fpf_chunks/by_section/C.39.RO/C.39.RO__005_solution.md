---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:4 — Solution"
line_start: 92425
line_end: 92508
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

What does the next use need? The same transformation on new material, an intermediate result or a way to adjust the construction? If the old answer suffices, stop. Otherwise trace the materials, operations and dependencies that produced what you need. Why did it serve? Recover hidden contributions with B.5.RC or the subject Method.

#### C.39.RO:4.2 - Separate case values from application conditions

Choose what the receiving use may vary. Give each input a meaning. Timing offsets can vary in milliseconds while sharing one time reference. Keep the relations the operation needs. Can you take extremes of an empty set? Does the conflict partition assume symmetric conflicts? Who can apply a constant correction? Would flow stay steady throughout? Explain how to use changed values and what to report when a valid request cannot be met.

#### C.39.RO:4.3 - Construct the reusable operation

* **Parameterise.** Replace “subtract 42.5 milliseconds” with “subtract the midpoint of the extreme offsets.”
* **Compose.** Prepare the inputs, perform the operation and interpret its result. Check meanings at the joins. Keep the order where it affects the result.
* **Replace.** When a step fails under variation, find another that gives its successor what it needs. Keep the steps whose conditions hold. Develop a missing step with C.39 or put theory to work with B.5.TU. What can you already get?

**I keep making the same correction. Where should I change the method?** Start where you know what is wrong. Which result must change? What must stay right? What may change with it? Keep the reasons and the freedom to revise that the next use needs.

1. Work back one operation. Try changing the inputs, the operation or both. For an input you cannot set directly, repeat at its source until you reach a choice you can make. Can you still obtain the inputs together? Keep whole combinations where choices depend on each other. A different input and a different rule can give the same improvement. [What can you work out without trial?](https://fpf.tools/Library.Reference:7.3.3.3) Where would you still want the old rule?
2. Follow each proposed change forward into **other uses of the same choice**. Bring their requirements back too. A single revision must work for them together. Try the revised construction from the start. It can now take a path you never traced.
3. If a common choice fails, find the uses that pull it apart. Can you tell them apart when you choose? Use the difference as a new input (§5.3). Otherwise delay the choice, separate the operations or keep a local correction. If **no** permitted combination of inputs can produce what you need, change what the operation can do (§4.5).

**What if I can get several proposals for the correction?** Before trying one, [can I combine the proposals](https://fpf.tools/C.39:4.3.4.6)? Where several later steps need the same answer, can I keep it, use it twice and still rely on it? Count each production once if so. Otherwise work back from the final use and charge each call for the calls it makes. A short instruction can require much repeated work.

Suppose I have a correction for each pair of uses and an operation on three proposals that preserves suitability whenever two proposals are suitable. [Building on overlapping intervals](https://fpf.tools/C.39.SMS:4.3.4) lets me share intermediate results. If I have to repeat the work, each interval of three or more requires a call without its first use, one without its last and one for the pair of ends. The first two calls each save just one use. Instead divide the uses as evenly as possible into three groups. Build a correction omitting each group in turn and combine the three proposals. Each use still has two supporting answers. Now each call needs at most two thirds of the uses rounded up. Stop at pairs. Can I sometimes stop after two answers? Only if they settle the choice whatever the third could be and I can omit its production. If trying a correction consumes the material, even the shorter plan may be impossible. What could I establish before acting?

**Could I just fix it at the end?** Take the same request and everything the finisher can see. Would one available repair serve all the beginnings still possible? If so, compare its repeated cost with changing the source. If their needs conflict, preserve what would distinguish them or intervene earlier. In either place the practitioner must be able to find a suitable repair and carry it out in time. [Can the next repair still be made separately?](https://fpf.tools/C.37.MM:4.4)

#### C.39.RO:4.4 - Explain what the operation supports

For a deduction leave the inputs variable. Follow the branches, premises, exceptions and conditions for finishing. A bound may settle both the result and its optimality for a given criterion (§5.1).

For an empirical expectation give the observations and conditions for repetition. A physical change can invalidate the application of a sound calculation. Obtain further grounds by proof, modelling or observation where the receiving use needs them and the gain warrants the cost.

#### C.39.RO:4.5 - Examine a changed use

Use the grounds for the requested range. If a consequential doubt remains, choose an input that would distinguish the alternatives. Demonstrate where readers need it and conduct commissioned trials. Calculation under a physical model gives a setting, bound or prediction. For actual delivery obtain evidence from the run, such as a calibrated measurement.

Would the result serve? Repair the dependent step or restrict its use when a premise fails (§5.3). One failure may leave other attempts open. To exclude a family find what defeats **every** member. A worked case can reveal a defect. A general conclusion needs its argument or empirical grounds.

Can you keep the operation but change where you use it? The best setting for a whole run may disappoint. Try the same rule on parts. How will you divide the run and handle the joins? If the limiting assumption is compulsory, reconsider the action or the question. B.5.RR revises the affected reasoning and B.5.QD develops a new question.

##### C.39.RO:4.5.1 - How often must we change a setting?

For each position in a known finite sequence find the settings that work there and that you can actually use. Suppose the initial choice is free. At specified gaps you can switch freely, with no effect on later requirements or means of switching.

**Where must the setting stay fixed?** Join positions across every forbidden gap. For each resulting block, keep the settings that work throughout it. An empty intersection rules out the plan. Any choice from the intersection works at every position in the block. Thus replacing blocks by single positions preserves both feasibility and the number of switches.

For example, the allowed settings are {a}, {a, b}, {b}. Only the first gap permits a change. Keeping a as long as possible would leave no way to reach b. Joining the last two positions first gives a, b, b.

**Back to the sequence.** Keep extending a group by whole blocks while some setting works throughout. When the next block would leave none, choose a common setting for the group and start again at that block. Finish the last group the same way.

**Why the fewest changes?** From the first block of a group through the first block that would not fit, at least one switch is necessary. Successive stretches share no available gap. Each switch therefore meets a separate requirement. Other placements may work.

For example, any two of `{A,B}, {B,C}, {A,C}` share a setting. With the second gap available, use B, B, A. With only the first, use A, C, C. With neither, no setting works throughout. For timing offsets (§5.1) or search weights (C.40 §4.8.3), keep the tightest bounds and check for an available value between them, respecting any excluded endpoint.

#### C.39.RO:4.6 - Make the operation usable at the receiving point

To **apply**, give the meaning of the inputs, the conditions to check, how to obtain the output and what it settles. Include grounds for a sufficient bound or impossibility result. To **adapt**, show why it works, what the change affects and what can stay.

To credit **invention**, recover choices the practitioner made independently. What did a tool, colleague or example supply? Using a supplied operation shows application. Someone else can prove it works. If the author must justify the choices, obtain the author’s reasoning.

**Would even proof of the old result suffice?** Keep everything the next developer receives, including the grounds for any refusal. Vary the inputs.

* With each situation known, could the developer construct the result in time? Impossibility can settle feasibility. To deliver the result there, change the work.
* If each situation allows a construction, can the developer choose and execute one that works across the whole group? Then the missing details may be dispensable. Otherwise seek a timely observation. Reconsider the **whole** group left by each report (C.43:4.2). C.39:4.3.4.2 treats observations available in advance without changing the work. Where is the choice easier? Who has the means and authority?

**Should I ask for finished variants or learn how to make them?** Start with a choice the successful construction made for you. Change it and follow everything the retained requirements force you to change with it (B.5:4.2). Can you prove that the resulting operation keeps those requirements and that it can reach a suitable variant for every promised revision? If a supplier must finish the variants in advance, ask which revisions the *same* variant can serve.

For example, a test developer can switch each of several independent parts of a procedure between recording absolute test inputs and recording their offsets from a known limit. A writer and its matching reader count as one part if they must switch together (C.40:4.11.1). Suppose every combination works. The original records absolute inputs throughout. A later comparison will require two named parts to exercise different conventions, in either order. Only one pair will be requested. We know which pairs may be named. If the developer can still edit and qualify the procedure in time, switch one member of the named pair. Suppose instead the recipient can only select complete procedures approved in advance. We can have any combination approved now. How many extra procedures must we supply?

**Build the variants together.** Give each part a row in a table. Add one column per extra procedure, writing 1 where that procedure switches the part and 0 elsewhere. To serve a pair, find a column where its rows differ. Thus rows must differ on every pair that could be named. To invent the procedures, design the rows first.

* If any two of `k ≥ 2` parts might be named, write the numbers 0 through `k − 1` in binary, padding on the left with zeros to the width of the longest row. Read each column as a procedure. Exactly `⌈log₂ k⌉` extra procedures suffice and fewer cannot work. With `b` columns there are only `2ᵇ` distinct rows. The original separates no pair.
* For a restricted list, join two parts by an edge if they might be named together. Assign a colour to each part so neighbours have different colours (C.29.1:4.4). Encode the colours instead. The fewest colours `χ` give the exact minimum `⌈log₂ χ⌉` because the distinct rows of any successful table also serve as colours. A colouring you can find cheaply already gives a construction. To claim the minimum, rule out all shorter codes.

**What if only certain columns can be approved?** The lower bound still holds. Mark which requested pairs each permitted column separates. Can you cover every pair with that many columns? For four parts the two columns in §4.6 suffice if both can be approved together. If each procedure can switch only one part and any pair may be requested, you need three. Two parts left untouched could never be separated. Switching each of three in its own procedure suffices.

For an explicit catalogue, start with pairs still unseparated. Use a permitted column separating as many of these as possible and remove those pairs. Repeat while the approval conditions allow those columns together. If independent approvals let you use the whole catalogue, a remaining pair with no column is impossible to separate. Otherwise a failed choice may call for a different earlier column. A completed selection gives a usable upper bound. Stop if that settles the request.

**What changes if requests come together?** For four parts take rows `00, 01, 10, 11`. Only the second column separates the first part from the second. Only the first column separates it from the third. Neither procedure meets both requests. Switching the first part alone meets both. Return to which changes one procedure must make together before relying on the count. How much would it cost to prepare and approve those procedures? Would it pay to qualify the recipient to make the change instead?

