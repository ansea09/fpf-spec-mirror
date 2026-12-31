---
chunk_kind: "child"
pattern_id: "C.2.3"
pattern_title: "Formality of an Episteme"
section_id: "C.2.3:4"
section_title: "Solution - Assess the required properties of expression"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.3/C.2.3__005_solution-assess-the-required-properties-of-expression.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.2.3 — Formality of an Episteme"
  - "C.2.3:4 — Solution - Assess the required properties of expression"
line_start: 60561
line_end: 60638
dependencies:
  - "A.16"
  - "A.18"
  - "A.19"
  - "B.3"
  - "C.19.2"
  - "C.2"
  - "C.2.2"
  - "C.2.4"
  - "C.2.7"
  - "C.2.LS"
  - "C.39"
  - "F.9"
keywords:
  - "Formality assessment"
  - "expression properties"
  - "language-state separation"
  - "local ordinal scale"
  - "partial order"
  - "proof"
  - "specification"
---

### C.2.3:4 - Solution - Assess the required properties of expression

**Start with what the recipient must be able to do.** Locate the first point at which you have to supply a convention, choose an interpretation, devise an operation or fill in a step of reasoning. Look for the rule you used in the expression and the conventions its readers can rely on. To tell whether it matters, try another reading or operation that would fit without that rule. Follow both through to what the recipient could conclude, do or justify. If the commission specifies a form of proof or computation, check for that form even when another would give the same answer.

This gives you properties of expression to examine. Check the rest of the work in the same way, including how the parts fit together. A **formality profile** reports the relevant properties separately. Use a shorter assessment where it gives the recipient all they need.

#### C.2.3:4.1 - Subject and representation of the assessment

**F** in an account with G and R assesses the expression of a claim, declaration, model or argument. Identify the parts and connecting inferences in scope. There is no global atomic `U.Formality` or universal `F0...F9` scale.

For example, “The budget condition has units, a typed variable and an explicit predicate. Its adequacy for this project remains to be argued.” For repeated comparisons or automated checks, give a profile if the recipient needs one (§14). This assessment is itself an episteme. A `formalityRef` points to it and its basis.

In a CharacteristicSpace each Characteristic has its own Scale and slot (A.18, A.19). Keep the interpretation, calculus and assumptions available. Distinguish a low reading from one missing or unknown.

#### C.2.3:4.2 - Place beside G and R

A named assurance argument may consume F alongside G or R under B.3. The notation `[F,G,R]` is a view of distinct assessments, not automatically a point in one numeric space.

- F concerns expression properties. G concerns applicability or claim scope.
- A derivation expressed in a calculus is part of the assessed content. Evidence that a particular checker accepted it supports that checking claim. Confidence in the checker, its assumptions and the resulting conclusion belongs to the relevant assurance argument.
- A fully expressed empirical claim can have weak or missing empirical support. Formal validity under stated premises and applicability to the world answer different questions.
- Mapping loss is assessed for the receiving use. Any effect on R needs its B.3/C.2.2 basis; an ordinal CL label supplies no automatic penalty.
- A notation, carrier or rendering change preserves the assessment only when it preserves the expression properties on which that assessment rests.

#### C.2.3:4.3 - Comparison and local ordered summaries

**Compare the same work under the same conventions.** Trace each operation to the properties of the expression it relies on (§4). For each property, state how to tell whether the expression supplies it. If either version reveals a further property that matters to the work, check both for it. Identify which properties each supplies. To explain an increase in formality, show what has become more precise or explicit, for instance a rule the reader previously had to supply. If the rule was available all along in an agreed convention, moving it into the text can make it easier to find. If the convention itself changed, account for that change too.

For the selected properties, the second expression is more formal if it has every property the first has and at least one the first lacks. Order the sets of properties by inclusion. This partial order on sets gives a preorder on expressions. Two expressions can have exactly the same selected properties while making different claims. A specification can state the restriction that must hold in every reachable state but provide no way to simulate a run. A simulator can provide that procedure but omit the restriction. On these two properties the profiles are incomparable. An unknown result leaves the comparison open to the extent that it could change the order (A.19 §§5.1.3, 5.1.8).

Can one grade on a totally ordered scale support several checks by “at least” thresholds? Each higher threshold must accept a subset of the expressions accepted at every lower threshold. Two expressions that pass opposite checks and fail each other’s check therefore rule out such a grade. [C.29.PO §4.2.3](https://fpf.tools/C.29.PO:4.2.3) gives the construction for nested checks and shows how to group the others.

A team can define a local ordinal scale by adding a test at each step and retaining all the earlier tests. For example, check for

- named objects and stable terms,
- in addition, explicit conditions specifying which results qualify, including what each predicate means,
- in addition, derivations expressed for the agreed obligations.

The last level includes the earlier criteria by declaration. Evidence of checking a proof is still assessed separately. State the scale, the rule for obtaining a grade from the profile, the domain and the conditions before using grades or thresholds. Compare teams’ levels only as far as their criteria support the same comparison.

**Distinguish an unsettled reading from a choice left to the practitioner.** Follow the rule into a task. Look for a decision someone might have to make once for the whole job or be free to make on each occasion. Try using a different person, time or input on the second occasion where the other facts and rules allow the change. The action may occur many times even if the rule mentions it only once.

Keep the facts fixed and try the proposed arrangement under each reading. If one reading permits it and another forbids it, look for the source that settles the matter. Where the source itself delegates a choice, find out who may decide and when. A single, fully specified rule may permit several actions. The list of everything allowed under at least one plausible reading can look exactly like that freedom (§16.2).

To see which permissions are in doubt, try exercising each on the different readings. For a choice before clarification, check what is allowed under **every** reading still possible. Establish that at least one reading fits and that the alternatives you considered cover the relevant possibilities. Check the authority to act before clarification separately. Where a new rule is needed, take a choice on which the readings disagree to whoever can settle it.

[Refinement of a model](https://fpf.tools/B.5.MR:4.2) asks a different question. Keep the interpretation and inquiry fixed. Compare what each model asserts and which answers it admits. A change in how we check the same restriction can preserve every admitted answer. Tightening the restriction can remove an answer without changing the notation. See §16.4 for a change in how the duration is supplied.

Arithmetic, averages and numerical differences are not licensed by an ordinal scale. Where a change is described as an increase in formality, identify the strengthened property or the established order that makes that claim meaningful. A new logic, extra subsystem or larger toolchain is not such a property by itself.

#### C.2.3:4.4 - What must the expression let the recipient do?

Describe what the recipient must be able to do. To verify that a controller respects a limit, the reviewer may need to recover the quantity, its units, the states concerned and the bound in each. To check a formal derivation, the reviewer also needs the premises and every necessary inference in the selected calculus. State any required evidence of successful checking separately. Under §4.3 a grade can stand for the properties the expression must have for this use. Permission to act has its own grounds.

Make the required expression conditions recoverable in normative content. Ordinary wording can suffice. Give the fuller assessment a comparison, assurance argument or automated use needs. Correcting an assessment can leave the expression intact. Improving the expression can leave the claim intact.

#### C.2.3:4.5 - Assess and improve an expression

1. Locate the claim or argument and try the next operation, such as interpreting, executing, combining or checking it. Check what the recipient needs to obtain and whether a rule or agreement prescribes how to produce or present it.
2. Trace the operation back to the meanings of the terms and the rules it uses. For each variable identify what it stands for, what values it may take and where a choice or a binding applies. Do this also where ordinary words carry the rule. Use §13 for distinctions that matter here.
3. Inspect the expression. State which needed properties it provides and where interpretation, an operation or an inference remains unspecified. Keep a proposed derivation separate from the result of checking it.
4. If the expression suffices, use it. Otherwise locate the first step the recipient cannot take or a choice on which the remaining readings disagree (§4.3). Look for an existing expression that serves. To repair the gap, express the distinction or supply the missing operation. Use C.19.2 to choose or configure a formal apparatus. Where no available operation suffices, [work back from the effect required at that step](https://fpf.tools/C.39.INV:4.1).
5. After the change, repeat the affected use, including any connecting inference. Preserve unchanged scope and support assessments unless their own grounds changed. If the repaired expression reveals a different claim or assumption, assess that change explicitly rather than calling it a purely notational improvement.

**What can you still work out after putting the formula into words?** Start from the work that led to the formula. If you have only the formula, take the question you now need to answer, or [start with the quantities and their allowed ranges](https://fpf.tools/B.5.TU:4.1). Identify what is given, what ranges over the domain and what you can choose. Read the formula back as a claim about its subject. For an application, trace the inputs to what a practitioner can measure, choose or obtain in time. Follow the calculated result to the quantity or judgement the practitioner needs. If it gives a rule for action, try following it on paper with the means and information available then. For each choice, vary what the chooser cannot yet know. Do the words and the formula agree on which choices can depend on which facts (§13.5)? For a bound, compare what the words and formula allow at equality and on either side where the domain permits. For a limit on requests (§16.4), recover its scope, who may set it and what the recipient may do from the applicable policy or decision. Compare the recoverable choices and reasons with the source.

**From checking to devising.** Keep the known inputs fixed and work back through the test to what you can still choose. On a short list, cross out a choice if it cannot pass the test. Where choices depend on one another, check complete combinations. A single failed pairing can leave both options usable with other partners. For a finite list of lower and upper limits that apply together to one quantity, take the largest lower bound and the smallest upper bound when both kinds are present. If the lower exceeds the upper, no value will work. If they agree, test that value against every limit, including any strict ones. If they differ and the lower is smaller, their midpoint meets the numerical bounds. For whole units, round the lower limit up. If it is already an integer and equality there is forbidden, add one. Test this first possible integer against the upper limit. With only upper limits, try a value below the smallest limit. With only lower limits, try one above the largest. You can use the limit itself if every bound permits it. For whole units with a single upper bound or several, round the smallest one down and subtract one if it was an integer and equality is forbidden. For lower bounds use the upward rule above. Check the proposed value against the original test and the other restrictions on the job. If a further restriction rules it out, try the other values still allowed by the limits. One rejected candidate may leave the choice open. If you have yet to devise an option, [start from the effect you need](https://fpf.tools/C.39.INV:4.1). [Follow the argument in both directions](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1). A change in how people devise methods can occur even when the model and notation stay the same.

**Can the next developer change the method?** Start with a change the developer may have to make. Which old decision could become wrong? From what the developer will have before being told where to look, show how to detect the change and find that decision. If the available information could be the same when different revisions are necessary, identify what would distinguish them in time (FPF.Reference §16.8.4).

* Start with the same description for each reading. Trace the changed use or rule to the first step that could now give a wrong answer. Vary the inputs or operation there to propose a repair. Try each proposal under every reading still open. If every proposal fails somewhere, trace each failure to the input or operation that defeats it. Use those differences to devise a common revision and try it under all the readings. If the answer, the grounds needed or the action depends on the reading, check the intended use with the participants or the disputed rule with its author or the authority that can settle it. Supply the distinction if established or say which uses must wait (A.3.2.DE §4.1.1). When translating, try recovering that choice as well as the old answer.
* If the rule is clear, derive the changed procedure. Work out what the recipient can calculate from the available inputs. Find who could obtain those inputs, alter the procedure, run it and check the effect (A.3.1.QM §4.1.1). Where selection changes, look for a variant the old procedure could have missed that might pass the new test. Try to recover it from earlier work. If it never came up, try to produce it with the same procedure on other allowed inputs. If the generator itself excludes a needed variant, locate the rule that excludes it and check whether you may change it. Where permitted, try revising that rule. Follow the recovered or newly produced variant through the revised test (C.40 §4.2).
* Express the rule in terms a developer already uses to make changes. Try the revision using that expression. Keep access and permission the same for the comparison. For handover, establish which revisions the remaining access, permissions, help and skills support. For evidence of independent performance, look for earlier changes made on those terms. If the answer still matters and is open, observe who notices the need on a fresh change, what they try and what they can revise before showing how to fix it (E.23.CDI §4.2.2). If a new way of reasoning is needed, compare learning it with continued service before access ends (E.23.CDI §4.2.1). Attribute the revision to whoever made it.

**When can the supplier send the same report for two readings?** If the report alone must determine an answer, try each question the recipient may ask later. The same report can serve both readings only if each such question has the same answer for both. Consider a recipient deciding `x ≤ c` for any limit chosen later from a known set. Two values `x < y` require different reports exactly when some allowed limit lies in `[x, y)`. That limit accepts one and rejects the other. Without such a limit every allowed comparison agrees. For a finite list of limits report the least limit that accepts the value, or that none does. Every limit at least that high accepts it. This gives [one answer for each distinct set of verdicts](https://fpf.tools/C.29.1:4.4).

In common units, if limits are integers, the supplier can report `ceil(x)` whenever it can establish that integer. It is the least integer at least as large as `x`. Conversely, if the input is an exact integer, the recipient can compare it with `floor(c)`, the greatest integer no larger than `c`. If you round both to the nearest integer, two unequal values within one rounding interval look equal even when the input exceeds the limit. Check what the supplier can actually determine at equality ([C.29.2 §4.5](https://fpf.tools/C.29.2:4.5), §16.4 below).

