---
chunk_kind: "parent"
pattern_id: "C.47"
pattern_title: "Explain a Mathematical Method in Natural Language"
section_id: null
section_title: null
source_path: "FPF-Spec.md"
output_path: "by_pattern/C.47.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.47 — Explain a Mathematical Method in Natural Language"
line_start: 113016
line_end: 113125
dependencies:
  - "A.6.3.RT.OE.LR"
  - "C.29"
  - "C.39.PAR"
keywords:
---

## C.47 - Explain a Mathematical Method in Natural Language

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative

### C.47:1 - Problem frame

**Use this when** explaining a mathematical method in ordinary language or recovering the mathematics behind an instruction.

**Put the mathematical step beside the step the reader needs to take.** Where the mathematician can assume something, the practitioner may have to find it out, choose it or make it happen. Explain how to do that part of the work. Read your words back into the mathematics to see what they allow.

For readers who know the method, the result and its grounds may suffice.

### C.47:2 - Problem

“Choose a change that preserves the required property.” Even an engineer who knows the mathematics may have to guess what must keep working, who relies on it and how to find a suitable change.

### C.47:3 - Forces

Professional terms help readers recognise their work. Symbols keep dependencies in view across a long argument. A short procedure can save a difficult inference or make the very choice the reader needs to learn.

### C.47:4 - Solution

#### C.47:4.1 - Find what the mathematics lets the reader do

Start before the reader knows the answer. Complete “Given …, I can now …, because …” in their terms. Name what they can count on, the operation to teach and its grounds.

**From the work to the model.** Follow a result to the first comparison, prediction or change that uses it. Vary what the job leaves open. Express what depends on it. “Exceeds” gives a yes or no. If the next step uses the amount of the excess, keep the measurements or their difference.

**From the model to the work.** Restore the professional names. Trace each quantity to its definition and, where needed, how to obtain it. For a predicate, name what can go in each place, what it asserts about those things and what makes it true. Faced with “check the conditions”, find the first conclusion that uses the check and work back to the facts it needs.

Structural resemblance suggests a reading. Test it against definitions, how the data were produced and the use of the answer. Try a broader and a narrower reading. Where several fit, say what follows on all of them and what turns on the difference.

#### C.47:4.2 - Separate three changes a rewrite can hide

* **Model and level of abstraction.** For the same question, what can each model rule out? To use a mathematical result (L4) across disciplines (L3), explain what relation in the work warrants the inference and what it lets practitioners do. Show how a discipline establishes that relation (L2). A local rule (L1) may settle a choice. An account of one occasion (L0) may tell us what someone chose. A formula fits any of [these levels](https://fpf.tools/B.5.MR:4.3). Models may refine different aspects at each.
* **Language and degree of formalization.** For one model, identify the conventions needed to interpret each expression. Pseudocode can fix the order while leaving a verb unexplained. Ordinary words can express a proof.
* **Paradigm of thinking.** With the same notation, try another way to pose the problem, generate proposals or justify stopping. Logic can specify which answers qualify. A search procedure must generate candidates. Thinking in functions can help you combine transformations. Explain any change of model the new way of reasoning requires.

#### C.47:4.3 - Restore the work hidden in a verb

Follow “take” to its first use. For an assumption, keep the “if”. For a fact to establish, give the observation, record or calculation that settles it. For a property to preserve, trace who relies on it and what would fail without it.

For each quantifier, name the range. Try a second substitution. Say which choices stay fixed and which can change. For “choose”, **return to the last step where you can still try a proposal** before the argument reduces the answer to “yes”.

* **Check a proposal.** For a step that finishes with a definite output, substitute that output into the requirement. Explain how to check the resulting condition on the inputs.
* **Find one answer.** Try reading the test backwards. Undo a reversible calculation to find what input would work. With a complete finite list and a test that settles each entry, scan the list. To invent a proposal, look for [an operation that produces a needed effect](https://fpf.tools/C.39:4.3), even as a by-product. Try it with available inputs. Use a shortfall to locate what to change. Check the whole proposal again. Say what the search has ruled out when you stop.
* **Guarantee the result.** For one decision, drop any move that fails in a situation the chooser cannot yet rule out. Show how to identify and use a remaining move in time. For successive decisions, regroup by what each person can then tell. [Check the choices together](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1) through every possible outcome. To leave the choice to someone else, work back from each promised option to what must be ready. Show how one preparation keeps them all open.

To express a procedure as a rule, try replacing a step. Name what its replacement must still supply. Look for a substitute your rule would admit that defeats the purpose. Restore the missing requirement.

**For a synthesis across schools**, start from the work each school teaches in its own terms. Trace a step from premises to conclusion. Try the inference with another school’s premises. Where it fails, look for a missing relation or keep the arguments separate. For results needed together, hold each fixed and vary what connects them. Explain any dependence that changes the joint conclusion.

#### C.47:4.4 - Decide what to say, show or teach

Try a familiar operation first. Tell a colleague what to look for, how to proceed and why it works. Where words hide a dependency, put the formula beside them and read it in professional terms. Demonstrate a difficult correspondence. Say what still holds when the example changes.

Set the example aside. Try another reading of a verb, a repeated name or the range of “each”. On every reading the text and professional conventions allow, [work back from the next step to what the reader needs](https://fpf.tools/A.6.3.RT.OE.LR:4.5.1). Derive it using only their available help and skills. Exclude the skill you promised to teach. After a shortcut use only what remains available, even in a later chapter. Look for another route around a missing step. Check what the new wording permits. If readers must be able to follow any instruction safely, one unwarranted move defeats that assurance.

Among explanations that preserve timely action and the reader’s choices, compare costs. Count each reader’s savings from the first use onwards against the cost of learning and retaining the new way of thinking. Teach the paradigm when that pays or the reader needs it to devise variations.

### C.47:5 - Archetypal Grounding

A designer writes “For every load, choose a suitable setting.” Here `P(l,s)` means “at speed `s` the machine can finish a batch of size `l` within one shift.” The capacity chart has one row per possible batch size, listing all speeds that work. The chart and each list are finite and nonempty.

`∀l ∃s P(l,s)` allows a different speed for each size. When the operator knows the size and can set the speed for that batch, write “Read the batch size on the order. Choose a speed from its row.”

If one speed must work for every size, the designer needs `∃s ∀l P(l,s)`. Write “Start with the first row. Cross out any speed missing from another row.” Each survivor works throughout. Every speed excluded fails for some size. If none remain, no single speed will do. Give the operator all the survivors if the choice is theirs.

The order may give a range before the exact size is known. Use everything the operator can establish by the time the speed must be set. Apply the same test to just the rows for sizes still possible.

The same issue arises in “There is an explanation for every school’s result.” A book can give a different argument in each chapter. For a [common inference](https://fpf.tools/C.39.SMS:4.3.2), show which reasoning stays the same as you substitute each school’s premises.

### C.47:6 - Bias-Annotation

Experts can supply a missing inference from memory. Derive it with the reader’s preparation and access. For actual understanding by a person or AI agent, examine their work.

### C.47:7 - Conformance Checklist

* Can the reader tell what each mathematical relation concerns and how to establish it?
* Can they start, justify the result and still make the choices entrusted to them?
* Where could the wording license more than the source warrants?

### C.47:8 - Common Anti-Patterns and How to Avoid Them

**Solving the problem inside the passage.** Follow the mathematics to the difficult step. Then write the explanation a colleague would use at that point.

**Printing the reviewer’s verdict.** If “this does not prove …” leaves the work open, say what the reader can decide and where to look next. If readers need to learn how to start a proof, show a first move. If finding it is the exercise, leave that move to them. [Read the final passage in their role](https://fpf.tools/F.19:4.3).

### C.47:9 - Consequences

If the model lost a distinction the reader needs, go back to the work. Where the available evidence leaves the matter open, say what the reader can still decide.

### C.47:10 - Architectural Rationale

Comparing operations exposes what a glossary misses, even when all the displayed answers agree.

### C.47:11 - SoTA-Echoing

**When does a change of wording leave work unexplained?** [Duval](https://doi.org/10.1007/s10649-006-0400-z) distinguishes working within a register of representation from converting between registers. [Morante-Rodríguez and colleagues](https://doi.org/10.1007/s10649-026-10549-7) discuss how a learner might make a conversion by following instructions. In §4.1 we start from what the reader can count on. In §4.4 we check what they can still work out without the demonstration. Matching terms may suffice for a familiar operation.

[Vroom](https://doi.org/10.1016/j.jmathb.2022.100992) relates students’ readings of quantified statements to their grammar. In §4.3 we ask whether a choice can change on a second substitution. [Tanswell and Inglis](https://mjinglis.github.io/files/LanguageOfProofs.pdf) document imperatives in proofs. We ask what the verb assigns in the proof and what the practitioner would have to do. Omit the extra explanation when shared conventions settle both.

### C.47:12 - Relations

[Choosing a mathematical model](https://fpf.tools/C.29:4.2b) · [Changing the paradigm of reasoning](https://fpf.tools/C.39.PAR:4.1) · [Deriving a procedure from an argument](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1) · [Deriving the preparation an explanation assumes](https://fpf.tools/A.6.3.RT.OE.LR:4.5.1)

### C.47:End

