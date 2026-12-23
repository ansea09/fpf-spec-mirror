---
chunk_kind: "child"
pattern_id: "C.2.8"
pattern_title: "ExtractableStructuralInformation — Structure This Reader Can Recover"
section_id: "C.2.8:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.8/C.2.8__005_solution.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "C.2.8 — ExtractableStructuralInformation — Structure This Reader Can Recover"
  - "C.2.8:4 — Solution"
line_start: 58182
line_end: 58285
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

Use the structure given or work back from what the reader must do, decide or explain. Which distinctions and connections support that answer? Could readers recover every one and miss a condition that changes the answer or its grounds? Include the condition and its effect, such as reversing the order of two actions.

If readers must decide what to model, include what guides that choice. Even with a given model they may have to choose how to reason. Whose decision is it? Which way should they follow the dependency? What warrants the next operation? [The same structure can support different lines of reasoning](https://fpf.tools/A.6.3.RT.OE:4.3.1). Researchers can also select a family of structures without assigning task utility.

Identify the account and expression. What concepts, notation, operations, sources and help can this reader use? How much effort or computation is available? A qualification may point to evidence of preparation. Establish what knowledge the reader can use.

Compare the recovered structure or estimate with the source or criterion. What did each expression contribute? What was missing or supplied by prior knowledge or a return to source? Reuse sufficient current evidence. Seek a new reading where it could change the explanation or decision.

Stop when this answers the question. Resolve the selected structure and grounds for correctness before assigning an amount. For a decision on improvement use C.11.CRC and C.11, distinguishing extraction effort and task value.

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

Changing only expression can retain E. Adding, omitting or changing substantive claims can identify another episteme; use C.2.1 and the applicable source-to-target rule for that claim. In an explanation use, E.17.EFP's first screen distinguishes those branches when the difference matters. To isolate the effect of form, identify both expressions, hold the claims fixed and account for choices the form leaves open, including statement order (§5.3).

The presentation carrier belongs in the access conditions when rendering, resolution, searchability or availability affects extraction. Changing access can change the qualified result while E and X remain the same. Attribute that difference to the changed access conditions. Ordinary references to a page, diagram or file are sufficient when they identify the required account and expression without ambiguity.

#### C.2.8:4.3 - Correct recovery and the expression's contribution

Recover the relation’s participants, predicate, polarity, modality and consequential conditions by the stated source or criterion. Name differences directly for a qualitative comparison. To count, fix the unit and granularity. Relate edges to semantic relations before counting. Repetition in words, boxes or arrows adds no new relation.

A reader can correctly recover an unsupported assertion. To count warranted relations about the subject we need grounds in that subject. Credit a correction from memory to the reader. Prior knowledge also supplies vocabulary, notation and inference. ESI includes familiar structure the expression exposes. For attribution preserve the first response, actual help and returns to source.

**Does a clearer presentation leave the intended choice open?** A table may make two columns easy to compare and supply the choice of columns. To assess the comparison, credit what the reader recovers. To assess who found the distinction, [return to the work before the columns were supplied](https://fpf.tools/Library.Reference:9.3.2.2). Improving one result can remove the occasion for observing the other.

#### C.2.8:4.4 - Positive direction and scale choice

Keep track of **which relations** the reader recovers correctly. Under comparable conditions ESI improves if the reader recovers every selected relation as before and adds another. If each adds something, keep the trade-off unless a justified scale resolves it. Equal counts may hide a decisive loss.

**What can I measure on the next reading?** Choose the required distinctions before seeing the responses. For each, find a change that matters and a nearby change that should leave the inference intact. Check the participants, direction, condition and consequence recovered. If the reader needs relations together, include the combined inference as a separate question. Count it once even when repeated.

**Who knows the question while choosing the material?** To assess one selection for several requests, keep it fixed as requests change (§5.3). A supplier choosing afresh each time may need less.

Count distinct relations established. With `s` established, `u` unresolved and `n > 0` required, the fraction lies between `s/n` and `(s+u)/n` before further constraints. Report false additions separately. A missing reply may settle delivery while leaving extraction unresolved.

Choose an order, count, fraction, nonnegative structural weighting or bit estimate. State what the units and weights mean. Changing the selected structure, granularity, denominator or weights changes the basis. Weighting by task utility gives a separate score. Declare the positive direction and use only operations valid for the scale (A.17/A.18). A missing required observation, denominator or criterion can leave the value open. Zero needs support.

For measurement use C.16 to connect tuple and measurand, scale, method and model, result and uncertainty. Qualitative comparisons and conditional designs need no human bit estimator.

#### C.2.8:4.5 - Reading results, estimates and robustness

Distinguish a design walkthrough, an observed reading and a formal estimate. What grounds this claim and under what conditions? Empirical claims about people need human evidence. An author can still make a conditional estimate.

**What does the response show?** Could a different relation or a supplied result explain it? Name the part established, what the reader missed and what remains unresolved. If the difference matters, locate the first choice where interpretations diverge. Look in the work itself. If necessary vary a premise and let the reader revise. This shows a new choice. To establish an earlier choice use evidence from that occasion. If either way serves, allow both.

For unaided recognition keep the first response before helping. For a cold reading use the publication, its prerequisites and the intended reader's background. You may supply case facts. Naming a relation can test application. Leave the choice open to test selection. Credit instruction added by the prompt to that help. Repair the publication (F.19) before crediting it with the instruction.

For each reader and expression record which distinctions they recovered. Compare expressions for equally prepared readers doing the same work with comparable access. To compare preparation, hold expression, work and access steady. If one reading teaches the next, compare first readings in similar groups or study the sequence as a lesson.

Recovering all four of four required relations attains the maximum for that reading. One success alone cannot establish reliability across readers. A failed attempt leaves untried alternatives open. Derive bounds from the procedure where possible. For transfer or robustness seek a derivation or comparison covering the variation. Obtain a further reading if commissioned or still needed. Success with help establishes only the assisted result.

#### C.2.8:4.6 - Relation to epiplexity and MDL

To estimate ESI by a coding model, map the episteme and expression to data D, the observer’s operations to a model class and the selected structure to what the model term measures. What survives the mapping (C.29)? How is prior knowledge given? Conditional program length may omit familiar structure the reader recovers.

Finzi et al.'s computational epiplexity selects a time-bounded probabilistic program by a two-part coding criterion. Writing D for the model's data variable gives:

~~~text
P* = argmin over P in P_T of ( |P| + E[-log2 P(D)] )
S_T(D) = |P*|
H_T(D) = E[-log2 P*(D)]
~~~

Ties favour the shorter program. Its length `S_T(D)` is the structural information, or epiplexity. The expected residual data length `H_T(D)` is the time-bounded entropy. Use the same prefix machine and coding convention. Each eligible program must sample its distribution and evaluate its probabilities within the bound. Give both sides the same declared prior information for a conditional comparison. Charge any decoding work the budget covers. Finding the program can cost much more than running it. [Finzi et al., v2, §§3–4](https://arxiv.org/pdf/2601.03220v2#page=10)

**Can I try only a few programs?** Separate program bits and expected data bits for each eligible candidate on one source. Minimise their sum over those tried, breaking ties as above. With known expectations this bounds the optimum sum from above. An untried program could improve it by spending more bits on either term and saving more on the other. The selected program length need not bound epiplexity from either side. An exact comparison over a finite catalogue settles its own optimum. For sampled losses report uncertainty.

Total code length, text length and model size alone cannot supply ESI. Compare descriptions directly where ordinary field methods suffice. Learning to recover a structure from a short call can shorten a rival account too (C.39.SMS §4.4). For programs on one source, equal expected data lengths cancel. Otherwise include their difference. Neither program length nor preference establishes comprehension. Predict which further relation this reader can recover on fresh material. Where does that prediction differ from one based on prior performance, time and help alone? Which errors would change what you teach or supply?

**Can we make a relation usable without adding facts?** A lesson record distinguishes choosing material from supplying criteria. Suppose the teacher or the learner can take either role. Who chose the cases (A)? Who supplied the criteria (B)? Did the same participant do both (S)? Allow all four possibilities. Knowing any two answers gives the third. Compare A and B, or use A and S to recover B. With more participants, “different” can leave several alternatives.

Write two bits before learning which question will be asked. Let the question alone determine which bit to read. Writing A and S instead of A and B makes S readable but leaves B out of reach in one read. Each field can settle at most one question. Any two answers can vary independently, so they need four distinguishable readings. For exact recovery of all three, keep a third field or enable the reader to use both together. Can the writer compute S? Check the match by lesson first.

**Which question should we make easy?** Suppose all four cases are equally likely. Draw a question independently with known probabilities. Score the assigned probability of the right answer by its negative base-two logarithm. Reading the answer permits zero loss. With either other answer alone both possibilities are equally likely, so the best predictor spends one bit. Replacing B by S therefore saves `Pr(S asked) − Pr(B asked)` bits per question on average.

Can any two binary fields do better than storing the two most requested answers? Two questions must share a field. Their answers together carry two bits of entropy. One field removes at most one bit. Their best expected log losses are the separate conditional entropies. These sum to at least the joint remainder ([chain rule and conditioning](https://web.stanford.edu/class/ee377/lecture-notes.pdf#page=22)). Weighting each loss by at least the smallest question probability gives that probability in bits as a lower bound. Storing the two most requested answers attains it.

**What would adding S do?** For the question about S, adding that field to A and B reduces the best one-read loss by one bit. That is [conditional predictive V-information](https://aclanthology.org/2021.emnlp-main.122.pdf#page=9) for predictors that read one field and can ignore extra inputs. For readers able to compare A and B the best loss is already zero. Neither figure measures epiplexity. A trained predictor may miss the optimum. Count encoding, learning and reading effort separately.

#### C.2.8:4.7 - Articulation, effort and useful change

C.2.4 rates explicit articulation. ESI can differ at the same AE level. Difficulty alone leaves articulation open. Compare extraction effort separately. Will recovering more displace more valuable work? Use C.11.CRC/C.11 for cost, protected results and value. An existing explanation may suffice. For changes consider C.37 for representations, A.6.3.NAR for narrative order and source recovery or the relevant instructional or domain method.

Stop when recovery answers the question. For capability (A.2.2:2.1), distinguish explaining a Method from using it with specified support. For learning, provision or misleading practice feedback use E.23.CDI:4.2.1. Does access to a source help more after practice? With access assured, is practice worthwhile? Compare separately (E.23.CDI §4.2.2).

