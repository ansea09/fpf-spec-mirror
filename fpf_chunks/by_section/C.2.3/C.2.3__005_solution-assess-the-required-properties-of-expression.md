---
chunk_kind: "child"
pattern_id: "C.2.3"
pattern_title: "Formality of an Episteme"
section_id: "C.2.3:4"
section_title: "Solution - Assess the required properties of expression"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.3/C.2.3__005_solution-assess-the-required-properties-of-expression.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.2.3 — Formality of an Episteme"
  - "C.2.3:4 — Solution - Assess the required properties of expression"
line_start: 60127
line_end: 60190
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

Formality is assessed on a named expression of an episteme's content. Establish what its next use requires, recover the relevant interpretation and inferential relations, and inspect the expression against those requirements. Keep independent properties distinct. A shared profile makes their combination visible; a local summary is useful only when its declared criteria preserve the distinctions the receiving use needs.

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

For an ordered comparison declare the domain and rule. Align the assessed properties, meanings and conditions first. **Which requirements does each expression meet?** For that question, order the satisfied sets by inclusion, keeping uncertain readings open (A.19 §§5.1.3, 5.1.8). A specification can give the required invariant but no simulation procedure. A simulator can supply that procedure but omit the invariant. The profiles are incomparable in this order. A particular use may need one property or both. The comparison does not rank the languages.

Can one grade on a totally ordered scale support several checks by “at least” thresholds? Each higher threshold must accept a subset of the expressions accepted at every lower threshold. Two expressions that pass opposite checks and fail each other’s check therefore rule out such a grade. [C.29.PO §4.2.3](https://fpf.tools/C.29.PO:4.2.3) gives the construction for nested checks and shows how to group the others.

A local ordinal summary is possible when its levels have nested criteria. For example, one team's specification-expression scale can require:

- named objects and stable terms;
- those conditions plus explicit acceptance predicates and their interpretation;
- those conditions plus expressed derivations for a specified set of obligations.

The last level includes the earlier criteria by declaration. Its proof-checking evidence is still assessed separately. State the exact scale, mapping from the profile, domain and conditions before using its levels or a threshold. Another team’s levels are comparable only to the extent that their criteria support the same comparison. When the expressions are used as models, B.5.MR asks a different question. For a fixed inquiry and interpretation, which answers does each model admit? Rewriting a ceiling of thirty minutes as an equivalent predicate can make it executable while admitting exactly the same durations. Lowering the ceiling to twenty minutes can exclude a previously admissible duration in the same notation.

Arithmetic, averages and numerical differences are not licensed by an ordinal scale. Where a change is described as an increase in formality, identify the strengthened property or the established order that makes that claim meaningful. A new logic, extra subsystem or larger toolchain is not such a property by itself.

#### C.2.3:4.4 - Requirements for a receiving use

State the receiving condition in terms of what the recipient must do. For example, “The invariant has explicit types and semantics, and every inference needed for this proof is expressed in the selected calculus.” If checked validity is required, specify that evidence separately. A grade may abbreviate the expression condition under §4.3. Permission to act has its own grounds.

Make the required expression conditions recoverable in normative content. Ordinary wording can suffice. Give the fuller assessment a comparison, assurance argument or automated use needs. Correcting an assessment can leave the expression intact. Improving the expression can leave the claim intact.

#### C.2.3:4.5 - Assess and improve an expression

1. Identify the exact claim or argument and the next operation: interpretation, execution, combination or checking. Name the required result and any applicable binding requirement.
2. Recover the terms, domains, variable bindings, constraints, operation meanings and inferential connections needed for that operation. Section 13 supplies common distinctions, not a mandatory assessment form.
3. Inspect the expression. State which needed properties it provides and where interpretation, an operation or an inference remains unspecified. Keep a proposed derivation separate from the result of checking it.
4. Test the receiving condition. A sufficient expression ends this inquiry. Otherwise find two readings the recipient must treat differently, or locate the first operation the recipient cannot carry out. Can we obtain an expression that already serves? If we need to change it, express the distinction or supply the missing operation. Use C.19.2 when a formal apparatus needs choosing or configuring. Where the available operations leave a gap, [work back from the effect required at that step](https://fpf.tools/C.39.INV:4.1).
5. After the change, repeat the affected use, including any connecting inference. Preserve unchanged scope and support assessments unless their own grounds changed. If the repaired expression reveals a different claim or assumption, assess that change explicitly rather than calling it a purely notational improvement.

**What can you still work out after putting the formula into words?** Start from the work that led to the formula. If you have only the formula, take the question you now need to answer, or [start with the quantities and their allowed ranges](https://fpf.tools/B.5.TU:4.1). Could the reader now obtain its inputs and make the same choices? Could they construct an answer where the formula tests one? [Follow the argument in both directions](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1). A change in how people devise methods can occur even when the model and notation stay the same.

**Can the next developer change the method?** Start with a change the developer may have to make. Which old decision could become wrong? Before showing how to fix it, see what alerts the developer and what they try (FPF.Reference §16.8.4).

* Hold the description fixed. Do two interpretations leave no change that serves both? Find who can settle which applies. Supply the distinguishing condition (A.3.2.DE §4.1.1). When translating, try recovering that choice as well as the old answer.
* If the rule is clear, derive the changed procedure. What can the recipient calculate from the inputs actually available? If the procedure exists, who can alter it, obtain what it consumes, run it and check the effect (A.3.1.QM §4.1.1)? Where selection changes, try recovering an excluded variant. If it never arose, can the same procedure produce it under other allowed inputs? Change the generator where its own rules exclude the variant. Follow the variant through the revised test (C.40 §4.2).
* Would another expression let the developer construct the revision with familiar operations? To compare expressions, keep access and permission the same. For handover, see who notices the need and can make a fresh change with the access, permission and help that will remain (E.23.CDI §4.2.2). If a new way of reasoning is needed, compare learning it with continued service before access ends (E.23.CDI §4.2.1). Attribute the revision to whoever made it.

**Which distinctions must a supplier preserve for later decisions?** The recipient will decide `x ≤ c` from the report alone, for any limit chosen later from a known set. Two values `x < y` require different reports exactly when some allowed limit lies in `[x, y)`. That limit accepts one and rejects the other. Without such a limit every allowed comparison agrees. For a finite list of limits report the least limit that accepts the value, or that none does. Every limit at least that high accepts it. This gives [one answer for each distinct set of verdicts](https://fpf.tools/C.29.1:4.4).

In common units, if limits are integers, the supplier can report `ceil(x)` whenever it can establish that integer. It is the least integer at least as large as `x`. Conversely, if the input is an exact integer, the recipient can compare it with `floor(c)`, the greatest integer no larger than `c`. If you round both to the nearest integer, two unequal values within one rounding interval look equal even when the input exceeds the limit. Check what the supplier can actually determine at equality ([C.29.2 §4.5](https://fpf.tools/C.29.2:4.5), §16.4 below).

