---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:4"
section_title: "Normative guard macros"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__005_normative-guard-macros.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:4 — Normative guard macros"
line_start: 63900
line_end: 64001
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1-C.3.5"
keywords:
  - "ESG"
  - "Method-Work"
  - "assurance"
  - "declaration compatibility"
  - "exact candidate judgment"
  - "guard refusal"
  - "regulatory"
  - "true/false/unknown"
---

### C.3.A:4 - Normative guard macros

Names such as `Guard_TypedClaim` are editorial handles. A context may alias them only when the same objects, values, and refusal distinctions remain recoverable.

#### C.3.A:4.1 - Guard_TypedClaim — declaration-level admission

**Intent.** Decide whether claim `C`, quantified over local kind `k_claim`, may enter a receiving use restricted to kind `k_receive` in `TargetSlice`, without claiming anything yet about an unnamed candidate.

`Guard_TypedClaim(C, k_claim, claimSignatureEdition, k_receive, receiveSignatureEdition, TargetSlice, thresholds?)` SHALL:

1. recover both exact `KindSignature` editions with the respective kinds as `EntityOfConcern`. Their domains and effective schemes must cover the use. Record an identical declaration once.
2. For a universal claim, establish coverage by one of the following means. For other quantifiers justify the intended inference under their own rules. In particular, existence in a broader kind alone gives no witness in a narrower one.
   - Identity or `SubkindOfObtains(k_receive, k_claim; effectiveReferenceScheme)` under C.3.1. Identify `R_sub : U.SubkindOf` only when occurrence identity matters.
   - An obtaining directional KindBridge from `k_claim` to the independently identified distinct `k_receive` under the paired editions. Recover the current separate assertion with mapping, applicability, definedness, pinned editions, loss, evidence, admitted use and any `CL^k` the assurance or calibration account requires.
3. require `U.ClaimScope(C)` to cover the exact `TargetSlice`, preserve every declared slice selector, and name an explicit `Gamma_time` when membership depends on time under A.2.6;
4. apply only the justified bridge consequences to R;
5. check evidence freshness separately when the admission implies reliance; and
6. check the policy-required expression properties on the exact claim or declaration episteme under C.2.3; a threshold is meaningful only on its named, justified local scale.

The subkind direction above is contravariant only for restricting a universally quantified claim: a claim over `Vehicle` may enter a `PassengerCar`-restricted use when `PassengerCar` is a subkind of `Vehicle`. It is not a generic compatibility direction for producer outputs, operation arguments, mutable positions, or arbitrary typed slots; each such use states its own variance rule.

Cover the receiving candidates for which the claim will be used. Inclusion proved on a closed roster supports that roster. Check any addition. For distinct kinds using a correspondence, establish target coverage and preservation of the required premise and consequence over the intended domain. This guard MUST NOT invent a candidate or infer classification from compatibility.

#### C.3.A:4.2 - Guard_CandidateUse — apply a typed claim to an exact candidate

**Intent.** Decide whether claim `C`, quantified over `k_claim`, may be used for exact target-side candidate `candidate` in a receiving use restricted to `k_receive`.

`Guard_CandidateUse(C, candidate, k_claim, claimSignatureEdition, k_receive, receiveSignatureEdition, TargetSlice)` SHALL:

1. identify the candidate under its direct governor before classification;
2. perform the declaration, kind-compatibility, and Scope/time checks in `Guard_TypedClaim` steps 1–3 for the same editions and slice;
3. check receiving admissibility. Refuse on `not-applicable`. If admissibility is unresolved, withhold judgement and refuse use. Only on `admissible` evaluate `J(candidate, k_receive, receiveSignatureEdition, TargetSlice)`.
4. continue candidate-bearing use only on `true`. Establish the intended inference from `C` and the candidate facts. Then for a proper subkind, the already established `SubkindOfObtains(k_receive, k_claim; RS)` supplies the monotone consequence for a universal rule; for a bridged use, rely only through the obtaining KindBridge and its current assertion, without inventing a source-context candidate judgment;
5. refuse on known `false` while retaining that value;
6. refuse on `unknown` and retain what remains unsettled and why, including any missing dependency or support.
7. for a `true` receiving judgment, complete the R, freshness, and policy checks in `Guard_TypedClaim` steps 4–6 before allowing use.

When both roles use the same kind and declaration, evaluate once. A record can support a classification. Neither its presence, a bridge nor a guard invocation makes the criterion hold.

#### C.3.A:4.3 - Guard_TypedJoin — compose typed producers and consumers

**Intent.** Compose producer `A`, which declares output kind `k_A`, with consumer `B`, which expects input kind `k_B`.

`Guard_TypedJoin(A, k_A, edition_A; B, k_B, edition_B; TargetSlice)` SHALL:

1. Pin both declaration editions.
2. Establish output-to-input compatibility in the covariant direction. Use identity or `SubkindOfObtains(k_A, k_B; effectiveReferenceScheme)`. For a bridged flow, establish the §4.1 correspondence from `k_A` to a distinct receiving `k_A'` with its own declaration. Show that the correspondence covers the promised outputs and preserves what B requires of them. Require identity of `k_A'` with `k_B` or `SubkindOfObtains(k_A', k_B; targetReferenceScheme)`.
3. Require coverage of `TargetSlice`. Intersect essential conditions expressed on that same slice. For successive stages trace what A can deliver from it and check B's conditions on those outcomes ([A.2.6 §7.2](https://fpf.tools/A.2.6:7.2)).
4. For each actual output entering B check receiving admissibility. Only if admissible evaluate `J(candidate, k_B, edition_B, receivingSlice)`, using the slice reached at B. Continue only on `true`. Retain the exact refusal ground (§3).
5. Apply justified bridge consequences to R and check freshness and required policy conditions before allowing use.

**What is promised at the join?** To accept every permitted output, establish compatibility over the whole promised output domain. A proof for one batch covers that batch. Restricting a universal claim (§4.1) uses the other direction. Scope widening cannot fix a mismatch. Declaration compatibility alone classifies no actual output.

**Could the join lose a result?** A filter can make every forwarded output acceptable by [forwarding nothing](https://fpf.tools/C.3.A:9) (E3). Start with what is due for each required input. Work back from that result through B to what A must supply and by when. Include rejection, delay and rework. For feasibility exhibit a permitted execution that gets there. For a guarantee, consider each possible outcome at each choice. Which responses can still secure delivery? Where the participant making that choice cannot yet distinguish the outcomes, retain a response available to them that works across those cases. Include the time, authority and means to use it. For several decision makers, check their rules together on the information each will have in time. For simultaneous results, check the joint use of resources ([C.43 §4.3](https://fpf.tools/C.43:4.3)). At the first unmet condition return to the choice that could still change it. For acceptance match what was due to what was actually produced (Annex C §C.2).

#### C.3.A:4.4 - Guard_KindUseAdaptation — check a local use of a kind

Use `Guard_KindUseAdaptation` to check a local use of a kind. Earlier accounts called this check `Guard_MaskedUse` and its declaration a `RoleMask`. Check `candidate` under the stated `KindUseAdaptationDeclaration` in `TargetSlice` (C.3.4 §8.4).

`Guard_KindUseAdaptation(artifact, candidate, kind, kindSignatureEdition, adaptationDeclarationEdition, TargetSlice)` SHALL:

1. recover the exact C.3.4 declaration for this use, its base kind, pinned base signature edition, intended use, candidate-feature constraints, bindings, dependencies, and definedness;
2. for cross-context use, compare base-kind identity and recover the target declarations. For distinct kinds establish any required KindBridge and assertion (C.3.3). In either case recover any required `KindUseAdaptationCorrespondenceDeclaration`;
3. check artifact scope separately through USM;
4. check receiving admissibility and refuse use without forming a judgement if outside applicability or if admissibility remains open. Distinguish `not-applicable` from unresolved admissibility. Only when admissible evaluate `J_kindUse(candidate, kind, kindSignatureEdition, adaptationDeclarationEdition, TargetSlice)`;
5. continue only on `true`, refuse while preserving known `false`, and fail closed while preserving `unknown`;
6. keep context predicates out of the candidate-feature criterion; and
7. apply any justified bridge consequence to R and complete required freshness and policy checks before allowing use.

Keep the declaration name distinct from the kind name. Repeated use of the declaration can trigger review for a separately identified local kind and independently obtaining `U.SubkindOf` relation; no guard or catalog action performs that admission.

#### C.3.A:4.5 - Guard_SpanUnion_Typed — parallel support lines

**Intent.** Publish SpanUnion for the same typed claim supported by independent lines.

For each line, the guard SHALL:

1. recover the same governed claim, quantified kind, and signature edition;
2. perform the declaration, kind-compatibility, and Scope/time checks in `Guard_TypedClaim` steps 1–3 for that line's slice;
3. for candidate-specific evidence bind each candidate, check admissibility and, if admissible, retain its membership judgement separately from the test of the claimed property (EA-3). Exclude defeated support from the union;
4. complete that line's R, freshness, and policy checks, preserving its bridge consequences;
5. provide the USM independence justification; and
6. include no slice outside the union of covered line scopes.

If lines quantify over different kinds, normalize through separately justified kind relations or publish distinct claims; do not hide the difference in SpanUnion.

#### C.3.A:4.6 - Guard_XContext_Typed — cross-context typed reuse

**Intent.** Reuse claim `C` from a source context in target `TargetSlice` while keeping scope translation, kind correspondence, and target classification separate.

`Guard_XContext_Typed(C, sourceKind, sourceSignatureEdition, targetKind, targetSignatureEdition, TargetSlice, candidate?)` SHALL:

1. compare kinds and apply §4.1 steps 1–2 from source to target, including any required KindBridge and assertion.
2. Retain the independently identified target declaration.
3. when the receiving claim requires Scope translation, recover the obtaining Scope Bridge, any required congruence assessment, the separate affirmative translation-use claim and its current reliance basis (A.2.6 §7.5);
4. require Claim scope, translated when needed, to cover the exact `TargetSlice` with all its declared selectors, including any `Gamma_time` required by A.2.6;
5. for a named candidate, apply §4.2 steps 3–6 with `targetKind` and `targetSignatureEdition`.
6. apply only justified scope- and kind-bridge consequences to R and complete required freshness and policy checks; and
7. make the separate allow/refuse decision.

To check whether a candidate kept a property across a transfer, establish which matches are possible without assuming the property was retained. Could swapping two candidates preserve the matching records yet change the answer? If so, trace the candidate independently of the disputed property (§9, E2). Use an earlier judgment for the target only when its conditions apply or its result entails the answer under the receiving criterion. Carry out any separately required assessment. For declaration-level use, omit step 5 and complete the use without forming a candidate judgment.

