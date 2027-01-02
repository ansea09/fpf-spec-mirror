---
chunk_kind: "child"
pattern_id: "B.5.TU"
pattern_title: "Construct a Use of an Unfamiliar Theory"
section_id: "B.5.TU:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.TU/B.5.TU__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.5.TU — Construct a Use of an Unfamiliar Theory"
  - "B.5.TU:4 — Solution"
line_start: 56261
line_end: 56337
dependencies:
  - "A.15.9"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "B.5.RC"
  - "B.5.RR"
  - "C.29"
keywords:
---

### B.5.TU:4 - Solution

You can work back from a question to what you need from the theory, or follow a result in the theory to a possible use. Start where the connection is missing. Reuse what applies and reconsider a choice if its grounds change.

#### B.5.TU:4.1 - Choose an application worth constructing

**If the question is set,** say what someone needs to understand, explain, predict, obtain, rule out or change. For an application in practice, find the step in the job that would use the answer. From the task and any available account, follow what the step does back to the information or means it needs. If the use still matters and remains unclear, check what the recipient has to do next and what the answer could supply. Consult the recipient if possible. For a claim about actual use, look for evidence from the work. Which claim needs support? What must the next operation be able to use? Look in the theory for a rule with that conclusion or a construction that could supply what is missing. To compare unfamiliar terms, match who or what acts on what, under which conditions and with what effect (§4.3).

If you try a smaller case, say what operation or inference you could take back to the assignment. The question “Can these two operations use the same input?” can expose a missing composition rule. Permission to use a formal input twice still leaves open whether a particular implementation can supply both operations.

**If you have only the text,** you can start by asking a question within the theory. Look for a step the author takes and recover what it starts from.

- At a conclusion, look back at the premises the author used. Given those premises, can you establish that conclusion? Follow the argument or the reference behind it (B.5.RA §4). If the author offers a conjecture, you can ask what would follow if it held.
- At a definition of a class, take something the author puts in it, if available. Which features put it in that class? Check them against the definition.
- At an equation, look up the quantities and their allowed ranges. Hold some fixed and ask which values of the others, if any, fit. You can leave the given quantities as symbols.
- At a construction, compare what the author has just before and just after a step. Which rule allows the change? Trace each input to a given object or to an earlier step (B.5.RC §§4.2–4.3). Follow the rule and check the product against the properties the author claims for it.

**What can you try it on?** Start with the author's own objects or data. If the text gives only conditions, try to build an instance. Start with what a condition fixes. Substitute that choice wherever it occurs. If free to choose among a few values or parts, try one and test the remaining conditions together. If it fails, return to an untried choice (A.3.2.DE §4.1.1). Use the same object wherever it recurs. If no instance is available, ask what would follow for any object meeting the conditions. You can investigate this without assuming that such an object exists. Whether anything satisfies all the conditions can itself be your question. An existence proof may leave the construction open.

**Where might the result help?** If the author uses the product or conclusion later, read that passage. Which step would lose its input or its justification without it? If the author gives no use, compare what one rule supplies with what another requires. Try using the first to supply a missing premise or object for the second. Check the conditions for both together.

To look beyond the theory, follow the author's account of where the objects or assumptions came from, references to applications, or a description of work you know. Read a procedure for that work or follow an attempt. Where does someone need to establish a fact, build something or tell two cases apart? Try describing that step and the rule without their specialist names. Compare what they start with, what they do to it and what they must obtain. Propose a correspondence and test it (§§4.2–4.5). If you have no account of such work, look for one in the sources the author cites or ask someone in the field to show you the work (F.1). You can also pursue a question within the theory. The latter still leaves an assignment to find a practical use open.

**How could you get a new question?** Try changing one restriction. You might have fewer inputs (§5.1) or be free to vary something the author holds fixed. Can the revised conditions hold together? Does the conclusion still follow? Treat any extension you propose as a conjecture until you can justify it. Find the steps that used the old restriction. Try to justify them under the new conditions or find a case that meets those conditions and defeats the claim. For an empirical explanation, seek an observation on which it and a rival would disagree (B.5.2 §4).

**How much must you learn?** For a worked application, check what the author has already chosen and which choices belong to you. To use a supported formula, its meaning, inputs and conditions may suffice. To change it, you may need the construction and argument behind it. Before choosing what else to study, explain which step you still need to learn or obtain from someone else and why.

When a step is obscure, look up the terms in the source and read the step again. If the text merely names an idea, seek an introductory account or ask a practitioner to show one use. Ask what they started with, what they did and how they knew it worked. If those grounds are still missing, say where the argument stops and which conclusions depend on the missing step.

#### B.5.TU:4.2 - Recover what the theory lets you work with

For this application, identify the objects, relations, given information, permitted constructions and inferential rules. Read a definition with an operation that uses it. If none is given, try applying the defining conditions to a proposed instance, or work out what the conditions imply together (§4.1). Ask what can be supplied as an input, what can be produced, and which property or conclusion the rule establishes.

Follow the needed result backward to its prerequisites. Keep shared prerequisites and jointly required inputs visible. When a description names a construction without showing how to perform it, B.5.RC recovers its producing operations. When an inference remains unclear, B.5.RA recovers the reason and transitions needed by the receiving use.

Make an unfamiliar expression operative at the point of difficulty. Determine the arguments of a function, the objects related by a diagram, or the conditions under which a rule applies. A.6.3.RT helps construct a usable expression under the available notation.

#### B.5.TU:4.3 - Construct the application

Read each premise with the rule that uses it. Which objects does it relate and how? For an ordering, what comes before what, and in which respect? For an operation, what does it act on, what does it use and what does it produce? Put the same questions to the account of the proposed application. Try matching by these roles (B.5.4 §4). Check the required relations on the proposed objects. For a practical use, look for a case the rule allows but the job forbids or a way of doing the job that the rule excludes. Keep observations and design choices distinct from assumptions of the model and objects constructed within the theory.

For a practical application, work back from what the recipient must do. Which proposals are eligible? Which interactions, permissions and limits determine that? For physical use, identify which system, quantity or interaction the theoretical object represents. C.29 helps establish the correspondence.

Follow the operations forward. For every input find what supplies it, when and in what form. Where two operations draw on one input, follow what remains after the first use and what both would require together. A rule for combining operations can require separately supplied inputs. If both operations must be performed, obtaining their answers another way still leaves that work due (§5.1).

**Does the theory rule out the result or just this construction?** Find what the missing operation would change. If the starting materials have a property that each allowed construction rule preserves, every finite construction from them has it. To exclude a result by this argument, show why every acceptable realization would lack that property. Include all permitted ways to combine the materials.

If only the answers matter, work back from all their uses. Can an early operation consume the scarce input once and leave a reusable result? For exact answers from that result alone, hold it fixed and vary the input. Every requested answer must stay fixed. When this holds and the lookup can be implemented, assign the common answers to each attainable result ([B.5.RR §4.3](https://fpf.tools/B.5.RR:4.3)). Establish separately how to produce that result from the available input.

A.15.9 helps obtain a missing contribution. To invent an operation that can break a proved restriction, start from what keeps the property unchanged ([C.39.INV §4.4.1](https://fpf.tools/C.39.INV:4.4.1)).

#### B.5.TU:4.4 - Obtain and inspect a consequence

Derive the consequence under the theory’s conditions or use an established result whose conditions hold here. If the derivation itself is due, give the argument. For a claim about every permitted variation, one way to cover the range is to leave the variation arbitrary and show how its contribution enters the result. A favourable comparison along one chosen direction can leave a better alternative elsewhere.

When computation is involved, interpret its inputs, operations and output. C.29.2 supplies a missing computational formulation; C.29.3 supplies the connection to the system performing it. A successful execution can help locate expression or implementation errors. The argument for what the computation establishes remains tied to the chosen formulation.

When a calculation might have been implemented incorrectly, derive a consequence independently from a preserved quantity, a limit or the units. Use it where a disagreement would expose the suspected error. Agreement has only the reach of the comparison.

#### B.5.TU:4.5 - Apply the answer to the question

Read the answer back in the terms of the intended use. For a construction, establish that the required inputs and operations are available. For a physical prediction, determine under which operating conditions the model applies.

For a maximum, a valid upper bound over a wider range still holds for all eligible choices. If the allowed values are discrete, tighten the bound to the greatest allowed value at or below it when one exists. A feasible choice reaching the bound proves optimality. A target above it is excluded even if the calculation produced no usable choice (§5.3).

Examine the correspondence where it matters to the required answer or action. For a solution the theory permits, trace on paper how you would carry it out. Compare what each step would use and produce with what the job allows and the recipient could use. For a bound or an impossibility claim, check that the model covers every case to which you apply the conclusion. Could the formulation merge cases that need different answers or admit no single workable action across the group? If so, restore the distinction, change the formulation, or keep a weaker answer that remains useful.

For a new physical reliance, address the model assumptions whose failure could change that use. Reuse adequate knowledge and observations. Choose further checking or acquisition under C.11.DUA when their benefit and burden are the live decision; an unresolved stronger claim need not displace a sufficient conditional answer.

#### B.5.TU:4.6 - Return the result and choose the continuation

Return the interpreted answer with its conditions. Preserve the reasoning if someone will need to reconstruct or change the application. In open inquiry, a new question can be worth pursuing before you know its practical use. If you were given a question, say what you have established for it and what remains open. Agree on any change of assignment with whoever can authorize it. Stop once the answer and its grounds suffice for your inquiry and you have supplied any work you owe. B.5.RR follows a changed premise and B.5 coordinates a changed inquiry.

If the implication itself answers the question, keep it with its hypotheses. If the job also requires the effect, take a condition on which the argument relies. [Can you establish it here, arrange for it to hold or devise a way that needs less?](https://fpf.tools/C.39.PTW:4.3) Return the resulting operation or the limit on its use. The proof can still stand when its proposed application fails.

To credit someone with an adaptation, find where the new operation entered the construction. What did the tool already supply? Who selected the change and who used it? Judge independent capability from what that participant did under the relevant conditions.

