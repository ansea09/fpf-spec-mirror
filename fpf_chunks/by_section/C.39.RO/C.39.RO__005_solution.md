---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__005_solution.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:4 — Solution"
line_start: 91516
line_end: 91609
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

Recover the working construction, choose the intended variation, expose an operation under retained conditions, and establish what it returns over the intended range of use.

**Recover the case → choose what may vary → construct the operation → justify its result → resolve any consequential change of use → retain, narrow or develop it.**

#### C.39.RO:4.1 - Recover the useful construction

Follow how the existing case obtained its result. Identify the material or values used, the operations performed, their dependencies and the reason the result answered the question.

Select a receiving use that needs more than the original answer. It may need the same transformation on another input, an intermediate result for another operation, or a way to adjust the construction. If the original result suffices, use it and stop.

A trace can reveal that the apparent reusable step depended on an unreported contribution. Recover that contribution through B.5.RC or the relevant subject Method before building on it.

#### C.39.RO:4.2 - Separate case values from application conditions

Choose which parts should vary in the receiving use. Give each variable part a meaning, such as a finite set of offsets in milliseconds, a collection of activities or a requested volume. Retain the relations among them.

Identify the conditions that stay in force: a common time reference, symmetric pairwise conflicts, an allowed constant correction, or a physical rate over the relevant interval. A case value becomes a parameter only when the proposed operation explains how it uses different admissible values.

Examine a boundary of the proposed input. A procedure that takes a minimum and maximum needs a nonempty set. A partition procedure needs the conflict relation that it handles. State a useful failure result when an input can be understood but the requested outcome is impossible.

#### C.39.RO:4.3 - Construct the reusable operation

Replace case-specific choices with operations on the selected inputs. Preserve their order and dependencies wherever changing them would change the result.

Three common constructions can help:

- **Parameterize a choice.** Replace “subtract 42.5 milliseconds” with “subtract the midpoint of the smallest and largest observed offsets.”
- **Compose available operations.** Convert the receiving data into a form an existing operation accepts, perform that operation, and interpret its result for the receiving use. Check the intermediate meaning at each connection.
- **Replace a constituent operation.** When the intended variation invalidates one step, find a substitute that supplies the result its successor needs. Retain the other steps whose conditions hold.

Use the subject practice to construct a missing constituent. C.39 helps find such a way; B.5.TU helps make an available theory operative. If the desired result is unsupported, name the unresolved step and the smaller result already obtainable.

#### C.39.RO:4.4 - Explain what the operation supports

Recover the reason for the output over the proposed input range.

For a deductive construction, follow the argument with the case values left variable. State the premises used and inspect the branches, exceptional inputs and termination conditions that matter. A short bound can establish both an operation's result and its optimality for a stated criterion, as in :5.1.

For an operation proposed from observations, identify the observed support and the conditions under which repeatability is expected. Use an available subject model when it supplies that connection. A changed physical setting may leave the mathematical operation intact while invalidating its application to the setup.

Keep the conclusion at that supported scope. Choose further proof, model development or observation when the receiving use needs it and the obtainable contribution warrants its cost.

#### C.39.RO:4.5 - Examine a changed use

Use the argument for the commissioned range. Where its assumptions leave a consequential alternative open, choose a changed input that distinguishes it and interpret what the operation returns. Work through an additional use when the recipient needs the demonstration or has commissioned a trial. With stipulated physical conditions, a calculation can give a required setting, a bound or a prediction. To report what an apparatus actually delivered, use evidence from that run, such as a calibrated measurement of the delivery.

Compare the result with what the recipient needs. If a premise no longer holds, repair the operation that depends on it or limit where you use it (§5.3). A single failed attempt can leave the rest of the family open.

If the operation rules out a whole family of answers, which assumption did every member share? Could you keep the part of the construction that works and change where you use it? For instance, a rule that gives one answer for a whole run may still give the best answer within each part. You now need an operation for deciding where to divide the run. Check what happens at the joins. If the assumption is compulsory, use the impossibility result to reconsider the proposed action or the question.

A worked changed case can expose a defect in the proposed operation. The scope of a general conclusion comes from its argument or empirical basis. B.5.RR supplies local revision of that reasoning; B.5.QD develops a new question when the result calls for one.

##### C.39.RO:4.5.1 - How often must we change a setting?

For each position in a known finite sequence find the settings that work there and that you can actually use. Suppose the initial choice is free. At specified gaps you can switch freely, with no effect on later requirements or means of switching.

**Where must the setting stay fixed?** Join positions across every forbidden gap. For each resulting block, keep the settings that work throughout it. An empty intersection rules out the plan. Any choice from the intersection works at every position in the block. Thus replacing blocks by single positions preserves both feasibility and the number of switches.

For example, the allowed settings are {a}, {a, b}, {b}. Only the first gap permits a change. Keeping a as long as possible would leave no way to reach b. Joining the last two positions first gives a, b, b.

**Back to the sequence.** Keep extending a group by whole blocks while some setting works throughout. When the next block would leave none, choose a common setting for the group and start again at that block. Finish the last group the same way.

**Why the fewest changes?** From the first block of a group through the first block that would not fit, at least one switch is necessary. Successive stretches share no available gap. Each switch therefore meets a separate requirement. Other placements may work.

For example, any two of `{A,B}, {B,C}, {A,C}` share a setting. With the second gap available, use B, B, A. With only the first, use A, C, C. With neither, no setting works throughout. For timing offsets (§5.1) or search weights (C.40 §4.8.3), keep the tightest bounds and check for an available value between them, respecting any excluded endpoint.

#### C.39.RO:4.6 - Make the operation usable at the receiving point

What will the next practitioner do with the operation? To apply it, the practitioner needs to know what the inputs mean, which conditions to check, how to obtain the output and what decision the output supports. Sometimes a justified bound or an impossibility result already settles that decision. Give the practitioner the grounds and the conditions under which they hold.

To adapt the operation, the practitioner also needs to know why it works, which assumptions the new use affects and which parts can still be used. To establish who constructed it, identify which choices the practitioner made and which an example, tool or colleague supplied. Seeing a practitioner apply a supplied operation establishes that performance. Evidence of the practitioner independently making the construction choices can establish authorship. Another practitioner's proof can establish that the operation works over the required range. If the commission also asks the author to justify those choices, obtain the author's reasoning.

**Would even a proof of the old result be enough?** Fix the next developer’s task. Vary the inputs while preserving everything the developer will receive, including the reason for the earlier refusal. What could the developer still guarantee?

* Take each possible case as if fully known. Could the developer construct the required result with the available means in time? A proof of impossibility can settle a feasibility question. To obtain the result itself in that case, something in the work must change.
* If each case allows a construction, can the developer choose and carry out one that works across the whole group? If so, the missing detail may be dispensable. Otherwise, look for observations that separate the cases in time to choose. Repeat the test on the entire group left open by each possible report (C.43:4.2). C.39:4.3.4.2 shows how to choose observations when each can be made in advance without changing the work. Where would it be easier to make the choice, and who there has the means and authority to act?

**Should I ask for finished variants or learn how to make them?** Start with a choice the successful construction made for you. Change it and follow everything the retained requirements force you to change with it (B.5:4.2). Can you prove that the resulting operation keeps those requirements and that it can reach a suitable variant for every promised revision? If a supplier must finish the variants in advance, ask which revisions the *same* variant can serve.

For example, a test developer can switch each of several independent parts of a procedure between recording absolute test inputs and recording their offsets from a known limit. A writer and its matching reader count as one part if they must switch together (C.40:4.11.1). Suppose every combination works. The original records absolute inputs throughout. A later comparison will require two named parts to exercise different conventions, in either order. Only one pair will be requested. We know which pairs may be named. If the developer can still edit and qualify the procedure in time, switch one member of the named pair. Suppose instead the recipient can only select complete procedures approved in advance. We can have any combination approved now. How many extra procedures must we supply?

**Build the variants together.** Give each part a row in a table. Add one column per extra procedure, writing 1 where that procedure switches the part and 0 elsewhere. To serve a pair, find a column where its rows differ. Thus rows must differ on every pair that could be named. To invent the procedures, design the rows first.

* If any two of `k ≥ 2` parts might be named, write the numbers 0 through `k − 1` in binary, padding on the left with zeros to the width of the longest row. Read each column as a procedure. Exactly `⌈log₂ k⌉` extra procedures suffice and fewer cannot work. With `b` columns there are only `2ᵇ` distinct rows. The original separates no pair.
* For a restricted list, join two parts by an edge if they might be named together. Assign a colour to each part so neighbours have different colours (C.29.1:4.4). Encode the colours instead. The fewest colours `χ` give the exact minimum `⌈log₂ χ⌉` because the distinct rows of any successful table also serve as colours. A colouring you can find cheaply already gives a construction. To claim the minimum, rule out all shorter codes.

**What if only certain columns can be approved?** The lower bound still holds. Mark which requested pairs each permitted column separates. Can you cover every pair with that many columns? For four parts the two columns in §4.6 suffice if both can be approved together. If each procedure can switch only one part and any pair may be requested, you need three. Two parts left untouched could never be separated. Switching each of three in its own procedure suffices.

For an explicit catalogue, start with pairs still unseparated. Use a permitted column separating as many of these as possible and remove those pairs. Repeat while the approval conditions allow those columns together. If independent approvals let you use the whole catalogue, a remaining pair with no column is impossible to separate. Otherwise a failed choice may call for a different earlier column. A completed selection gives a usable upper bound. Stop if that settles the request.

**What changes if requests come together?** For four parts take rows `00, 01, 10, 11`. Only the second column separates the first part from the second. Only the first column separates it from the third. Neither procedure meets both requests. Switching the first part alone meets both. Return to which changes one procedure must make together before relying on the count. How much would it cost to prepare and approve those procedures? Would it pay to qualify the recipient to make the change instead?

