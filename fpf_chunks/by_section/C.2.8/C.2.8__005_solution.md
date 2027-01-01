---
chunk_kind: "child"
pattern_id: "C.2.8"
pattern_title: "ExtractableStructuralInformation — Structure This Reader Can Recover"
section_id: "C.2.8:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.8/C.2.8__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2.8 — ExtractableStructuralInformation — Structure This Reader Can Recover"
  - "C.2.8:4 — Solution"
line_start: 62280
line_end: 62399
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

Use the structure given or work back from what the reader must do, decide or explain. Which distinctions and connections support that answer? Could readers recover every one and miss a condition that changes the answer or its grounds? Include the condition and its effect (§5.1).

If readers must decide what to model, include what guides that choice. Even with a given model they may have to choose how to reason. Whose decision is it? Which way should they follow the dependency? What warrants the next operation? [The same structure can support different lines of reasoning](https://fpf.tools/A.6.3.RT.OE:4.3.1). Researchers can also select a family of structures without assigning task utility.

Identify the account and expression. What concepts, notation, operations, sources and help can this reader use? How much effort or computation is available? A qualification may point to evidence of preparation. Establish what knowledge the reader can use.

Compare recovery with the source or criterion. For each expression start with the stated preparation and access. Show how to obtain the selected relations within budget, together where needed. Identify what each expression adds to prior knowledge and accessible sources. If two accounts agree on everything available but require different answers, that access cannot guarantee recovery. Distinguish an unsuccessful search for a derivation from such a limit. For actual performance use existing evidence first. Obtain any further reading required (§4.5). For an optional one, weigh what it could add to the finding or decision against its cost (C.11.DUA §4.2).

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

Changing only expression can retain E. Adding, omitting or changing substantive claims can identify another episteme; use C.2.1 and the applicable source-to-target rule for that claim. In an explanation use, E.17.EFP's first screen distinguishes those branches when the difference matters. To isolate the effect of form, identify both expressions, hold the subject and claims fixed under the [same rules of interpretation](https://fpf.tools/C.2.1:4.1.1) and account for choices the form leaves open, including statement order (§5.3).

The presentation carrier belongs in the access conditions when rendering, resolution, searchability or availability affects extraction. Changing access can change the qualified result while E and X remain the same. Attribute that difference to the changed access conditions. Ordinary references to a page, diagram or file are sufficient when they identify the required account and expression without ambiguity.

#### C.2.8:4.3 - Correct recovery and the expression's contribution

Recover the relation’s participants, predicate, polarity, modality and consequential conditions by the stated source or criterion. Name differences directly for a qualitative comparison. To count, fix the unit and granularity. Relate edges to semantic relations before counting. Repetition in words, boxes or arrows adds no new relation.

A reader can correctly recover an unsupported assertion. To count warranted relations about the subject we need grounds in that subject. Credit a correction from memory to the reader. Prior knowledge also supplies vocabulary, notation and inference. ESI includes familiar structure the expression exposes. For attribution preserve the first response, actual help and returns to source.

**What can the reader recover without the illustration?** Set the demonstration aside. Starting with the information the work provides, recover how to select the relevant relation, apply it and justify the result. Follow any explanation the reader is directed to and can use. Where did a required step come from? If the demonstration alone supplies it, express the step and the conditions that warrant it in the general account. Preserve any evidence, proof or counterexample in the passage for what it establishes. Show how to recognise or apply the step when the task calls for a demonstration or a prepared reader could still miss it. To estimate its contribution, repeat the derivation with the demonstration available under the same budget. For its effect on actual readers use §4.5.

**Does a clearer presentation leave the intended choice open?** Work back to the first selection the reader should make. Who supplied the material, paired the items and proposed the comparison? If the arrangement already selects what to compare, derive what remains for the reader to do. Success with that selection can show its use but cannot by itself show how the reader would make it. To assess who found the distinction, [return to the work before the selection](https://fpf.tools/Library.Reference:9.3.2.2). Improving one result can remove the occasion for observing the other (§§5.1, 5.5).

#### C.2.8:4.4 - Positive direction and scale choice

Keep track of **which relations** the reader recovers correctly. Under comparable conditions ESI improves if the reader recovers every selected relation as before and adds another. If each adds something, keep the trade-off unless a justified scale resolves it. Equal counts may hide a decisive loss.

**What if the reader can recover different sets in the time available?** For a finite selection of relations, suppose the reader knows which ones are wanted before starting. Suppose the reader can use any part of a recovered set on its own. Find which sets the reader can obtain together within budget. Keep those with no larger attainable set containing them. To preserve every earlier possibility, the new expression must let the reader obtain each of those sets in full, possibly with more. This suffices too. Every earlier set can be enlarged to one of them or is already among them. Once preservation is established, one new set that was impossible before establishes a strict gain. The greatest count and the list of relations obtainable one at a time can both stay the same while a required combination disappears. If the request comes later, check what one preparation keeps available (§5.3).

**What can I measure on the next reading?** Choose the required distinctions before seeing the responses. Trace each distinction to the step that uses it. Try changing a participant, circumstance or direction there. Keep the case possible under the rules and dependencies of that work, including any changes that must go together. Derive the answer again. Where possible, contrast a change that alters the inference with a nearby one that leaves it intact. If no such pair is admissible, state which comparison remains untested. Check the participants, direction, condition and consequence recovered. If the reader needs relations together, include the combined inference as a separate question. Count it once even when repeated.

**Who knows the question while choosing the material?** To assess one selection for several requests, keep it fixed as requests change. Suppose the reader takes the first statements up to a limit, and each requested result needs a known set of statements which together suffice. Each statement occurs once. Mark the union of those sets. Every adequate prefix must contain all the marks. A writer free to reorder can put them first, so their number gives the minimum. With fixed order, read through the last mark or stop immediately if none are required. If the writer knows the request in advance, mark only what that request needs (§5.3). If another derivation is possible, check necessity again.

For several possible derivations, find the sufficient sets the reader can actually use. Assume extra statements are harmless, each costs one line, and the reader can use any completed set in the prefix. With free order and no further restrictions, choose one set for each request and mark their union. Choose a smallest union and put its statements first. Taking the shortest derivation for each request separately can lose a chance to reuse a statement. With fixed order, find the earliest end of a sufficient set for each request, then take the latest of these ends. Both constructions work because every adequate prefix must support at least one derivation per request. Check that the reader can select and complete it within the remaining budget (§5.3).

Count distinct relations established. With `s` established, `u` unresolved and `n > 0` required, the fraction lies between `s/n` and `(s+u)/n` before further constraints. Report false additions separately. A missing reply may settle delivery while leaving extraction unresolved.

Choose an order, count, fraction, nonnegative structural weighting or bit estimate. State what the units and weights mean. Changing the selected structure, granularity, denominator or weights changes the basis. Weighting by task utility gives a separate score. Declare the positive direction and use only operations valid for the scale (A.17/A.18). A missing required observation, denominator or criterion can leave the value open. Zero needs support.

For measurement use C.16 to connect tuple and measurand, scale, method and model, result and uncertainty. Qualitative comparisons and conditional designs need no human bit estimator.

#### C.2.8:4.5 - Reading results, estimates and robustness

Distinguish a design walkthrough, an observed reading and a formal estimate. What grounds this claim and under what conditions? Empirical claims about people need human evidence. An author can still make a conditional estimate.

**What does the response show?** Could a different relation or a supplied result explain it? Name the part established, what the reader missed and what remains unresolved. If the difference matters, locate the first choice where interpretations diverge. Look in the work itself. If necessary vary a premise and let the reader revise. This shows a new choice. To establish an earlier choice use evidence from that occasion. If either way serves, allow both.

For unaided recognition keep the first response before helping. For a cold reading use the publication, its prerequisites and the intended reader's background. You may supply case facts. Check whether their selection or arrangement already suggests the relation (§4.3). Naming a relation can test application. Leave the choice open to test selection. Credit instruction added by the prompt to that help. Repair the publication (F.19) before crediting it with the instruction.

For each reader and expression record which distinctions they recovered. Compare expressions for equally prepared readers doing the same work with comparable access. To compare preparation, hold expression, work and access steady. If one reading teaches the next, compare first readings in similar groups or study the sequence as a lesson.

**Did the passage supply the rule?** Work out what the instruction should let the reader do. Derive what the passage licenses under the conventions available to that reader. A different action or reason allowed by the passage but excluded by the rule can expose a loss even when the intended reading still works. Where possible, establish this independently. Use the agreement, the way an instrument works or the procedure that produced the record. If the issue is what the author meant, seek the author's directions or earlier work. When all you have is the passage, you can still test which readings it allows. Leave open any question about the author’s intentions that these readings leave unsettled.

Set the comparison to match the claim. Change the words alone to try another way to explain the same work. Change the rule to see whether readers follow the difference. For a comparison without the passage, work out which answers the remaining material warrants. Ask what the reader can establish from that material alone and why. If the rule is missing and different rules give different answers, recognising that gap can be the right result. A guess can match the omitted rule by chance. Shuffling the words can leave clues too. If readers already succeed without the passage, it might still save time or help them explain their choice. Check the benefit you claim. To investigate the effect of the instruction, allow for differences between readers, tasks and earlier exposure. For instance, within groups with comparable preparation, assign versions at random, keep the other material and time available alike and estimate how uncertain the observed differences are (for study design see [RMP.2 §4.4](https://fpf.tools/RMP.2:4.4), for analysis [RMP.5 §4.2](https://fpf.tools/RMP.5:4.2)).

For the comparison with a different rule, start where a reader must act or give reasons. Trace that step back to what the passage tells them. Try reversing who gives something to whom, changing who can see it or moving the event across the time when it is needed. Choose a change the practice allows. Work through both versions independently. Look for a job in the permitted range on which the rules differ in the action or reason they require or allow. Could someone follow either rule and still make the same justified choice? A choice they share cannot identify the rule used. Where both rules allow the observed choice, look for evidence of how the reader reached it in the work that produced the answer. If the rules agree on all choices and reasons in scope, a further choice of this kind cannot distinguish them. Check that each version makes sense on its own. If the question concerns actual responses to that change and existing work does not settle it, give each reader the material for one version before showing any alternative. To test discovery of a rule, give access to evidence from which it can be inferred. When the evidence leaves several rules open, ask whether their consequences differ for this work and what could distinguish the rules for this reader. A common answer may suffice for acting. To credit discovery of a particular rule, look for how the reader identified it before anyone supplied it. To test recognition of the need to investigate, leave even that inquiry for the reader to initiate. [Section 5.6](https://fpf.tools/C.2.8:5.6) illustrates the comparison.

If access to help is at issue, compare the same difference in assistance at each level of relevant prior knowledge. Keep track of what the help supplied. Did it supply a missing premise, make a connection visible or teach a way to seek it? To assess the last claim, look for use of that way on fresh material. Distinguish a change of particulars from a change in the relation the reader has to recognise (§5.1).

Recovery of every required relation reaches the upper limit for that reading. One success alone cannot establish reliability across readers. A failed attempt leaves untried alternatives open. Derive bounds from the procedure where possible. For transfer or robustness seek a derivation or comparison covering the variation. Obtain a further reading if commissioned or still needed. Success with help establishes only the assisted result.

#### C.2.8:4.6 - Relation to epiplexity and MDL

To estimate ESI by a coding model, map the episteme and expression to data D, the observer’s operations to a model class and the selected structure to what the model term measures. Check that the model term captures the dependency the observer needs (C.29). For example, vary the rule for when the operator must wait for confirmation. A program that predicts the familiar wording under either rule may leave that choice open. How is prior knowledge given? Conditional program length may omit familiar structure the reader recovers.

Finzi et al.'s computational epiplexity selects a time-bounded probabilistic program by a two-part coding criterion. Writing D for the model's data variable gives:

~~~text
P* = argmin over P in P_T of ( |P| + E[-log2 P(D)] )
S_T(D) = |P*|
H_T(D) = E[-log2 P*(D)]
~~~

Ties favour the shorter program. Its length `S_T(D)` is the structural information, or epiplexity. The expected residual data length `H_T(D)` is the time-bounded entropy. Use the same prefix machine and coding convention. Each eligible program must sample its distribution and evaluate its probabilities within the bound. Give both sides the same declared prior information for a conditional comparison. Charge any decoding work the budget covers. Finding the program can cost much more than running it. [Finzi et al., v2, §§3–4](https://arxiv.org/pdf/2601.03220v2#page=10)

**Can I try only a few programs?** Separate program bits and expected data bits for each eligible candidate on one source. Minimise their sum over those tried, breaking ties as above. With known expectations this bounds the optimum sum from above. An untried program could improve it by spending more bits on either term and saving more on the other. The selected program length need not bound epiplexity from either side. An exact comparison over a finite catalogue settles its own optimum. For sampled losses report uncertainty.

Total code length, text length and model size alone cannot supply ESI. Compare descriptions directly where ordinary field methods suffice. Learning to recover a structure from a short call can shorten a rival account too (C.39.SMS §4.4). For programs on one source, equal expected data lengths cancel. Otherwise include their difference. Neither program length nor preference establishes comprehension. Predict which further relation this reader can recover on fresh material. Where does that prediction differ from one based on prior performance, time and help alone? Which errors would change what you teach or supply?

**What must I enable the reader to use together?** For exact answers from fixed fields, take each possible request. Group the accounts by what the reader can obtain together for it, including prior information. Different required answers in one group defeat a guarantee. If the answer is constant in each group, the group determines it. Can the reader actually derive it within the budget? Try another selection of fields, give the reader time to combine them or work out the missing relation before they ask (§5.5).

Suppose the writer knows the answers to a finite list of questions before learning which one will be asked. Each answer is binary. Only the request selects the field to read. The reader has no other evidence. Which questions could share one binary field? List the joint answers possible for those questions. At most two distinct lists can fit, since each field value must determine a whole list. Conversely, give each of at most two lists its own value. For a free choice of encoding, assign the questions to groups meeting this test and give each group its own field. If a question has a constant answer it needs no field.

For `m + 1` questions with `m ≥ 1`, suppose each pair of answers can occur in all four combinations. Then no pair can share a field. With just `m` fields a guarantee fails. What if the reader can use all the fields together? Now count the distinct complete lists of answers. At most `2^m` lists fit. If the count stays within that limit, give each list its own bit string. This works when the writer and reader can implement that code. Pairwise variation alone leaves this count open when there are at least three questions (§5.5).

**Which question should we make easy?** Keep the one-field limit. Suppose each pair has four equally likely combinations. Draw the question independently with known probabilities. Score a forecast by the negative base-two logarithm of the probability assigned to the right answer. With unrestricted probability forecasts from the selected field, the conditional distribution minimizes expected loss. The excess from a different forecast is the expected relative entropy, which is nonnegative.

The two answers sharing a field have two bits of joint entropy. The field removes at most one bit. Their separate conditional entropies sum to at least the joint remainder ([chain rule and conditioning](https://web.stanford.edu/class/ee377/lecture-notes.pdf#page=22)). Thus expected loss is at least the smallest request probability times one bit. Store the `m` most requested answers if the writer can obtain them. These incur zero loss. The omitted answer is equally likely either way given any single stored answer, so predicting equal chances attains the bound. Joint independence of all the answers is unnecessary.

**What would an added field contribute?** Fix the prediction task, its distribution and a family of predictors that can ignore inputs. Find the greatest lower bound (infimum) of expected log loss with the original inputs. Compare it with the infimum for the same family given the extra input as well. When both are finite, the first minus the second gives [conditional predictive V-information](https://arxiv.org/pdf/2109.09234#page=9). The difference cannot be negative because every earlier prediction remains available. A family need not attain its infimum, and training may fall short even of an attainable optimum. Replacing a field can make prediction worse. Neither loss measures epiplexity. Count encoding, learning and reading effort separately (§5.5).

#### C.2.8:4.7 - Articulation, effort and useful change

C.2.4 rates explicit articulation. ESI can differ at the same AE level. Difficulty alone leaves articulation open. Compare extraction effort separately. Will recovering more displace more valuable work? Use C.11.CRC/C.11 for cost, protected results and value. An existing explanation may suffice. For changes consider C.37 for representations, A.6.3.NAR for narrative order and source recovery or the relevant instructional or domain method.

Stop when recovery answers the question. For capability (A.2.2:2.1), distinguish explaining a Method from using it with specified support. For learning, provision or misleading practice feedback use E.23.CDI:4.2.1. Does access to a source help more after practice? With access assured, is practice worthwhile? Compare separately (E.23.CDI §4.2.2).

