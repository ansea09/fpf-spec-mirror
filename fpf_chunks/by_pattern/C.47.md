---
chunk_kind: "parent"
pattern_id: "C.47"
pattern_title: "Explain a Mathematical Method in Natural Language"
section_id: null
section_title: null
source_path: "FPF-Spec.md"
output_path: "by_pattern/C.47.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.47 — Explain a Mathematical Method in Natural Language"
line_start: 113613
line_end: 113725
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

**Use this when** explaining a mathematical method in natural language or recovering the mathematical reasoning behind an instruction.

**Compare the practitioner’s reasoning with the mathematics, from the original question through to use.** What does one take for granted that the other must discover, choose or produce? Explain how to do that work. Read the mathematics back out of your words. What do they now allow?

For readers who already know the method, the result and its grounds may suffice.

### C.47:2 - Problem

An instruction to “choose a result that meets the specification” can leave the reader with the entire search. A procedure can settle a choice the reader was to make.

### C.47:3 - Forces

Professional terms help readers recognise their work. Symbols keep dependencies in view. A familiar procedure can save the effort of learning a new paradigm. That paradigm may help the reader invent procedures for new tasks.

### C.47:4 - Solution

#### C.47:4.1 - Find what the mathematics lets the reader do

What was the practitioner trying to do before choosing a model? Where did they get stuck? In their terms complete “Given …, I can now …, because …”. Follow the result to its first use. Vary what the job leaves open. Which differences must the model preserve? If two ways of working give the same result but only one is permitted, checking the result alone cannot settle compliance.

Work back from each conclusion to its grounds. Name each quantity in the field’s terms, explain what it means and, where needed, how to obtain it. For a predicate, what can fill each place, what relation does it assert and how do practitioners establish it? Put those names and verbs back into the reasoning where the formula is used. Read it through to the conclusion. Could the same calculation now concern the report of an event when you needed the event itself? Identify what connects the two and when the conclusion carries over. In mathematics the objects of the argument may themselves be the subject.

Structural resemblance suggests a reading. Try a broader and a narrower one. Check each against definitions, how the evidence arose and what it will be used for. Where several fit, say what follows on all of them and what turns on the difference.

#### C.47:4.2 - Separate three changes a rewrite can hide

* **Model and level of abstraction.** For the same question, what can each model rule out? To use a mathematical result (L4) across disciplines (L3), identify the relation in the work that warrants the inference and what it lets practitioners do. Show how each discipline establishes it (L2). A local rule (L1) may settle a choice. An account of one occasion (L0) can tell us what someone chose. A formula fits any of [these levels](https://fpf.tools/B.5.MR:4.3). Models may refine different aspects at each.
* **Language and degree of formalization.** Which meanings and operations do the language rules settle? Which depend on professional conventions? Pseudocode can fix the order while leaving a verb unexplained. Ordinary words can express a proof.
* **Paradigm of thinking.** Keep model and notation where possible. Change how you pose the problem, devise a solution or justify stopping. In logic, derive what follows from the relations a solution must satisfy. In procedural thinking, build a sequence from what the performer can do. In functional thinking, look for transformations you can compose.

**Can we change just one?** Express the old model in the new language and try the old reasoning. What new information or choice did the wording require? Before offering independent choices, [show how to substitute each option in any working combination](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1). Where changes must go together, judge what they achieve together.

#### C.47:4.3 - Restore the work hidden in a verb

Follow a verb such as “take” to the first step that needs its result. Keep the “if” for an assumption. For a fact, give the observation, record or calculation. For a property to preserve, find who relies on it and how the change could disrupt that use. For each quantifier, name the range. Is there anything to choose from? On a second substitution, what must stay the same? Where could a different value satisfy the formula?

**When can someone act?** Quantifier order alone gives no timetable. A single answer can work throughout even if chosen late. A procedure fixed early can give different answers as information arrives. From the work, establish who may decide, when the action must take effect and [what they can learn in time](https://fpf.tools/C.32.LCA:4.7).

**From a condition to a procedure.** Did the author give us a test, establish existence or show how to produce a solution? Look for a construction in the proof. Trace it from what the reader already has. Where the argument reduces the answer to “yes”, go back to where you could still try a proposal.

* **Check a proposal.** For a step with a definite output, substitute the output into the requirement. Show how to check the resulting condition on the inputs.
* **Find a proposal.** For a reversible calculation, work back to a suitable input. With a complete finite list and a test that decides each entry, scan the list. To [invent a candidate](https://fpf.tools/C.39:4.3), [find work that produces the effect](https://fpf.tools/C.39.PAR:4.2), even incidentally. Try it with what you have. What would make up the shortfall? Check the whole proposal again.
* **Choose in stages.** For a finite sequence of design decisions, [work back from the last choice](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1). Which earlier decisions allow a continuation that meets all requirements together? Keep a way to obtain it. When completion is possible and you can recover a suitable choice at each stage, choose in forward order. If you can only rule some choices out, [allow for backtracking](https://fpf.tools/A.3.2.DE:4.1.1). Explain what warrants stopping.
* **Guarantee a result.** Which situations fit the evidence available to the performer? If none fit, revisit the premises. Otherwise rule out moves that fail in even one remaining situation. Show how to choose and act in time. Regroup by what each chooser can then tell. Check the decisions together through every allowed outcome. To leave another person a choice, work back from each promised option and find one preparation that keeps them all open.

**From a procedure to a rule.** A sound procedure may leave permitted alternatives unused. Try replacing a step. What must a substitute still supply? Use the original purpose to find what your proposed rule would wrongly admit or exclude. Even if you know all permitted answers to each input, could a procedure give one of those answers every time yet violate a requirement on how they are combined or produced? Recover that requirement where the designer chooses the procedure.

**For a synthesis across schools**, take a step from premises to conclusion in each school’s own terms. Try the inference with another school’s premises. What relation warrants it in both? Show how each practice establishes it. Where it fails, seek a missing relation or keep the arguments separate. For results needed together, hold each fixed and vary what connects them. Restore any link that changes the joint conclusion.

#### C.47:4.4 - Decide what to say, show or teach

Start with familiar operations. Tell colleagues in their terms what to look for, how to proceed and why it works. Where words obscure a dependency, put the formula beside the words and read it in professional terms. Show a difficult correspondence and explain what still holds when circumstances change. Leave the intended discovery to the learner.

Set the illustration aside. Try other readings of a verb, a repeated name or the range of “each”. For every reading the text and professional conventions allow, derive what readers can do with their preparation, time and help. Exclude the skill you intend to teach. Change a premise. Follow it through later chapters, dropping whatever the text allowed readers to discard. Where the reasoning fails, find the last chance to retain the information or choice. Could another route work? One unwarranted move defeats a promise that **any** permitted move will be sound.

Among explanations that preserve timely action and the reader’s choices, compare the cost of learning and retaining a new way of thinking with savings from the first use onwards. Count uses where the preparation remains available. Teach the paradigm when it pays or when readers need it to invent variations.

### C.47:5 - Archetypal Grounding

A designer writes “For every load, choose a suitable setting.” Here `P(l,s)` means “at speed `s` the machine can finish a batch of size `l` within one shift.” The capacity chart has one row per possible batch size, listing all speeds that work. The chart and each list are finite and nonempty.

`∀l ∃s P(l,s)` says that each size has a suitable speed. The speeds can differ. When the operator knows the size and can set the speed for that batch, write “Read the batch size on the order. Choose a speed from its row.”

If one speed must work for every size, the designer needs `∃s ∀l P(l,s)`. Write “Start with the first row. Cross out any speed missing from another row.” Each survivor works throughout. Every speed excluded fails for some size. If none remain, no single speed will do. Give the operator all the survivors if the choice is theirs. The need to set the speed before the order arrives would come from the production schedule.

The order may give a range before the exact size is known. Use everything the operator can establish by the time the speed must be set. Apply the same test to just the rows for sizes still possible.

The same issue arises in “There is an explanation for every school’s result.” A book can give a different argument in each chapter. For a [common inference](https://fpf.tools/C.39.SMS:4.3.2), show which reasoning stays the same as you substitute each school’s premises.

### C.47:6 - Bias-Annotation

Experts can supply a missing inference from memory. Derive it with the reader’s preparation and access. For actual understanding by a person or AI agent, examine their work.

### C.47:7 - Conformance Checklist

* Can the reader tell what each mathematical relation concerns and how to establish it?
* Can they start, justify the result and still make the choices entrusted to them?
* Where could the wording license more than the source warrants? What in the job or the model justifies the order of work?

### C.47:8 - Common Anti-Patterns and How to Avoid Them

**Solving the problem inside the passage.** Follow the mathematics to the difficult step. Then write the explanation a colleague would use at that point.

**Printing the reviewer’s verdict.** If “this does not prove …” leaves the work open, say what the reader can decide and where to look next. If readers need to learn how to start a proof, show a first move. If finding it is the exercise, leave that move to them. [Read the final passage in their role](https://fpf.tools/F.19:4.3).

### C.47:9 - Consequences

If the model lost a distinction the reader needs, go back to the work. Where the available evidence leaves the matter open, say what the reader can still decide.

### C.47:10 - Architectural Rationale

The same relation can serve as a test for a proposed answer or as a starting point for a construction. Showing how the practitioner could construct the answer exposes what the change of paradigm asks the writer to develop. Checking the reasoning with another premise can reveal a loss even when every answer shown still agrees.

### C.47:11 - SoTA-Echoing

**When does a change of wording leave work unexplained?** [Duval](https://doi.org/10.1007/s10649-006-0400-z) distinguishes working within a register of representation from converting between registers. [Morante-Rodríguez and colleagues](https://doi.org/10.1007/s10649-026-10549-7) discuss how a learner might make a conversion by following instructions. In §4.1 we start from what the reader can count on. In §4.4 we check what they can still work out without the demonstration. Matching terms may suffice for a familiar operation.

[Vroom](https://doi.org/10.1016/j.jmathb.2022.100992) relates students’ readings of quantified statements to their grammar. In §4.3 we ask whether a choice can change on a second substitution. [Tanswell and Inglis](https://mjinglis.github.io/files/LanguageOfProofs.pdf) document imperatives in proofs. We ask what the verb assigns in the proof and what the practitioner would have to do. Omit the extra explanation when shared conventions settle both.

### C.47:12 - Relations

[Choosing a mathematical model](https://fpf.tools/C.29:4.2b) · [Changing the paradigm of reasoning](https://fpf.tools/C.39.PAR:4.1) · [Deriving a procedure from an argument](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1) · [Deriving the preparation an explanation assumes](https://fpf.tools/A.6.3.RT.OE.LR:4.5.1)

### C.47:End

