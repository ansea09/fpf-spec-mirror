---
chunk_kind: "child"
pattern_id: "C.2.8"
pattern_title: "ExtractableStructuralInformation — Structure This Reader Can Recover"
section_id: "C.2.8:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.8/C.2.8__005_solution.md"
commit_sha: "67309ac30d90ed0d9e525a61580df609ea57032f"
heading_path:
  - "C.2.8 — ExtractableStructuralInformation — Structure This Reader Can Recover"
  - "C.2.8:4 — Solution"
line_start: 58702
line_end: 58801
dependencies:
  - "A.17"
  - "A.18"
  - "A.2.2"
  - "A.6.3.NAR"
  - "C.16"
  - "C.2.1"
  - "C.2.4"
  - "C.29"
  - "C.33"
  - "E.17.EFP"
  - "E.23.CDI"
keywords:
  - "bounded observer"
  - "description comparison"
  - "epiplexity"
  - "extractable structure"
  - "reader preparation"
  - "reading budget"
  - "structural information"
---

### C.2.8:4 - Solution

#### C.2.8:4.1 - Recover the structural question

Begin with what the reader must decide, do or explain. If the structure to assess is given, use it. When the selection is yours, work back from the required answer to the distinctions and connections that support it. Could readers recover every proposed relation and still miss a condition that changes their decision or its grounds? Include that condition and the connection through which it matters. A dependency may determine the order of two actions, for example, and a change of conditions may reverse a design choice. If readers must choose what to model, identify the reasoning they need to recover to choose the relevant parts and distinctions for themselves. Where the method of reaching an answer matters, select the relations that guide it. Which participant faces the choice? From where and in which direction should the reader follow the dependency? What warrants the operation there? [Express and reconstruct a line of reasoning](https://fpf.tools/A.6.3.RT.OE:4.3.1) helps find where the same structure admits different ways of reasoning. A study of structural information may select a structure family for its research question without assigning task utility.

Identify the account and the expression being used. State only the conditions that could change the comparison: relevant concepts and notation the reader can use, available inference or inspection operations, accessible sources and help, and the effort or computation budget. A qualification or course title may locate evidence of preparation; it does not specify the usable knowledge by itself.

Then recover or estimate the selected structure and compare it with the relevant source or correctness criterion. Retain what each expression contributes, what remains missing and what a source return or prerequisite supplies. Reuse a sufficient current result. A new reading trial is useful when its possible outcomes could change the explanation or receiving decision.

Stop when that structural comparison answers the current question. If the selected structure or correctness basis is unresolved, return that gap before assigning an amount. If the practical question is whether a proposed change is worthwhile, use C.11.CRC and C.11 with extraction effort and task value stated separately.

#### C.2.8:4.2 - Characteristic and arity

**Tech name:** `ExtractableStructuralInformation`. **Plain name:** structure this reader or observer can extract. `ESI` is an abbreviation after the full name has been introduced.

This is a relation Characteristic under A.17, with arity three over the ordered tuple:

```text
(expressed episteme E, expression X, reader or observer O)
```

Its aspect is the amount of selected structure correctly extractable from E through X by O under stated comparison conditions.

E retains its C.2.1 identity. X is an independently identified `U.Entity`: the sign construction that expresses E, identified under its expression domain's formation and equality rules. If reading order affects the selected operation, those rules must preserve order as part of X. O is the specified reader or observing system. For distributed extraction, identify the observing system and how its participants' contributions produce the recovered structure. An estimate about a reader class states the relevant preparation and variation among its members; it does not treat the class as another individual reader.

Where notation helps, write `ESI_C(E, X, O)`. C fixes the selected structure, correctness criterion, relevant prior knowledge, usable operations, available assistance and tools, access conditions, budget and any other qualification that changes interpretation. These conditions qualify the characteristic of the tuple; they are not an additional bearer or a universal record kind.

E.24.PUB:4.1–4.2 distinguishes the expression X, reusable publication form F and carrier. When a comparison relies on F, identify its rules and how the selected X conforms to them. Several different expressions can follow the same F and yield different recovery results. A conclusion about a reusable form requires a stated selection of expressions and grounds for extending their results to that form. An unpublished draft can also supply X for an ESI comparison; identify the expression and available access directly.

Changing only expression can retain E. Adding, omitting or changing substantive claims can identify another episteme; use C.2.1 and the applicable source-to-target rule for that claim. In an explanation use, E.17.EFP's first screen distinguishes those branches when the difference matters. A comparison intended to isolate a change of form holds the expressed claims constant and identifies the expressions compared.

The presentation carrier belongs in the access conditions when rendering, resolution, searchability or availability affects extraction. Changing access can change the qualified result while E and X remain the same. Attribute that difference to the changed access conditions. Ordinary references to a page, diagram or file are sufficient when they identify the required account and expression without ambiguity.

#### C.2.8:4.3 - Correct recovery and the expression's contribution

Correct recovery preserves the selected relation's participants, predicate, polarity, modality and action-changing conditions under the declared source or criterion. State the unit of structure only as precisely as the comparison needs. A qualitative result can name additional and missing dependencies directly; a count must also define its granularity.

Repeated expression of the same relation does not add structural amount merely by increasing words, boxes or arrows. A count of edges in a representation needs a correspondence to the selected semantic relations before it can count those relations.

Keep two questions distinct when the source contains a false or unsupported claim. A reader may correctly recover that the account asserts that claim. Establishing the claim about the described world requires its subject and evidence criteria. For recovery of warranted source structure, an unsupported relation does not count as a correct member. Recovering the assertion and endorsing its content are different results.

Prior knowledge may supply vocabulary, notation and inference used to decode the expression. A reader who independently corrects false text from memory has supplied a correction; the text does not receive credit for that corrected relation. When attribution matters, preserve the initial response and identify actual assistance and source returns before interpreting the observed difference. An explanation can expose already familiar structure: ESI is not restricted to newly learned information.

#### C.2.8:4.4 - Positive direction and scale choice

More selected structure correctly extractable under comparable conditions is the positive direction of ESI. If one result includes every correctly recoverable selected relation of another and adds selected relations, it has the positive structural direction. If each exposes something the other does not, retain that trade-off unless a justified scale resolves it.

A scale can be ordinal, a count, a fraction, a nonnegative structural weighting or a bit estimate. Its meaning and method must fit the declared use. A fraction has a fixed denominator; a weighted amount has an explicit structural interpretation. Changing the selected structure, granularity, denominator or weights changes the comparison basis. A task-utility weighting defines a separate score rather than silently becoming structural amount.

An ordered ESI scale declares the positive direction under A.17/A.18. A numeric comparison uses only operations legal for that scale. C.16 supplies the measurement chain when a measurement is claimed: the tuple and measurand, scale, method and model, obtained result and relevant uncertainty. Qualitative comparisons and conditional design estimates remain available without a validated human bit estimator.

A missing observation, unspecified denominator or unresolved criterion is missing basis for a value. It is not an observed zero. A zero has meaning only under a defined scale and a result that supports it.

#### C.2.8:4.5 - Reading results, estimates and robustness

A design walkthrough, an actual reading and a formal-model estimate can concern the same characteristic. State which grounds the assertion and the conditions at which it applies.

**What does the response show?** Take a relation you are about to count. Could the reader have given this answer without recovering it? Compare the answer with what someone could do by following a different relation or by using a result already supplied. If the evidence supports only part of the relation, say which part. Leave the rest open. Distinguish a relation the reader demonstrably missed from one the response gives you no way to assess.

If the difference matters, find the first choice at which the readings would diverge. Look for evidence of that choice in the work already done. If necessary, vary a premise so the readings would lead to different revisions and let the reader make the choice. If either method serves the purpose, preserve that freedom. A new demonstration supplies evidence about the new occasion. To identify the method used earlier, seek evidence from that occasion.

One success does not establish a maximum or reliability for a population; one failure does not establish impossibility. A computational procedure can support an exact bounded result when its operation and selected structure make that result derivable.

For robustness or transfer, use a pertinent earlier comparison or a derivation that covers the claimed variation. Obtain another reading when the available grounds leave the question open or a new performance is commissioned. Preserve the first response before a change or further help when the claim depends on what the reader could discern unaided. Success under the new condition strengthens the corresponding changed-condition claim; it does not add structure to the original result by itself.

For a cold-reader check, obtain the instruction from the publication, its declared prerequisites and the knowledge presupposed for the intended reader. The task may supply case facts. A prompt can name a relation and ask readers to find where it holds or apply it to a decision. To assess whether readers can select the relevant relation, leave that choice to them. If the prompt supplies an explanation missing from the publication, the response shows what readers could do with that additional help. Use F.19 to repair the publication before claiming that the publication itself supplied the action.

Absence of human validation restricts empirical claims about people. It does not restrict ESI to computational observers or prevent a conditional author estimate about a human reading situation.

#### C.2.8:4.6 - Relation to epiplexity and MDL

A formal structural-information estimate is useful when a mathematical model can represent the selected account, observer and extraction question. Establish that correspondence and what structure it preserves or loses. Use C.29 for an unresolved question about choosing or transferring the representation, or relying on it beyond its supported correspondence.

Finzi et al.'s computational epiplexity selects a time-bounded probabilistic program by a two-part coding criterion. Writing D for the model's data variable gives:

```text
P* = argmin over P in P_T of ( |P| + E[-log2 P(D)] )
S_T(D) = |P*|
H_T(D) = E[-log2 P*(D)]
```

Ties select the shorter program. The model term describes structural information; the residual is time-bounded entropy. Conditional versions allow side information, and practical estimators have their own assumptions. The execution bound and the effort of finding or estimating a model are distinct costs. [Finzi et al., v2, §3–4](https://arxiv.org/pdf/2601.03220v2)

For an ESI estimate, explain how the episteme E and expression X map to the data D, how the model class represents the observer's available operations, and which selected structure the model term estimates. State how prior knowledge is represented. Conditional model description given side information need not count all familiar structure a reader can recover.

Use epiplexity as a formal specialization where that correspondence holds. Otherwise it motivates the structural-information question without supplying its value. Total code length, text length and arbitrary model size are not interchangeable ESI measures. Ordinary description comparisons may use an adequate domain method without a coding model.

#### C.2.8:4.7 - Articulation, effort and useful change

Articulation explicitness (`AE`, C.2.4) orders progression from a cue to explicit branch-appropriate meaning and stable receiving use. ESI compares the selected structure extractable by an observer under a budget. Two complete descriptions at the same AE level can have different ESI; a reader's difficulty alone does not establish that the semantic branch was left unarticulated.

Measure or compare extraction effort separately. Two expressions may expose the same structure at different cost. Additional selected structure may also be irrelevant to the next task or displace more valuable work. C.11.CRC/C.11 make the marginal choice using the structural result, cost, protected results and receiving value. The chosen result may be the current sufficient explanation.

Use the method appropriate to the proposed change: C.37 for selecting representations, A.6.3.NAR for narrative ordering and source carry-through, or the applicable domain description or instructional method. ESI states the aspect being compared; it does not prescribe adding a diagram, example or lesson.

When the account describes a Method, carry the recovered operations and relations into A.2.2:2.1 if the next question is which of them the holder can use. Keep the extraction result about the episteme, expression and observer: correctly explaining a rule supplies different evidence from performing it with specified support.

E.23.CDI:4.2.1 uses the Method-relative profile to choose learning or provision and to revise an acquisition arrangement when its feedback and receiving result disagree. Stop at the ESI result when structural recovery alone answers the question.

