---
chunk_kind: "child"
pattern_id: "A.6.RCD"
pattern_title: "Relation Claim Derivation and Relation-Kind Admission"
section_id: "A.6.RCD:5"
section_title: "Archetypal Grounding — Worked Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.RCD/A.6.RCD__007_archetypal-grounding-worked-cases.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.RCD — Relation Claim Derivation and Relation-Kind Admission"
  - "A.6.RCD:5 — Archetypal Grounding — Worked Cases"
line_start: 26458
line_end: 26533
dependencies:
  - "A.11"
  - "A.6.0"
  - "A.6.5"
  - "A.6.P"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "E.24"
  - "E.24.UK"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.11"
  - "U.Signature"
keywords:
---

### A.6.RCD:5 - Archetypal Grounding — Worked Cases

#### A.6.RCD:5.1 - Promise-content fulfilment: use the existing direct A.2.3 predicate

**Situation.** To judge whether a delivery fulfilled a particular promise, begin with the promise that governed this work. What facts about the delivered item satisfy its outcome and acceptance conditions? Evidence that the item was already in the right place can leave open whether this work delivered it under that promise. Here `PromiseContent_Housing42_v3` says that housing `Housing_42` must be delivered to `AssemblyCell_B` during `Interval_42`, satisfy `OutcomeSpec_Housing42_v3`, and satisfy the acceptance predicate in `AcceptanceSpec_Housing42_v3`. The delivery work is the independently identified `U.Work` occurrence `Work_DeliverHousing42`; it is not the delivered entity, the post-delivery state, the evaluation, or the acceptance result.

**A.2.3 predicate and required subset.** A.2.3 already supplies the direct predicate `fulfilsPromiseContent(W, SC)`, so disposition 1 is available. For this promise-content edition, the necessary and sufficient world-side subset is:

1. `PromiseContentUse(Work_DeliverHousing42, PromiseContent_Housing42_v3, Interval_42)` obtains;
2. `PromisedOutcomeDeliveryRelation(Work_DeliverHousing42, OutcomeSpec_Housing42_v3)` obtains because the selected work facts, delivered entity `Housing_42`, and its post-delivery state satisfy that OutcomeSpec; and
3. the acceptance predicate in `AcceptanceSpec_Housing42_v3` is satisfied for those facts and states.

No production or entity-inception claim is current because `Housing_42` already existed before this delivery work. This edition requires no additional generic transfer or institutional-acceptance relation beyond the two A.2.3 relations and its acceptance predicate. If another edition requires one, it must name that direct relation and its participants rather than adding a `delivery work` bundle.

**Evaluation, result, and evidence.** Separate evaluation work `Work_InspectHousing42` applies the declared acceptance method. Its exact operation-result binding carries the verdict value; optional episteme `InspectionVerdict_Housing42` states that evaluation result. An A.10 evidence-use relation may support reliance on the affirmative fulfilment assertion. The evaluation work, result binding, verdict episteme, and evidence-use relation neither become parts of `Work_DeliverHousing42` nor make `PromiseContentFulfilmentRelation` obtain. The three world-side conditions above make the direct relation obtain; evaluation and evidence only support an assertion about it.

**Positive case.** All three required conditions above are satisfied, so the direct predicate is satisfied and a claim-bearing episteme may state `fulfilsPromiseContent(Work_DeliverHousing42, PromiseContent_Housing42_v3)` without creating the occurrence.

**Discriminating failures.** The occurrence of `Work_DeliverHousing42` and the required physical state of `Housing_42` alone leave delivery under the promise open. If the applicable rule and case facts establish that no qualifying `PromiseContentUse` resolved this `OutcomeSpec` for that Work, the outcome-delivery relation does not obtain. A qualifying use of a different promise edition that resolves the same `OutcomeSpec` can ground the outcome-delivery relation for this Work and specification. Fulfilment of the edition under review still requires its own `PromiseContentUse` and acceptance conditions. Or the delivery relation can obtain while one acceptance condition is false; an `accepted` label or report cannot repair that failure. Missing evidence leaves reliance on the assertion unresolved; it creates neither fulfilment nor non-fulfilment.

**Disposition and stop.** Stop at disposition 1 under A.2.3. No new compound-law episteme, predicate definition, relation kind, or `RelationSignature` is needed. Use A.6.REL if a later use must identify or reidentify this fulfilment, distinguish it from another occurrence, refer to it or use it as a participant.

#### A.6.RCD:5.2 - System-role assignment and performed Work: recover A.13 and A.15.1 first, then use F.6 directly when attribution is current

**Situation.** A work record needs the readable claim that one system performed one Work occurrence under one assignment to a system role.

**Base and direct result.** Recover `S : U.System` as the performer through A.13 and let A.15.1 independently admit `W : U.Work`. When the work record expressly needs the under-assignment claim, reuse the same obtaining A.13 assignment `RA`, apply F.6 to the direct predicate `performedUnderAssignment(W, RA)`, and compare `RA.HolderSystemSlot` with the already recovered `S`. F.6 identifies neither assignment nor performer. A C.2.1 episteme may assert that result for the receiving use. The system performs the Work; the assignment supplies its holder and assigned-kind projection but neither acts nor creates another participation relation. If an F.6 deciding fact is unavailable, attribution remains unresolved; contrary facts refute it. In either case, withhold the under-assignment assertion. Retain the Work while its independent admission grounds hold; recheck any admission premise invalidated by the same finding and its dependent conclusions under A.15.1.

**Positive case.** A.13 has already recovered `S` through the same obtaining `RA`, A.15.1 has independently admitted `W`, `RA` covers `W`, `RA.HolderSystemSlot = S`, and F.6's direct Work-attribution predicate holds for the pair. The readable result is “S performed W under RA.” No generic enactment object is needed.

**Discriminating failure.** The assignment obtains, but another system performs the Work, or `S` performs Work outside the assignment's extent. Assignment plus nearby Work is insufficient; capability, responsibility, authority, and a result also remain separate claims.

**Disposition and stop.** Stop at disposition 1 under A.2.1 and F.6. Admit no `RoleEnactment` kind, compound relation, occurrence, or `RelationSignature`. If a later use needs another participation or functioning relation in addition to Work attribution, name its direct predicate or return that missing governor instead of generalizing from *enacted*.

**Negative direct-claim case.** A staffing check asks whether Robot_7 is assigned as InspectorSystemRole for Cell_3 during Interval_T under the declared CellInspectorAssignment species of U.SystemRoleAssignment. The species is the relation kind, not an assignment occurrence. A.2.1 and the species definition supply participant meanings and the positive predicate for the holder, cell and interval; taxonomy and reference scheme are not participants. Suppose only an entry in this register can assign the role for that cell and interval. If the complete register for this cell and interval contains no such entry, a C.2.1 episteme can state non-assignment under disposition 1 without identifying an obtaining assignment. If a missing page could contain the entry, the question remains open. Failure to find a positive entry alone cannot establish non-assignment.

#### A.6.RCD:5.3 - Supply-chain reachability: subject-bounded query or reusable predicate definition

**Situation.** One planner asks whether `Supplier_A` can reach `Plant_B` inside `SupplyNetwork_North_2026`. Other planners want the same directed-reachability rule for independently identified supply-network structures.

**Base and derivation.** Name the direct edge-relation kinds, direction, structure parameter, source and target parameters, path or closure rule, zero-length and cycle policies, applicability, and edge-definition editions. A one-off answer is a local compound claim. Repeated queries only about `SupplyNetwork_North_2026` may use a subject-bounded compound-law episteme whose `EntityOfConcern` is that structure and whose reuse boundary excludes other structures. When the same parameterized rule is reused across independently identified structures, publish `DirectedReachabilityPredicate_v1` as a predicate-definition episteme whose `EntityOfConcern` is that reusable definition. If its claim graph supplies A.6.0's subject and value range, Vocabulary, Laws, and Applicability, it may independently satisfy ordinary `U.Signature` membership without becoming a `RelationSignature`.

**Which links are essential?** Suppose the only eligible links are from `Supplier_A` to depot D and from D to `Plant_B`. Both hold in this edition. The chain reaches the plant. Excluding visits to D leaves only the supplier reachable from the supplier, allowing zero steps. Every route uses D (§4.2). We still have no evidence of a shipment.

**Discriminating failure.** Keep the same drawing. The first link held only in the preceding edition and the second only in the current one. If a route must lie within one edition, neither allows it. For the current edition the set containing only the supplier is closed under all eligible outgoing links and excludes the plant. A reversed link into the supplier would leave that proof intact. An unexamined list of possible outward links could invalidate it.

**Disposition and stop.** The one-off query stops at disposition 2. Repeated use confined to one structure stops at disposition 3's subject-bounded branch. Cross-structure reuse stops at disposition 3's reusable predicate-definition branch and may add ordinary A.6.0 `U.Signature` membership. If a subject practice later needs reachability occurrences with action-facing identity, recurrence, continuation, or participation in another relation, the A.6.RCD application records a derived reachability-kind candidate plus a proposed direct subject settlement; apply the E.24 and E.24.UK admission tests and the A.11 parsimony test when current. Create a `RelationSignature` only for an admitted relation kind. Path identity, query-result-row identity, predicate-definition identity, subject-structure identity, and relation-occurrence identity are not interchangeable.

#### A.6.RCD:5.4 - Formal and probabilistic result use: preserve separate algebras

**Situation.** One engineering decision-work occurrence consumes one formal result episteme and one probabilistic result episteme.

**Base and derivation.** Keep the formal result in its formal substrate and the probabilistic result in its probability substrate. State the two result-use assertions under their predicates in one `C.2.1` episteme whose `EntityOfConcern` is the engineering decision-work occurrence. The formal and probabilistic result epistemes remain distinct used results; neither their pair nor a union of nearby objects replaces that concern.

No F.9 Bridge is needed for this case as stated: the two result epistemes enter the decision through separate direct use relations, and no obtaining relation between two exact F.17 cells is claimed. No ReferencePlane crossing is claimed either, so no plane relation or policy is added. Either fact could later become current without creating the other.

**Positive case.** Both direct use relations obtain for the decision-work occurrence under their own applicability, so the decision rationale can cite each result for its admitted use.

**Discriminating failure.** The two results are co-published or mention the same subject, but the decision work has no current direct use relation to one of them. Shared carrier, topic, or notation does not establish decision use.

**Disposition and stop.** The apparent combined need decomposes into two independently stated receiving claims. Each closes under disposition 1 with its direct decision-use relation. Do not publish a cross-algebra conjunction predicate merely to join the sentences, and do not infer one composite relation occurrence from a decision record.

#### A.6.RCD:5.5 - Primitive-candidate stop test

A practice proposes a primitive relation. If the accepted constructions use only co-occurrence and shared participants, hold both fixed. Does a change in a further fact alter the required decision? Establish that both situations are admissible and give grounds for the different decisions. This rules out those constructions (§4.1 step 7). Still apply the other tests for disposition 4.

#### A.6.RCD:5.6 - A failed test after a software change

**Compliance or regression?** The specification accepts integers from 10 upwards. So did the previous release. The new release requires more than 10. On 9, 10 and 11 it rejects, rejects and accepts. Comparing it with either the specification or the saved answers of the previous release shows the same discrepancy at 10.

Suppose the test record establishes that the expected answers were copied from the previous release. Did the evaluator intend to detect a change, check the specification or do both? Recover the instruction actually followed (§4.5a). If two documents carry the same selected rule, we can establish the content even when the copy consulted is unknown. If the specification changes to require more than 10, the old answers cease to represent it. The new release then meets the revised requirement on these inputs and still differs from its predecessor.

**Did the second check run?** Suppose an overall pass on those inputs needs both agreement with the specification and agreement with the saved answers. The checker first compares the responses with the applicable specification. If that check fails, it reports failure and stops. If it passes, the checker compares the responses with the saved answers and reports the outcome of this second check. On its own, an overall failure establishes that the first check ran. Either check could have failed.

Apply this procedure under each specification, using the same three responses. Under the original specification the first comparison fails at 10. The checker stops. Under the revised specification the first comparison passes and the second fails at 10. The same overall verdict accompanies different work. In the first run we can work out what the second comparison would have shown. We cannot credit the checker with making it. If both comparisons were ordered, the first run left work undone. If agreement with the specification ceases to be a criterion for this verdict and agreement with the saved answers still matters, [recover the second finding or make the missing comparison](https://fpf.tools/C.39.MC:4.4.1) while the necessary evidence is available.

