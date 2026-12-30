---
chunk_kind: "child"
pattern_id: "A.6.4"
pattern_title: "EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
section_id: "A.6.4:4"
section_title: "Solution — separate the arrow, use claim, current-case judgement, and any application"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.4/A.6.4__005_solution-separate-the-arrow-use-claim-current-case-judgement-and-any-application.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.6.4 — EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
  - "A.6.4:4 — Solution — separate the arrow, use claim, current-case judgement, and any application"
line_start: 24237
line_end: 24357
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.6.0"
  - "A.6.1"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.5"
  - "A.7"
  - "B.3"
  - "C.2"
  - "C.2.1"
  - "C.29"
  - "C.29.PO"
  - "C.3"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.9"
keywords:
---

### A.6.4:4 - Solution — separate the arrow, use claim, current-case judgement, and any application

#### A.6.4:4.1 - Informal definition

> **Definition.** An **EntityOfConcern-retargeting morphism** is a local `EpMorphism r : X -> Y` whose endpoint epistemes concern different entities. A separate bounded-use assertion q affirms or denies that one declared invariant makes the stated loss acceptable for one named receiving use under named conditions.

`EntityOfConcernRetargetingMorphism` is a local mathematical subtype in the selected formal substrate, not a durable kind. This pattern defines that subtype and the practical discipline for claims about its use.

Keep four things distinct:

1. **Arrow `r`.** Identify the two endpoint epistemes X and Y, their different EntitiesOfConcern, the arrow rule or designator and the equivalence criterion of the chosen formal substrate.
2. **Bounded-use assertion `q`.** This C.2.1 episteme concerns r. Its ClaimGraph states the invariant, visible loss, named receiving use, conditions and affirmative or negative polarity. Its complete claim content, EntityOfConcern and effective ReferenceScheme identify q.
3. **Current-case judgement.** Do the current facts support the proposition as stated? Report `satisfies`, `fails` or `cannot decide`. A reference in q can locate the facts. The judgement neither changes q’s polarity nor reidentifies q or r.
4. **Application.** If a system actually uses a declared operation, identify the A.6.1 application, argument and result bindings, performing system and any Work separately (ER-6). The arrow alone names no occurrence.

**What can the recipient use the result for?** Take a step in which the recipient would rely on it. Establish what they need to know or be able to do at that step. Trace the required facts or choices to each account. In this pattern an *invariant* says exactly what should agree when you move between them. For a routing check, for instance, match each input the technician must test to the output it should reach. The two accounts might agree on those pairs yet tell you different things about other inputs. To propose an invariant, work back from a way the recipient could go wrong. Try altering what they need in one account while keeping everything the other tells them fixed. Check the direction the job requires.

| If you propose to… | Try to find… |
| --- | --- |
| admit any option the old check passes | one it passes that the receiving rules exclude |
| discard everything the old check rejects | one it rejects that the receiving rules permit |
| reuse both verdicts | either kind of disagreement |
| rely on a particular result | a case compatible with that result in which the proposed use would fail |
| extend a result to further cases | a missing case or a new condition that breaks the argument |
| claim that someone made the choice | the same output with the choice supplied by someone else |

A counterexample can settle a claim about a whole range. If you find none, what rules one out throughout that range? One proof may cover them all (§5). For attribution, a second way to get the same output defeats the inference from the output alone. Check what happened (ER-6). One paragraph may suffice for an ordinary case (§12). Add other commitments only where they affect the claim, judgement or action (ER-1, CC-A.6.4-5).

**What can I keep if the old check rejects good work here?** Decide what the two checks can observe in common and establish the meaning on each side. Do you need one preliminary check that retains every old pass and lets every valid new case through? Collect the reports possible on either of those grounds. Rejecting one loses a required pass. If you can decide separately for each report and know the full set, you can reject all the rest. Before approving the work, ask which retained reports a violation could also produce. They require further evidence.

If the check can express only certain restrictions, derive what each set of rules implies about the shared terms **before** dropping local detail. Identify the restrictions that every required pass satisfies. If the check can enforce them together, use their conjunction to exclude as many violations as these restrictions allow. Otherwise compare the combinations it can enforce. Which violations can each rule out and which will need a further check? [Forced orders](https://fpf.tools/C.29.PO:4.2.2) can survive through different intermediate steps. For [several checks or required improvements](https://fpf.tools/E.13:4.5.1), follow what each required pass forces at the others.

A failed affirmative q rules out relying on it here. A negative q needs its own grounds. For `cannot decide`, withhold any use that depends on the missing fact. Keep the sources and ask who could settle the question in time. If the same action is justified in every remaining case, you can take it on those grounds while leaving the judgement open.

#### A.6.4:4.2 - Formal declaration and object boundaries

When a receiving use needs a reusable formal declaration, an A.6.0 `U.Signature(profile=FormalSubstrate)` episteme can declare the local subtype `EntityOfConcernRetargetingMorphism`. The declaration remains distinct from the subtype, an arrow, a use claim and an application.

```text
SubjectKind     = local formal subtype EntityOfConcernRetargetingMorphism of EpMorphism
RangedValueKind = admitted ordered-pair range over U.Episteme values satisfying the declared endpoint-kind constraints
ResultKind      = omitted; r is the declared subject, not an operation result
Applicability   = selected formal substrate and endpoint and arrow-family conditions
```

`X` and `Y` are C.2.1 epistemes. Identify the local mathematical arrow `r : X -> Y` as in §4.1. Apply ER-1 to describe the endpoint differences and any relation the rule reads.

In A.6.2’s category `Ep` use its `dom`, `cod`, identities, `compose` and mapping `α` to the endpoint-only thin category `EoCBase`. For retargeting, `α(r)=u_{α(X),α(Y)}` is the unique formal arrow between the two different EntitiesOfConcern. It forgets r’s rule and establishes no domain relation. The local function `entityOfConcernChangeMode` returns `retarget` for this endpoint change. It performs no evaluation of a domain function.

A.6.5 SlotSpecs belong only inside a reusable direct-relation declaration. They add no fields to r, X, Y or q.

#### A.6.4:4.3 - Laws (ER-0...ER-6)

These laws refine A.6.2 for the local retargeting subtype. Every assertion in Y remains subject to the parent P2 support condition, including assertions outside the invariant named by q. The laws do not assert durable U-kind membership.

**ER-0 - Arrow class and endpoint basis.**

An arrow `r : X -> Y` is in the local retargeting subtype only when X and Y are C.2.1 epistemes, `entityOfConcernChangeMode(r)=retarget`, and their EntitiesOfConcern differ. A shared label, kind name, diagram, implementation, use claim, or F.9 card identifies neither r nor its endpoints by itself.

**ER-1 - Arrow identity and neighboring facts.**

1. The selected formal substrate supplies r's arrow rule or designator and equivalence criterion; same endpoints alone do not identify an arrow.
2. The declaration states which parts of X and Y's claim content, EntityOfConcern, and effective ReferenceScheme remain the same or differ. It names any separately obtaining representation or other relation that r's rule reads and the endpoint facts compared; r does not change that occurrence.
3. Grounding, scope, operating condition, representation, and any viewpoint selected for a describing use remain separate values or relations.
4. A different scheme, scope, context, or plane does not by itself create an F.9 Bridge. Cite F.9 only for a claimed direct relation between two F.17 local senses.

**ER-2 - Separate use proposition and current-case judgement.**

For each claimed receiving use, state a separate C.2.1 proposition q (§4.1). It affirms or denies that the invariant is preserved and the loss acceptable under the given conditions. One r can support several such inquiries.

For a current decision, judge q from the case facts. A fact, proof, test or relation enters on its own grounds. Use A.20 for an internal constraint, A.10 for evidence use and B.3 for assurance or a material-reliance threshold when those claims arise. Reopen `cannot decide` when the missing fact becomes available.

**ER-3 - Composition and separately claimed final use.**

Two retargeting arrows with an exact matching middle episteme compose in the parent Ep category; A.6.2 category closure supplies the composite and requires it to satisfy the parent laws. The composite remains in the A.6.4 retargeting subtype only when its final endpoint EntitiesOfConcern differ and its other subtype laws hold. A round trip whose final endpoints concern the same exact entity is a preserve-mode EFEM arrow in the parent class, not an A.6.4 retargeting arrow.

A claim that an admitted composite is suitable for a final use is another q: it states the final source and receiving entities, preserved invariant, accumulated loss, receiving use, conditions, and polarity. Work back from the final account. Recover each intermediate reading that could yield it and the original situations behind those readings. Test the final use across the combined possibilities, even if each step served its local purpose. Judge the current case separately.

No universal SquareLaw follows. A consumer that claims two evaluation routes equivalent, or relies on a correspondence between epistemes, identifies the routes or correspondence, comparison rule, tolerated difference, and witness under the direct governor of that claim.

**ER-4 - Determinism and repeat boundary.**

Functionality, reversibility or equivalence of routes requires the selected formal substrate's domain, equality or equivalence and applicable witness. A retargeting arrow `r : X -> Y` has different endpoint EntitiesOfConcern, hence `X ≠ Y`; it is not self-composable, so `compose(r,r)` cannot express an idempotence law for that arrow. A repeat property of a construction operation is a separate claim about its rule and inputs. A.6.3:4.7 illustrates the first-arrow/next-arrow form when that repeat returns the same receiving episteme. Ambient time, randomness, solver state or external services must be accounted for when they can change the operation's result.

**ER-5 - Applicability and optional semantic-Bridge branch.**

Declare the admissible endpoint families and relevant mathematical conditions. Use ER-2 for each proposed use. Reserve F.9 for a separate relation between two local senses. Optional `CL` summarizes evidence about that Bridge. It supplies no threshold or participant for retargeting.

A named mapping or relation without a governing definition supplies no additional claim. If the receiving use needs that claim, identify its direct governor or leave the missing-governor question unresolved.

**ER-6 - Separate application, Work, and resulting episteme.**

For claims about actual work, trace what each participant received and did. Who chose the correspondence, applied it or used the comparison? To explain a choice, check what the participant was trying to do, any request they had received and the inputs they could use by then. For a claim of use, follow the result to the step where someone relied on it (A.15). For an operation actually applied, check its bindings (§4.1). For dated Work, establish the performer under A.13 and the occurrence under A.15.1. Use F.6 for precise assignment-bound attribution and C.2.1 for any resulting episteme.

**Can I rely on a method’s guarantee for this work?** Recover the conditions of the guarantee. What can the performer choose? One sufficient argument goes from the proposed work to the method. Show that every performance in scope corresponds to one the guarantee covers.

* Match each possible start to a start the method admits. State how to read the method’s situation from the work, preserving the observations, obligations and effects that matter to the claim.
* Suppose the match holds. For each possible next step of the work, show how the match continues from the situation already reached. Does the method allow that change? If the step has no counterpart, does the same method situation still describe the work? Include time and resource use wherever they matter. Choosing a different earlier history to explain each step can break the argument.
* This covers every finite beginning by extending the match one step at a time. Check also what the method requires of the whole performance. Rule out premature stops and show why required responses must come. Establish any assumptions about how others act. One way to rule out endless steps without progress is to find a nonnegative integer that must decrease at each such step until progress resumes. To establish a deadline, [bound the work left](https://fpf.tools/C.39:4.3.4.17) and the delays, including any wait for other participants.

If you need to **implement a particular choice** the method leaves open, go the other way. Which [available action](https://fpf.tools/C.43:4.3) could the performer choose in time to secure it? The work could conform to the method while always taking another permitted branch.

**What did this record establish?** A record compatible with one permitted performance can still fit a violation. Recover at least one history consistent with all the evidence. [Look for another](https://fpf.tools/A.15:4) that would overturn the claim. Where did they first differ, and what evidence of that difference can you still obtain?

#### A.6.4:4.4 - Boundary with representation, explanation, transformation-flow structure, and neighboring claims

Identify both epistemes under C.2.1. For an A.6.2 arrow preserving the EntityOfConcern to qualify for A.6.3, establish the viewing construction and check its laws.

**Which additional question matters here?**
- **Same entity.** Use A.6.3.CR for faithful restatement, including translation. For a change of representation language or reasoning medium, identify the operation it enables (A.6.3.RT). Use C.29 for mathematical correspondence and bring its limits back to the operation.
- **Different explanation.** Use E.17.EFP for explanation mode, stance or explanation-facing publication.
- **Two local senses.** Only a separate claim relating F.17 local senses across semantic contexts calls for F.9. Establish its predicate before citing a Bridge. F.9.1 provides an optional stance note on an existing use claim.
- **An unspecified mapping.** For a proposed correspondence, identify what each side supplies to a required inference. If you are comparing two routes, follow the inference through both. Where did each get its inputs? What would have to agree for the conclusion to carry over? Check that correspondence across the required range (§4.1, ER-3).
- **A narrower use.** For the same entity with controlled loss, a narrower declared use and a return to source, use A.6.3.CSC.
- **Place in a transformation flow.** Use E.18, A.20 or A.21 to examine a `StructuralReinterpretation`, `PathSliceId`, `CrossingRef` or `DecisionLogRef` for the graph, path, constraint or gate claim concerned.
- **Latent representation or decoded output.** Use C.2.6 for source and use claims and C.2.7 for representation factors. Establish the source or model-state relations, decoding or probe relations and evidence of recoverability the use needs. Keep supported claims. Identify where to recover a missing premise before relying on it.
- **Abduction.** B.5.2 handles changes to the prompt, candidates, rivals, plausibility filtering, selected prime hypothesis and reopening. Apply A.6.4 as well when the EntityOfConcern changes.
- **Other claims.** Use the rules for the relation in question (§13).

E.18 may place r, q and the current-case judgement at a `StructuralReinterpretation` locus. Placement establishes neither their identity nor the result.

